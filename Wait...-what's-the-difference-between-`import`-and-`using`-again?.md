So, uh, I guess this is what happens when you rush out top-level
parsing and then don't work on your language project for months.

Anyway, on the bright side, this has made me realize something:
I would never write a `using` statement if it actually worked
like [the one message about it in the codebase says it does](https://github.com/lotuslang/lotus/blob/f1904d38857b67dff385d2d81ebacdd37f453e8e/src/Compiler/Syntax/Parslets/TopLevelParslets/ImportParslet.cs#L73-L80). Given that, in lotus's current state, namespaces
can contain all kinds of stuff, doing `using foobar;` would add
a lot of functions to the current score, completely polluting it.

> So, why not just remove `using` and only use `import`?

Why not, although now that you mention it... what does *that* even
do?

Well it turns out, that wasn't very clear in my mind either. I mean,
I used both constructs in my [lotus samples](https://github.com/lotuslang/lotus-projects/tree/b8272f2ef1f798ec7a1f9ee5bad827e87d405bff),
and they seem to act the same way there too. If you look at [tic tac toe's
main.lts](https://github.com/lotuslang/lotus-projects/blob/b8272f2ef1f798ec7a1f9ee5bad827e87d405bff/projects/tic-tac-toe/main.lts),
for example, it uses `import` both for namespaces like `fmt` and
`console`, and for types like `HashMap`; on the other hand, [guess a number's
main.lts](https://github.com/lotuslang/lotus-projects/blob/b8272f2ef1f798ec7a1f9ee5bad827e87d405bff/projects/guess-a-number/main.lts)
uses `using` to... import namespaces?

So, here's the core conflict at play here: importing a namespace means
*in some way* adding to the scope both

  - functions, which you usually to qualify (e.g. `console.readKey()`),
  - types, which are usually not qualified, since that can get very heavy
    very fast (imagine writing a function that takes two `collections.KeyValuePair<T, V>`s,
    that'd be a hell of a lot of typing)

And that's the assumption the samples are written with. However, nowhere
is this actually written down, and the way you'd make the current system
work like this is actually a bit of a mystery.

Here are a few ways we could make it work nicely along the scoped/not-scoped

> **Note**: Except where stated otherwise, all of those examples/proposals
> allow specifying multiple names in the import-list:
> ```
> import { readKey, readLine } from std.console;
> using { console, fmt } from std;
> import { HashMap, StringBuilder };
> ```

## The One to Rule Them All
  - Only one keyword for imports (e.g. `import` or `using`)
  - Import types into scope, but require qualifying functions

Pros:
  - Easily use a lot of types from a namespace
  - Perfectly follows traditional conventions

Cons:
  - Absolutely no freedom for neither library authors OR end users

## `using` is qualifying, `import` isn't
  - `using std.console` -> `console.readKey()`
  - `import HashMap from std.collections` ->
    `new HashMap<int, string>()`

Pros:
  - Ambivalent, since you could technically write `import console
    from std` to import all the functions into the scope, or just
    `import readKey from std.console` to import a common function

Cons:
  - Requires specifying every type you want to import into the current
    scope, which can become quite annoying and hold back API discovery
    a lot
  - The choice/difference between the two can be pretty confusing for
    new users
  - Library authors have relatively little control

## `using` for packages, `import` for namespaces
> Need to explore this one further, it's not really clear in my mind,
> but I think it looks kinda promising

  - Clear separation
  - Neatly encapsulates most common distribution and use of namespaces
  - Forces library authors to think about their lib's structure but
    still gives them freedom

Pros:
  - Satisfies my lil weird brain by giving everything a clear, unambiguous
    structure :)

Cons:
  - Kind of awkward to actually work with as an author

> **Note**: One other thing we need to worry about is: how are you
> supposed to import generic types? do you just do `Foo<T, U>` or `Foo`?
> maybe `Foo<,>`? For example, importing a type with 4 type parameters
> might become a bit heavy and take unnecessary space with the first
> syntax, but the second one is a bit too vague/generic, will the third
> one can becoming a bit disorienting and annoying to maintain when
> there's too many type params, similarly to the first one.