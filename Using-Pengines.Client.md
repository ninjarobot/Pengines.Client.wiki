_An introduction to working with Prolog from F# using the Pengines.Client._

## Prolog Fundamentals

### Logic Programming
Logic programming made entirely by defining logical statements.  In Prolog, you define things that are `true` and send the Prolog engine off to find solutions that fit your query that are `true` statements.

### Terms

The language is conceptually simple.  The fundamental building blocks are `terms`, which represent everything in an application.  All of the data is defined in terms, operators are terms, predicates and logic are also terms.

```fsharp
type Operator = 
    | Infix of Term * string * Term
    | Prefix of string * Term
    | Postfix of Term * string

and Term =
    | Atom of string
    | Number of decimal
    | Variable of Name:string
    | ListTerm of Term list
    | CompoundTerm of Functor:string * Terms:Term seq
    | DictTerm of Map<string, Term>
    | Operator of Operator
```

An `atom` is effectively a fixed string, that you would use in a larger predicate.
* hello
* 'Hello, my name is Jeff.'
* super_power

A `number` is a constant number, and may be an integer or floating point number.
* 42
* 99.9999999

A `variable` is a placeholder for solutions to a Prolog query.

## Pengines
Pengines is a SWI-Prolog module that allows prolog code to be executed in a sandbox, in it's own thread with a dedicated dynamic clause database and queues for processing requests and returning responses.  This makes it possible to build a distributed applications running in a Prolog engine.  An HTTP server runs on top of this to serve as a back end for applications using the Pengines.Client.  The Pengines server can run on Windows, Linux, or macOS.

#### Limitations
* The sandbox only loads a few modules by default.  All the standard Prolog modules are there, but modules like `clpfd` (Constraint Logic Programming over Finite Domains) are not loaded because they are not considered "safe" because they may have side effects like accessing the filesystem or loading foreign extensions.  However, they may be added, but you'll need to review them and understand the context in which you use them.

#### Alternatives
* Load SWI-Prolog by the native interface using P/Invoke.  This is relatively complex due and also subject to threading complications.  You'll need to ensure there is no concurrent use of various parts of the native SWI-Prolog infrastructure.
* Embedded Prolog - there are implementations of Prolog in other languages and frameworks that are suitable for embedding.  Many are missing common predicates and optimizations that are in SWI-Prolog.
* Command line processes - SWI-Prolog goals can be evaluated directly on the command line, albeit there can be scalability issues with a process per request, and it's quite possible for simple prolog applications to recurse indefinitely.  This infinite recursion is prevented by Pengines, but a CLI process would run until overflowing the native stack.