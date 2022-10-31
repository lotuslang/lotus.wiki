TL;DR: See [Open Questions](#open-questions) for stuff todo

At a glance, it might seem that, if a function declares that it won't mutate a parameter, then you could safely pass it a mutable variable/value. However, behind the scenes, that method might *store* the parameter somewhere else for later. Therefore, it needs to make sure the value won't change between its store and its use. Right, now we don't have any mechanism for that, which is a complete hole in the immutability safety "contract."

## What could possibly go wrong ?

Let's just write a small program that prints a growing list of numbers, and we'll work from there.

```rust
var arr = int[]; // arr is a reference to a mutable obj at addr 0xABCD

for (int i = 0, i < 10, i++) {
    arr.add(i); // mutates stuff at 0xABCD, but arr is still a ref to 0xABCD
    print(arr); // passes a ref to 0xABCD as an immutable obj
}

/* Output:
[ 1 ]
[ 1, 2 ]
[ 1, 2, 3 ]
...
*/
```

So far, so good; `print` takes a reference to an immutable object and throws it away once its done.

However, what if we wanted to replace that simple 'print' call with a function that stores it for later (`add_to_log`) and only prints it when asked to (`flush_log`) ? As long as `add_to_log` never mutates its parameter, that should have exactly the same end effect as before, right?
 
```rust
var arr = int[]; // arr is a reference to a mutable obj at addr 0xABCD

for (int i = 0, i < 10, i++) {
    arr.add(i); // mutates stuff at 0xABCD, but arr is still a ref to 0xABCD
    // passes a ref to 0xABCD as an immutable obj
    add_to_log(arr);
}

flush_log(); // uses its ref to 0xABCD to print stuff

/* Output:
[ 1, 2, 3 ]
[ 1, 2, 3 ]
[ 1, 2, 3 ]
...
*/
```

## What *did* go wrong and how to prevent it

Shouldn't that have worked? After all, `add_to_log` never needs to *mutate* its parameters, it just stores a ref to them to print later.

It just... stores it... for.. *later*...

Uhm.

The problem, as you probably guessed, is that for `add_to_log` to work properly the parameter needs to *actually* be immutable. We therefore need a way for the caller to promise `add_to_log` it won't modify the value its passed after the call.

One way to do that would be through cloning: 
```rust
// copies the content of `arr` (at 0xABCD) to e.g. 0x1234,
// and passes a ref to the new array as an immutable obj
add_to_log(arr.clone()); // todo(syntax): why not have a shorthand/syntax sugar/operator (?) like `new arr` for cloning 

/* ... */

flush_log(); // uses its ref to 0x1234 to print stuff
```

That would work fine here, where we're constantly modifying things in a loop. This is basically the only way to do this if we want to keep the same algorithm/code shape.

However, if we suddenly only needed to print the list *after* the loop, it would be uselessly expensive to clone it at the end, since we wouldn't be modifying it afterwards anyway, promise. This, by default, is what the compiler will try to enforce.

Here's an example:

```rust
var arr = int[]; // arr is a reference to a mutable obj at addr 0xABCD

for (int i = 0, i < 10, i++) {
    // completely fine mutating, since arr is still mutable here
    arr.add(i); // mutates stuff at 0xABCD, but arr is still a ref to 0xABCD
}

// this "locks down" arr as an immutable variable after this statement, preventing you from modifying it
add_to_log(arr); // passes a ref to 0xABCD as an immutable obj

// arr.add(-1); // INVALID -- arr is now a ref to an immutable value, but int[].add requires mutable self

flush_log(); // uses its ref to 0xABCD to print stuff
```

And bam! No copy needed, we can mix mutability and immutability almost seamlessly while reaping the benefits of both. "Turning" a mutable variable into an immutable one is called ***transmutating***. Not that it's a well-researched academic thing, I just think it sounds cool. You're welcome.

## Open questions

### 1. Syntax

I kinda hand-waived how add_to_log was actually defined, and that's because... i don't have any idea what the syntax for this might be! Especially since this will probably not impact *just* parameter declaration (cf below).

Since this is basically a lifetime-like issue, it might seem wise to ~~steal~~ *take inspiration* from rust's lifetime annotations. However, those are, honestly, pretty hard to decipher a lot of the time. It might also make sense to look into C# 11's scoping/ref-fields annotations, which are more keyword based, despite being more limited.

Ultimately, I neither want to pollute parameter lists with unnecessary keywords nor want to add brainfuck-looking `<'a>` annotations to everything in my life.

Besides, the only idea I have right now for keywords would be "readonly" for parameters that need to be immutable beyond the function call's scope. However, it does pose the question of whether we should have a syntax for "scoped" immutability. Fundamentally, it comes down to which one will be most used in average programs, *as well as* which approach we want to encourage, since the most natural/hassle-free one will probably be preferred.

### 2. Transmitting/encoding immutability scoping (im-scoping) info

Let's say we have settled on a syntax for im-scoping parameters. What if we want to be able to pass that info to "downstream" functions/variables/consumers?

For example, let's look a little bit more closely at the humble array indexer. How would you qualify the mutability of the expression `someArray[5]`? Well, it depends on the array's mutability itself. If it's immutable, then the element/expression value inherits the same kind (and scope!) of immutability as the array. However, if the `someArray` *is* mutable, then that value is mutable as well. So what should we do if we want to return it as an immutable obj? If we send it to `add_to_log` like earlier, it might get modified before getting printed, so we need to ake sure to annotate that it's only immutable in the scope of... uhm... ummmmmmm... Well there's not really any way to know, is there ? It's not the caller's scope, since a function might do `add_to_log(someArray[5])` and then immediately mutate the array. However, we don't want to have to *clone* the value each time; that's half the point of having immutability in the first place, to avoid weird defensive cloning everywhere.

So we need a way to tell the 'caller', "hey, this is immutable for now, but beware that it's still a ref to a **mutable** obj, so while *you* can't change it directly, other actions/forces could, so you might wanna make a copy of it if you plan on re-using this after the expression." And that, my friend, is what designers wake up in a cold sweat about. Now excuse me as I get ready to sleep; i'm exhausted, and I've spent all day trying to write a document that *will* actually be readable and understandable by future me. I'll go back to this tomorrow if I have anything new (including problems/questions), but otherwise i'll keep leaving todo notes around lotus-projects.