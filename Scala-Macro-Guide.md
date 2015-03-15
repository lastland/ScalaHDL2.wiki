For what are macros and the basics of Scala macros, please check this post: http://docs.scala-lang.org/overviews/macros/overview.html

In ScalaHDL, macros are used to accomplish some important features, for example, in methods `module` and `moduleImpl` in `BasicOps.scala`, we use macros to traverse the parameter list of the enclosing class, and configuring these parameters.

However, using Scala macros requires knowledge of Scala AST while, unfortunately, there are only limited resources on this. This page provides a guide to how to use Scala AST to construct the basic statements in Scala.

### How to Get the AST of an Expression

In a Scala shell:

    scala> import scala.reflect.runtime.universe._
    import scala.reflect.runtime.universe._
    
    scala> showRaw(reify { val a = List() }.tree)
    res1: String = Block(List(ValDef(Modifiers(), TermName("a"), TypeTree(), Ident(scala.collection.immutable.Nil))), Literal(Constant(())))

### Literal and Identifiers

Scala Expression | AST
-----------------|-----------------------
 `1`             | `Literal(Constant(1))`
 `a`             | `Ident(newTermName("a"))`
 `a.method`      | `Select(Ident(newTermName("a")), newTermName("method"))`

### Method Calls

Scala Expression | AST
-----------------|-----------------------
`a.method()`     | `Apply(Select(Ident(newTermName("a")), newTermName("method")), List())`
`a.method(1, b)` | `Apply(Select(Ident(newTermName("a")), newTermName("method")), List(Literal(Constant(1)), Ident(newTermName("b"))))`
`a(1, b)`        | `Apply(Select(Ident(newTermName("a")), newTermName("apply")), List(Literal(Constant(1)), Ident(newTermName("b"))))`
`a + 1`          | `Apply(Select(Ident(newTermName("a")), newTermName("$plus")), List(Literal(Constant(1))))`
`new A(1)`       | `Apply(Select(New(Ident(newTypeName("A"))), nme.CONSTRUCTOR), List(Literal(Constant(1))))`

### Definitions

Scala Expression | AST
-----------------|-----------------------
`val a = 1`      | `ValDef(Modifiers(), newTermName("a"), TypeTree(), Literal(Constant(1)))`
`(i) => i`       | `Function(List(ValDef(Modifiers(Flag.PARAM), newTermName("i"), TypeTree(), EmptyTree)), Ident(newTermName("i")))`

### Miscs

Scala Expression | AST
-----------------|-----------------------
`{ 1; 2; 3 }`    | `Block(List(Literal(Constant(1)), Literal(Constant(2))), Literal(Constant(3)))`


### Other Resources

For more complicated examples, check: https://github.com/wolfe-pack/wolfe/wiki/Scala-AST-reference