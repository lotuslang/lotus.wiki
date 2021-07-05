Reminder :

- `in` means that a generic parameter is **contravariant**, i.e. if a function requires a `Number`, and you have it an `Integer`, it's still valid.
  
  - A declaration of a variable would be like : `IFoo<Number> <- IFoo<Integer>`, i.e. `Base <- Derived`.

- `out` means that a generic parameter is **covariant**, i.e. if a function outputs an `Integer` and you want a `Number`, it's still valid.
  
  - A declaration of a variable would be like : `IBar<Integer> <- IBar<Number>`, i.e. `Derived <- Base`.

- Those are the reasons you cannot declare an interface with `in T` and have a function that **out**puts `T` (and vice versa), because then that would mean that you could have `IAdder<Number> adder = new IAdder<Integer>()` with a method `T IncreaseByHalf(T n) => return n + (n / 2)`, which would obviously return  a `Double` in case of an odd integer, but since the interface is declared as `in T`, then `Integer result = adder.IncreaseByHalf(55)`, and then everything breaks.

Let's use an example from the compiler

```csharp
interface IConsumer<out T> where T : Node {
    public T Consume();
    public bool Consume(out T);
}

interface IVisitor<in TNode, out TOut> where TNode is Node {
    public TOut Visit(TNode);
}

interface IPrinter<in T> : IVisitor<T, string> where T is Node {
    public string Print(T);
    private string IVisitor.Visit(T node) => Print(T node);
}

public record Node(string Rep, Location Loc);

public record Statement(string Rep, Token Tok)
    : Node(Rep, Tok.Location);

public record Class(string Name, Token Keyword, AccessLevel Level)
    : Node("class " + Name, Keyword.Location);
```

This means that those declarations are valid :

```csharp
IConsumer<Node> consumer = new DefaultConsumer<Statement>();

IPrinter<Statement> printer = new DefaultPrinter<Node>();

// It will be given type Node, but it is always a statement
// because the underlying consumer always *OUTPUTS* statements 
Node current = consumer.Consume();

var stmt = (current as Statement);

stmt != null; // always true, because current will always be a statement

// Statement is derived from Node, so the printer can use it, because
// it accepts any Node
var text = printer.Print(stmt);
```

What keywords should we choose to indicate contra- and co-variance ?

- `in` and `out` seem like pretty good choice for the *effect* and *purpose* of variance, **but** they don't give much clue as to which classes are allowed and how you're supposed to use the type

- `child`/`derives` and `parent`/`bases` *kinda* give more of a clue as to which classes you can use, i.e. with `IFoo<child T>` you can use any class that is derived from T, and with `IFoo<parent T>`, you can use any class that is a base for T. **However**, they don't really help figuring out which one to use for input and output