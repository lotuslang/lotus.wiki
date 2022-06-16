# Algebraic Discriminated Unions vs Enums

Although I originally planned for enums to support ADU-like behavior,
I'm having trouble seeing how to combine that with the inheritance/extension
mechanic that they currently have.

So for now, I've decided to put ADUs in a different kind of types,
but I'm still hesitant about that. Part of me wants to implement the
same kind of "fast extension" as enums have but for unions, but
this brings up two problems :

- If I do that, ADUs would basically just be a superset of
enums, so what would I say when people ask me what they
should use ? Enums are definitely going to be faster
since they're basically just ints, but that's kind of
just implementation detail and shouldn't be the primary
reason why you'd prefer a structure over another; we need
to clearly define a semantic reason why

- What syntax do we even use for that ? Cause we're gonna have the
same kind of repetition problems as struct/records :/