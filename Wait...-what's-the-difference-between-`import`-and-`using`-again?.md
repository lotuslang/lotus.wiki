So, uh, I guess this is what happens when you rush out top-level
parsing and then don't work on your language project for months.

Anyway, on the bright side, this has made me realize something:
I would never write a `using statement` if it actually worked
like [the one message about it in the codebase says it does](https://github.com/lotuslang/lotus/blob/f1904d38857b67dff385d2d81ebacdd37f453e8e/src/Compiler/Syntax/Parslets/TopLevelParslets/ImportParslet.cs#L73-L80). Given that, in lotus's current state, namespaces
can contain all kinds of stuff, doing `using foobar` would add
a lot of functions to the current score, completely polluting it.

> So, why not just remove `using` and only use `import`?

Why not, although now that you mention it... what does *that* even
do?

Well it turns out,that wasn't very clear in my mind either. I mean,
I used both constructs in my [lotus samples](https://github.com/lotuslang/lotus-projects/tree/b8272f2ef1f798ec7a1f9ee5bad827e87d405bff),
but even then, they seem to act the same way.