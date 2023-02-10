So, uh, I guess this is what happens when you rush out top-level
parsing and then don't work on your language project for months.

Anyway, on the bright side, this has made me realize something:
I would never use `using` if it actually worked like [the one
message about it in the codebase says it does](https://github.com/lotuslang/lotus/blob/f1904d38857b67dff385d2d81ebacdd37f453e8e/src/Compiler/Syntax/Parslets/TopLevelParslets/ImportParslet.cs#L73-L80). Given that, in lotus's current state, namespace
can contain all kinds of stuff, including a lot of functions,
which could completely pollute the current score.

So, why not just remove `using` and only use `import`? Why not,
although now that you mention it... what does *that* even do?