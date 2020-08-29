The discussion on the proposal is located at [issue 111](https://github.com/igordejanovic/textX/issues/111).

This proposal is for specifying the reference resolving using declarative
expression language (DSL). It would be an addition to the current way to define
reference resolving in Python code. The purpose would be to make things simpler
for the user by allowing specification of reference resolving/scoping as a part
of the grammar. Still, for complex cases user could resort to Python to define
custom resolver. This would adhere to "make simple things simple and hard things
possible".

This is still very much a work in progress. We should discuss these ideas and
provide more examples with various use-cases. The idea is to cover as much
cases as we can with yet a simple and consistent language which will give us
stability in the long run while enabling to change internal implementation
without influence to the users.

Here we start with an example based on some of the current unit tests for scoping.

```
Model:
    packages+=Package
    components*=Component
    connections*=Connection
;
Package:
    'package' name=ID '{'
        packages*=Package
        component_types*=ComponentType
        components*=Component
        connections*=Connection
    '}'
ComponentType:
    'component' name=ID 'extends' 
        extends*=[ComponentType|FQN|^packages*.component_types] '{'
        compartments*=Compartment
        slots*=Slot
    '}'
Compartment:
    'compartment' name=ID '{'
        'attribute' attributes*=Attribute
    '}'
Attribute: 'attribute' name=ID ':' type=ID
Slot: SlotIn | SlotOut;
SlotIn: 'input' 'slot' name=ID;
SlotOut: 'output' 'slot' name=ID;
    
Component: name=ID type=[ComponentType|FQN|packages*.component_types]

Connection: 'connect' slot_from=[SlotOut|FQN] 'to' slot_to=[SlotIn|FQN]
    
// This would be a new block introduced as a convenience 
// to be able to bind resolving expressions to rule attributes
// using wildcards
references
Connection.*: ^packages*.component_types.slots;
```

The first part of this proposal is to extend the current [link rule
reference](http://www.igordejanovic.net/textX/stable/grammar/#references) with a
third optional part where a reference resolving expression would be given.

In the previous example you can see the expression in `ComponentType.extends`
for example.

The idea is to support all current builtin scoping providers (e.g. `FQN`,
`RelativeName` etc.) while the user would have to resort to Python only to
support some very specific cases or referring to models not handled by textX.

# Reference resolving expression language (RREL)

Each reference in the model forms a dot separated name, that is matched by the second part
of the grammar reference, where a plain ID is just a special case. For example,
a reference could be `package1.component4` or just `component4`. We could further
generalize this by saying that a reference is a sequence of names where a plain
ID is just a sequence of length 1. It doesn't have to be a dot separated. A user
could provide a match (like `FQN` in the above example) and a match processor to
convert the matched string to a sequence of names. But for simplicity sake in
this text we assume that the name is a dot separated string which consists of
name parts separated with dots.


For reference resolving as an input we have:
- Dot separated name where ID is a special case
- RREL expression

We evaluate RREL expression using the name in the process and we yield referenced
object or an error.

## RREL operators

Reference resolving expression language (RREL) consists of several operators:
- `.` Dot navigation. Search for the attribute in the current AST context. Can
  be used for navigation up the parent chain, e.g. `.` is this object, `..` is
  parent, `...` is a parent of a parent. If the expression starts with a `.`
  than we have a relative path starting from the current AST context. Otherwise
  we have an absolute path starting from the root of the model unless `^` is
  used (see below). For example, `.a.b` means search for `a` attribute at the
  current level (`.`) and than search for `b` attribute. Expression `a.b` would
  search starting from the root of the model.
- `parent(TYPE)` - navigate up the parent chain until the exact type is found.
- `~` This is a marker applied to a path element to inform resolver that the
  current collection should not be searched by the current name part but that
  all elements should be processed. For example, to search for a method in the
  inheritance hierarchy one would write `~extends*.methods` which (due to `*`,
  see below) first searches `methods` collection of the current context object,
  if not found, all elements of the current `extends` collection are iterated in
  the order of definition without consuming name part, and then name would be
  searched in the `methods` collection of each object from the `extends`
  collection. If not found `*` would expand `extends` to `extends.extends` if
  possible and the search would continue.
- `*` - Repeat/expand. Used in expansion step to expand sub-expression by 0+
  times. First expansion tried will be 0, than once, then twice etc. For
  example, `~extends*.methods` would search in `methods` collection in the
  current context object for the current name part. If not found expansion of
  `*` would took place and we would search in `~extends.methods` by iterating
  over `extends` collection without consuming part name (due to `~`) and
  searching by ref. name part inside `methods` collection of each iterated
  object. The process would continue (i.e. `~extends.~extends.methods` ...)
  until no more expansion is possible as we reach the end of inheritance chain.
- `^` - Bottom-up search. This operator specifies that the given path should be
  expanded bottom-up, up the parent chain. The search should start at the
  current AST context and go up the parent chain for the number of components in
  the current expanded path. Then the match should be tried. See the components
  example above using `^` in `extends`. For example, `^a.b.c` would start from
  the current AST level and go to the parent of the parent, search there for
  `a`, then would search for `b` in the context of the previous AST search
  result, and finally would search for attribute `c`. `^` is a marker applied to
  path search sub-expression, i.e. it doesn't apply to the whole sequence (see
  below).
- `,` - Defines a sequence, i.e. a sequence of RREL expressions which should
  tried in order.
  
Priorities from highest to lowest: `*`, `.`, `,`.

`~` and `^` are regarded as markers, not operators.

## RREL evaluation

Evaluation goes like this:
1. Expand the expression. Expand `*` starting from 0 times.
2. Match/navigate the expression (consume part names in the process)
3. Repeat

Due to expansion of `*` for now we should prohibit using of `*` more than once.

The process stops when either:
- all possibilities are exhausted and we haven't find anything -> error.
- in `*` we came to a situation where we consume all part names before we
  finished with the RREL expression -> error.
- We have consumed all path name elements, finished with RREL expression and
  found the object. If the type is not the same as the type given in the grammar
  reference we report an error, else we found our object.


## RREL processing

RREL expression are parsed when the grammar is loaded and transformed to AST
consisting of RREL operator nodes (each node could be an instance of `RREL`
prefixed class, e.g `RRELSequence`). The expressions ASTs are stateless and thus
it is an important possibility to define the same expression for multiple
attributes by using wildcard as the same expression tree would be used for the
evaluation.

In the process of evaluation the root of the expression tree is given the
sequence of part names and the current context which represent the parent object
of the reference in the model AST. The evaluation is then carried out by
recursive calls of the RREL AST nodes. Each node gets the AST context consisting
of a collection of objects from the model and a current unconsumed part names
collection, which are the result of the previous operation or, in the case of
the root expression AST node, an initial input. Each operator object should
return the next AST context and the unconsumed part of the name. At the end of
the successful search AST context should be a single object and the names parts
should be empty.

## Using RREL from Python code

RREL expression could be used during registration in place of scoping provider.
For example:

```Python
my_meta_model.register_scope_providers({
        "*.*": scoping_providers.FQN(),
        "Connection.from_port": "from_inst.component.slots"  # RREL
        "Connection.to_port": "from_inst.component.slots"      # RREL
    })
```

See [this comment](https://github.com/igordejanovic/textX/issues/111#issuecomment-441308211)

## Some examples

Here we collect examples/aspects (partly from the unit tests) to decide if they are relevant for a possible 
first implementation.

### Example-1 "method calls with inheritance"

#### Use Cases

 * **global full qualified name lookup** (`Cls.extends=[Cls|FQN]`)
 * **relative/local lookup** (`Call.method` depends on `Call.obj`).
   This might take the **extension of classes within the DSL**
   into account (`Cls.extends`) or not (two use cases).
 * The entire example **consists of two meta models**: one 
   for the class definition and one for the object instances
   and the calls of methods. The **model is distributed among 
   multiple model files**.

#### Grammars 

    Model: 
        imports*=Import
        pkg*=Pkg 
        cls*=Cls;
    
    Pkg: "package" name=ID
        "{"
            pkg*=Pkg
            cls*=Cls
        "}";
    
    Cls: "class" name=ID (
        ( "extends" extends+=[Cls|FQN][','])?
        "{"
            methods+=Method*
        "}"
        )?;
    
    Method: "method" name=ID;
    
    Import: 'import' importURI=STRING;
    Comment: /\/\/.*/;
    FQN: ID['.'];

and

    Model:
        imports*=Import
        obj*=Obj
        call*=Call;
    
    Obj: "obj" name=ID ":" ref=[Cls|FQN];
    Call: "call"
            obj=[Obj] 
            "."
            method=[Method];
    
    Import: 'import' importURI=STRING;
    Comment: /\/\/.*/;    
    FQN[noskipws]: parts+=ID['.'];

#### Non-RREL implementation

using built-in scope providers

    mm_program_supporting_inheritance.register_scope_providers({
        "*.*": scoping_providers.FQNImportURI(),
        "Call.method": scoping_providers.ExtRelativeName("obj.ref",
                                                         "methods",
                                                         "extends")
    })


#### RREL implementation

FQN for Classes (one line for each grammar, respectively)
    
    Obj.ref: ^pkg*.cls
    Cls.extends: ^pkg*.cls
 
 and

    Model:
        imports*=Import
        obj*=Obj
        call*=Call;
    
    Obj: "obj" name=ID ":" ref=[Cls|FQN];
    Call: "call"
            obj=[Obj] 
            "."
            method=[Method|ID|obj.ref.~extension*.methods]
    
    Import: 'import' importURI=STRING;
    Comment: /\/\/.*/;    
    FQN[noskipws]: parts+=ID['.'];

Open: multifile/importURI support

### Example-2 "hierarchical attribute references with arbitrary depth"

#### Grammar

    Model:
        structs+=Struct
        instances+=Instance
        references+=Reference;
    Struct:
        'struct' name=ID '{' vals+=Val '}';
    Val:
        'val' name=ID (':' type=[Struct])?;
    Instance:
        'instance' name=ID (':' type=[Struct])?;
    Reference:
        'reference' instance=[Instance] refs+=RefItem;
    RefItem:
        '.' valref=[Val];

#### Model

    struct A {
        val x
    }
    struct B {
        val a: A
    }
    struct C {
        val b: B
        val a: A
    }
    struct D {
        val c: C
        val b1: B
        val a: A
    }

    instance d: D
    instance a: A

    reference d.c.b.a.x
    reference d.b1.a.x
    reference a.x

#### Non-RREL implementation

Custom scope provider evaluating the list index of the
current RefItem (the first one is special, else
use the previous RefItem as start element). See unittest
test_hierarchical_data_structures_referencing_attributes.py.

#### RREL implementation

Easy: no need for a RefItem. 

    Model:
        structs+=Struct
        instances+=Instance
        references+=Reference;
    Struct:
        'struct' name=ID '{' vals+=Val '}';
    Val:
        'val' name=ID (':' type=[Struct])?;
    Instance:
        'instance' name=ID (':' type=[Struct])?;
    Reference:
        'reference' instance=[Instance] ('.' ref=[Val|FQN|instance.(type.vals)*])?;
    FQN[noskipws]: parts+=ID['.'];
