# Just's decisions

Each decision as Tankun made it, newest last, with his words. Sol is a fork of Go: what isn't decided here is Go's.

## D1. Sol is a full fork of Go, going its own way

2026-11-30.

**Chosen.** Sol starts as a fork of Go's own code, compiler included, and becomes its own language. It doesn't
follow Go's releases: fixes from Go are copied over only when wanted. Go's compiler is written in Go, so Sol's
starts in Go too, and can later be rewritten in Sol once Sol compiles itself (bootstrapping). Go's BSD licence is
kept: its notice stays with its code, and Go's name and gopher are never Sol's brand.

**Weighed.**
- A language that compiles to Go, as TypeScript sits on JavaScript, with no compiler to maintain. Sol couldn't change
  what Go's compiler does.

**Why this won.** A fork can change anything, and starts from a fast, finished compiler.

**Tankun's words.** "Kinda feel like forking Go, calling it Sol, and making it become more Tankun", "Full fork seems
more fun, honestly. And like it doesn't mean we have to always merge, it's not like a subset", "Yeahhhh, that seems
very fun, and a lot more doable. Since we're stealing Go's work legally"

## D2. `@` marks a limb, as Cyborg has it

2026-11-30.

**Chosen.** Sol takes Cyborg's limbs (Cyborg 9.1, D334, D335): `@` followed by a path with `::` marks something from
a limb, a compiler extension that runs while the program is built, never in the built program, as in
`@std::println(…)`. Go's compiler has no way to load extensions, so Sol adds one. How far Sol follows the rest of
Cyborg's limbs, a bare `@` for builtins among it, is still open.

**Why this won.** A search for `@` finds everything the compiler does beyond the language.

**Tankun's words.** His first sketch of Sol, which says `@` means a limb, by Cyborg's definition, has code.

## D3. Every name owns its value, as in Wax, with `share` and `copy` where it should show

2026-11-30.

**Chosen.** Sol takes Wax's memory model (Wax D15, D186): after `b = a`, changing `b` never touches `a`, slices and
maps included, unlike Go, where they quietly share. Memory words say what happens where it should be seen: `share`,
for two names that are one value, and `copy`, to show a real copy happening, since a Go programmer may expect
sharing there.

**Why this won.** Go's quietly shared slices and maps are a classic surprise; in Sol nothing is shared unless it's
written.

**Tankun's words.** "Also, Sol would use a Wax-style memory model paired with memory words when should, like `share`
or `copy`", "Just really about making it visible, since we're a forked Go, so it may not be expected"

## D4. Goroutines stay, and Sol has no data races

2026-11-30.

**Chosen.** Sol keeps Go's goroutines and channels, and with D3's memory model promises no data races: no two
goroutines can reach the same changeable memory except through a lock, and code that would is refused when compiling.
- **A value that goes to another goroutine,** sent on a channel, passed to `go f(x)`, or used inside a `go func()`,
  is handed over when the sender never reads it again (as Wax D186 lets a name go after its last read), and copied
  otherwise. Either way each goroutine has its own, so ordinary values keep plain, fast counts.
- **A `share` value is the only thing two goroutines can hold at once.** Its counts are atomic, and its insides can be
  read or changed only while holding its lock, as in a `lock total … end` block; anywhere else is refused.
- **A global that can change must be `share`;** a plain global is a constant.
- **Go's `unsafe` stays behind a clearly marked door,** found by a search. Which door is still open.

```
results = build_report()
ch <- results          // handed over: results isn't read again
log <- copy stats      // stats is read again below, so it's copied
show(stats)
```

Race conditions, where a result depends on which goroutine gets somewhere first, are still possible, as in every
mainstream language.

**Weighed.**
- Atomic counts on every value, as Swift has them. Every copy pays, shared across goroutines or not.
- A type that says whether a value can cross goroutines, as Rust's `Rc` and `Arc`. More to write, for what handing
  over or copying already gives.

**Why this won.** Only what's written `share` pays for atomics and locks, and a data race can't be written, where Go
catches them only with a detector while testing.

**Tankun's words.** "Soclets/Sol, Y.
Also, I heard this memory model forces atomic?", "Well, I think Sol obvious needs gorounyines", "Will we have
races?", "Wait, how does it even promise no data races?", then, asked "With all five closed, two goroutines touching
the same memory at once can't be written, so the compiler refuses it.", the owner chose: "Y"

## D5. A type meets an interface only by saying so: `meets Scored, Named`

2026-11-30.

**Chosen.** A type lists the interfaces it meets on a `meets` line at its top, as Wax's D167 has it, and the compiler
checks there and then that it has every method each one asks for. A type that doesn't say so doesn't meet one, even
with the right methods. Following Go's brackets, the list has none, as Go writes `var hp, mp int`:

```
record player
    meets Scored, Named
    name text
    kills int
end
```

Whether Sol keeps the word "interface" or takes Wax's "requirement" (Wax D168) is open.

**Weighed.**
- Go's silent matching, where any type with the right methods counts. A type doesn't show what it meets, and a typo in
  a method's name quietly stops it counting.
- `meets [Scored, Named]`, as Wax writes it. Go's brackets never hold a plain list of names.
- `{ }` around the list. In Go, `{ }` holds a block or a value's contents.

**Why this won.** Reading a type shows what it meets, and a missing or misspelt method is caught at the type.

**Tankun's words.** "Yeah, we'll have to change some", "We use Go's brackets rule, so that's illegal. Leave out the
brackets thereM", "Or wait, is it supposed to use `{}`?", then, asked "So `meets Scored, Named`, with no brackets, is
what Go itself would do.", the owner chose: "Ah yes"

(Changed by D6: `meets` can also be written where the interface is declared.)

## D6. Wax's way for interfaces: generics and `one_of`, no interface values, `case rest` for a catch-all

2026-11-30.

**Chosen.**
- **An interface only limits a generic,** as Wax's requirements do (Wax D166 to D168). It's never a value's type, so
  Sol has no interface values and none of Go's casts that can fail while running, as `x.(Goblin)`. A generic is still
  open: any type that meets the interface can be passed, as `proc read_all<?R: Reader>[source: ?R]`.
- **A value that can be one of several kinds is a `one_of`,** read with `match`, as in Wax (Wax D35, D37).
- **A `match` covers every case, or says it doesn't with `case rest`,** a catch-all written where a reader sees it,
  unlike Wax, which has none (Wax D37). A `match` without `case rest` keeps Wax's promise: a case added later shows
  every place that has to handle it.
- **`meets` can be written on either side** (changing D5): on the type, or where the interface is declared, as "the
  `File` type meets this `Reader`", so the team that owns an interface can fit another team's type to it without
  changing that type's code, as Go's silent interfaces allow and Rust's rules do.
- **Go's library is rewritten** from interface values to generics.

The one thing Sol can't say: a list mixing kinds nobody listed in advance, as types loaded while a program runs.

**Weighed.**
- Go's interface values, which the design session recommended, with their crash points taken out. Open sets of mixed
  kinds and Go's library as it is, for slower calls and checks made while running.
- Wax's way as it is, with no catch-all. A `match` over many kinds that cares about two would list them all.
- `meets` on the type only (D5). At a big team's scale, every new interface would mean asking another team to change
  its code.

**Why this won.** Every call is known when compiling, a value is never a wrong guess, and adding a kind shows every
place to update; `case rest` and `meets` on either side keep the typing and the teams' independence close to Go's.

**Tankun's words.** "Then ask?", "Uh, yk we're gonna change Go's err handling too, right?", "So, how does Wax do
interface shit?", "What's better? Like, pros and cons", "Then fuck Go's way? I mean, like... Hm, is not allowing auto
gonna take that much more typing? Is it like the SPARK Platinum case where you would have to every possibility. Yk?",
"Isn't Go a fucking big team lang? Holy shit, how is it so loose?", "So, what if we do Wax but allow a catch all?",
"Would that help big teams a lot?", then, asked "So it's a net win for big teams, as long as `meets` can be written
on either side.", the owner chose: "Y"

## D7. An interface is called a `requirement`, as in Wax

2026-11-30.

**Chosen.** What limits a generic (D6) is a **requirement**, declared with `requirement Name … end`, as Wax's D168
has it. A type `meets` one (D5). The full word is written only where one is declared; where one is used, its name is
written, as `<?R: Reader>`.

```
requirement Reader
    proc read(r ?Self) text
end
```

(The line inside is a sketch: Sol's procedures aren't decided yet.)

**Weighed.**
- Go's `interface`. Sol's can't be a value's type (D6), so the old word would tell a Go programmer the wrong thing.
- `requi`, which Wax weighed too (Wax D168). A clipped form, as Wax D157 took back, and the word is only written
  where one is declared.

**Why this won.** "Meets a requirement" reads as English, and the new word shows it isn't Go's interface.

**Tankun's words.** "Could be `requi`, since yk? It's like... Yeah stuff", "Show me requi", then, asked "So I'd keep
the full word, **`requirement`**, as Wax has it.", the owner chose: "Full"

## D8. `text` is always valid UTF-8, and its length always names its unit

2026-11-30.

**Chosen.**
- **Go's `string` is called `text`,** as in Tankun's sketch and Wax.
- **A `text` is always valid UTF-8.** Making one from raw bytes checks them and can fail; raw bytes are a
  `list[byte]`. A Go string can hold any bytes.
- **Its length always names its unit,** as Wax's D65 had it, and a bare `len` on text is refused, with the three as
  the fix. Go's built-in `len` takes them as narrowings:
  - `len.egc(t)`, extended grapheme clusters, what a person sees as one character: 👍🏽 is 1;
  - `len.ucp(t)`, Unicode code points: 👍🏽 is 2;
  - `len.bytes(t)`, its UTF-8 bytes: 👍🏽 is 8.
- Lists and other collections keep a bare `len`, since an item is never ambiguous.

How a text is reached by position and walked through is still open.

**Weighed.**
- Graphemes by default, as Wax's D66 changed D65 to, so Wax counts what people see. A Go programmer's `len` means
  bytes, so a bare `len` meaning graphemes would compile and quietly give other numbers; systems code wants bytes as
  often as characters; and counting graphemes means walking the text.
- Bytes by default, as Go has it. `len("café")` is 5, which is rarely what a person means.

**Why this won.** No single count is right most of the time in a systems language, so the unit is written, and a Go
programmer's habit can't quietly give a wrong number, the reason D3 writes `copy`.

**Tankun's words.** "Show me Go type names, and suggest", "Y", "Doesn't Wax assume egc?", then, asked "So Wax keeps
D66, and Sol takes D65: `len.egc`, `len.ucp` or `len.bytes`, always named, with `text` always valid UTF-8.", the
owner chose: "Y"

(Changed by D14: the type is written `Text`.)

(Changed by D19: a length is the fact `xs.len`, and text's are `name.len.egc`, `name.len.ucp` and `name.len.bytes`.)

## D9. Methods are called `x:meth`; an item is `items[offset: i]`; a piece is `items:piece(from:, before:)`

2026-11-30.

**Chosen.**
- **A method is called with `:`,** as `goblin:hit(5)`, as Lua does, so a field (`goblin.hp`), a narrowing
  (`len.bytes`) and a method each look different on the page, where Wax tells the last two apart only by colour
  (Wax D164, Unio D197).
- **An item is reached with `[offset: i]`,** counting from 0 as Go does: `items[offset: 0]` is the first. The label
  is required; a bare `items[0]` is refused, and there's no `pos:`, so there's one way to write it.
- **A piece of a list is `items:piece(from: 1, before: 3)`,** items 1 and 2, with the end left out, Go's own style:
  `before` minus `from` is the number of items. There's no `to:`. Under D3 a piece is a new list, not a window onto the
  old one, and a method call shows the work.
- **Go's `a[1:3]` is gone,** since `lo:hi` would read as calling method `hi` on `lo`.

The rule behind the labels: wherever a number's meaning depends on the reader's habits, it carries a label. Readers
from Lua or Wax count from 1, and readers of calls shaped like `sub(1, 3)` split on whether 3 is included.

**Weighed.**
- `items[i]` with no label, counting from 0, as every Go programmer reads it. Readers from other languages don't.
- `items:piece(1, 3)` with no labels: a new form, with no Go habit behind it, and other languages split on the end.
- Both `to:` and `before:`, as Wax's `range` has (Wax D99): two ways to say one piece, where Sol takes Go's one.

**Why this won.** Each kind of access looks like itself, and no number in brackets can be read two ways.

**Tankun's words.** "Btw, Sol methods would probably be used via `x:meth`", "What does 1:3 mean in Go?", "So, we just
have none of those, and slap on `items[offset/pos: num]`?", "Or just no idx label? And assume offset?", "Do we remove
from to?", "But wait, you just said the opposite to idx, because of the opposite reason?", "Should have said that in
the first place", "Or just require labels everywhere? Not literally everywhere, but yk", "So, if we go one style like
Go. Should we remove to too?", then, asked "So I'd **drop `to:`, keep `from:` and `before:`**, with `[offset:]` and
`x:meth` as before.", the owner chose: "Y"

(Changed by D10: methods are called with `.`, as `goblin.hit(5)`, and a piece is `items.piece(from:, before:)`.)

(Changed by D16: there are no labels; an item is `xs[0]` and a piece `xs.piece(1, 3)`.)

## D10. Methods are called with `.` after all

2026-11-30.

**Chosen.** A method is called with `.`, as `goblin.hit(5)`, as Go and Wax do (Wax D164), replacing D9's
`goblin:hit(5)`. Its `()` tell it from a field, as `goblin.hp`; a narrowing, as `len.bytes(name)`, is told apart by
what comes before the `.`, a procedure rather than a value, as in Wax. A piece of a list is `items.piece(from: 1,
before: 3)`. The rest of D9 stands.

D9 dropped Go's `items[1:3]` partly because `lo:hi` would read as a method call, which no longer applies. The piece
stays a method for D9's other reasons: under D3 it's a new list, so a call shows the work, and its numbers carry
labels.

**Weighed.**
- `goblin:hit(5)` (D9). It looks like a label, as `by: 3`.
- `goblin|hit(5)`. Go's `|` is bitwise or, so `a | b` and `goblin|hit()` would differ only by spaces, and Wax's
  slides use `|>`.
- `goblin->hit(5)` and `goblin=>hit(5)`. Both read as turning one thing into another, `=>` even more so.
- `goblin#hit(5)`, as Ruby's and JavaScript's docs name methods, recommended by the design session. Unneeded, since
  the `()` already show a call.

**Why this won.** The `()` already say it's a call, so a new symbol bought little.

**Tankun's words.** "Actually, I think `goblin:hit()` to `goblin|hit()` or something. Since it also clashes with
labels a bit", "It looks like transformation, what about fat arrow?", "Or just fuck it? Since it already has `()`
And go back to dot", then, asked "So, methods back to `.`, with D9 otherwise as it is.", the owner chose: "Y"

(Changed by D16: a piece is `xs.piece(1, 3)`, with no labels.)

## D11. Sol is renamed Just, and its package manager is the command people type

2026-11-30.

**Chosen.** The language is called **Just**, as in "just ship", in place of Sol. Its package manager, still to be
named, is the command people type, as Rust's `cargo build` is, so the language's own name never needs to be a command.
Decisions before this one keep the name Sol, as written at the time.

**Weighed.**
- Keeping Sol. Solidity's files end in `.sol`, and a well-known Lua library is called sol2.
- Just with `just` as its command. `just` is already a popular command runner (casey/just), installed on many
  developers' machines, and only one program can answer to a command's name.

**Why this won.** The name says what the language is for, and naming the command after the package manager keeps it
clear of the `just` that's already installed.

**Tankun's words.** "Should we raname Sol to Just? It's like just ship, yk?", "What is Just CLI used for?", "That's
all? Really? That shit is... Yeah, it's very small", "Well, we'll have to name our PM", then, asked "Rename to Just?",
the owner chose: "Y"

## D12. Just has its own naming convention, and "public" is a word, not a capital letter

2026-11-30.

**Chosen.** Just doesn't follow Go's naming convention. In Go, a capital first letter makes a name public, usable
from other packages, as `Enemy` and `HP`, so Go's names are `MixedCaps`. In Just, whether a name is public is said
with a word, and its spelling only spells it. Which word, and Just's convention itself, are still open; the design
session's recommendation for the convention is Wax's D24, lowercase words joined by `_`, as `max_hp`.

**Weighed.**
- Go's convention as it is. Being public would rest on one letter's case, with nothing written to say so.

**Why this won.** Being public is said where it's read, as Just writes `copy` (D3), units (D8) and labels (D9). No Go
package compiles under Just unchanged anyway (D3, D6), and the standard library is rewritten for D6, so there's no
compatibility to keep.

**Tankun's words.** "Should we have our own naming convention or follow theirs?", then, asked "Own convention, with
public written as a word?", and, after a flood alert in between, the owner chose: "Y"

## D13. Names are lowercase words joined by `_`, as Wax's D24 has them

2026-11-30.

**Chosen.** A name is lowercase words joined by `_`: `max_hp`, `new_goblin`, `load_level`, where Go writes `maxHP`,
`NewGoblin` and `loadLevel`. The rest of Wax's D24 comes with it: letters `a` to `z` and digits, starting with a
letter, with `_` never at the start or end, nor two in a row. How types are written is still open.

**Weighed.**
- Go's `MixedCaps`. Its capitals carried whether a name is public, which D12 moved to a word, so they'd have no job
  left.

**Why this won.** `_` separates words without relying on case, Wax reads the same, and Tankun's sketch already writes
`name` and `hp` so.

**Tankun's words.** On the convention, asked "Go with `max_hp` for names?", the owner chose: "Y"

## D14. Types are capitalised, built-ins included, so a capital always means a type

2026-11-30.

**Chosen.** Every type's name starts with a capital, as in Wax (Wax D24): `Enemy`, `Text`, `Int`, and the built-ins
too, in place of Go's `int` and `string` and D8's `text`. A capital always means a type, and a value can be named
after its type:

```
record Enemy
    name Text
    hp Int
end

enemy := Enemy{...}
```

A type of more than one word is written as capitalised words run together, as `HitPoints`, with no `_`, as Wax's are.
How a list, an array and a map are written, as Go's `[]Int` or another form, is still open.

**Weighed.**
- Lowercase types, as in Tankun's sketch and Go's built-ins. A value couldn't be named after its type: `enemy` the
  type and `enemy` the value would be one spelling.

**Why this won.** D12 freed capitals from meaning "public", so they can mean "type" everywhere, and the most common
name a value has, its type's, stays free.

**Tankun's words.** "Isn't it `[]Int`? And not `List[Int]`?", then, asked "So, types capitalised, `Enemy`, `Text`,
`Int`, so that a value can share its type's name, like `enemy` and `Enemy`.", the owner chose: "Y"

## D15. The type rule: a type written right after something is that thing's type

2026-11-30.

**Chosen.** Wherever Just writes a type, it comes right after what it's the type of, and what that is comes from where
it stands, as Go's declarations are written, a name and then its type. This is the rule; each form that uses it, as
how procedures, lists and maps are written, is decided on its own and follows it.

**Weighed.**
- Go's prefix forms, as `[]int` and `map[string]int`, where the type is written after the brackets that hold it.

**Why this won.** One rule says where a type goes everywhere, so a form never needs its own order to be learned.

**Tankun's words.** "Now, here's the thing. How the fuck does Go even come up with generic order? `map[string]int`,
`[]int`, `[3]int`", "Ah, if those aren't generics, I think Go is having a double meaning? Since `[]` means generic?",
"Wait, so what does `[]` mean in Just?", "Okay, wait. Let's do it like this, first let's do a type rule. Any type
after something means that thing uses that type, ctx-dependant (let's be honest, Go uses a lot of context too)?",
"No, we aren't deciding that yet. What we are deciding is the type rule", then, asked "Log that?", the owner chose:
"Y"

## D16. Just has no labels: everything is read by position and where it stands

2026-11-30.

**Chosen.** Just has no labels anywhere, as Go has none: calls pass their arguments by position, as `move(goblin,
3)`, and what a value is comes from where it stands. Lists are written as in Tankun's sketch:

```
xs [] int = [1, 2, 3]
ys [4] int = [1, 2, 3, 4]
first := xs[0]
part := xs.piece(1, 3)
```

- **`[] T` is a list of `T`, and `[n] T` an array of `n`,** with the space after the brackets; `[1, 2, 3]` is a
  list's contents; and `xs[0]` reaches into one, with no space. `[]` always concerns lists, and where it stands says
  which job, following D15.
- **An item is `xs[0]`,** counting from 0, replacing D9's `xs[offset: 0]`.
- **A piece is `xs.piece(1, 3)`,** with the end left out, exactly Go's `xs[1:3]`, replacing D9's
  `xs.piece(from: 1, before: 3)`.
- **D9's label rule goes.**

Whether a type's name is capitalised (D14) is being looked at again; the examples follow Tankun's sketch.

**Weighed.**
- D9's labels, wherever a number's meaning depends on the reader's habits. A reader from Lua or Wax can read `xs[0]`
  or `piece(1, 3)` the wrong way without them.

**Why this won.** There's nothing to learn and nothing to puzzle over, and a Go programmer reads every line as Go.

**Tankun's words.** A screenshot of the design session's question on lists, saying there has to be a more efficient
way, then "I don't think we need `Text`, yk? Capital types", "No, like `text`", "`name text` instead of `name Text`", "Fuck that
first. Let me go into list shit. 
`[] int` means a list of int
`xs [] int = [1, 2, 3]`
`xs [4] int = [1, 2, 3, 4]`
`xs[0]`
Now, here's the thing, that's consistent (we), but ctx-dependant.", then, asked "Go with no labels, with `xs[0]` and
`xs.piece(1, 3)` leaving the end out?", the owner chose: "Y. Now, here's the thing, if we attach `[]` to list, we
can't bullshit around it with generics. So... `<>`? We'll be requring correct fmt either way"

(Changed by D18: a name is made as `first _ = xs[0]`, not with `:=`.)

## D17. Generics are written with `<>`, and Just requires its spacing

2026-11-30.

**Chosen.** A generic's types go in `<>`, as `proc first<T>(xs [] T) T` and `Box<int>`, leaving `[]` to lists alone
(D16). Just requires its formatting, as Wax does (Wax D63): one space around operators, so `w < x` is a comparison and
`w<x, y>(z)`, with no spaces, is a generic. What exactly the required formatting is, is still open.

**Weighed.**
- `[]`, as Go writes generics. `[]` would mean a list and a generic's types both.
- `<>` without required spacing. `a, b = w < x, y > (z)` could be two comparisons or a generic call, which is why Go
  chose `[]`.

**Why this won.** `[]` keeps one meaning, `<>` is what most programmers know from Rust, Java, C#, TypeScript and Wax,
and required spacing removes the reason Go gave against it.

**Tankun's words.** On generics, asked "Go with `<>` for generics, with required spacing telling it apart from `<` and `>`?", the
owner chose: "Y. Btw, Just infer is probably gonna be `x _ = 10`"

## D18. `x _ = 10` makes a name; `_` means only "the one assumed"; `unused` throws a value away

2026-11-30.

**Chosen.**
- **A name is made with its type after it, or `_` for the type assumed from the value** (D15), as Wax's D209 has it,
  replacing Go's `:=`. Plain `x = …` only changes a name:

```
x _ = 10          // makes x, type assumed: int
y int = 10        // makes y, type written
xs [] _ = [1, 2]  // part of the type assumed
x = 11            // changes x
```

- **`_` means only "the one assumed from where it stands",** as in Wax (Wax D179). Go's `_` as a name that throws a
  value away goes.
- **`unused` marks a value thrown away on purpose,** as in Wax (Wax D3): `unused saved _ = save()`.

How loops are written, and so how one leaves out what it doesn't need, is still open.

**Weighed.**
- Go's `:=`. Making a name would look different with and without a type.
- Keeping Go's throw-away `_` beside the assumed one, told apart by position. `_` would then be two ideas, where in
  Wax it's one.

**Why this won.** Making a name always looks the same, and `_` keeps the one meaning Wax gave it.

**Tankun's words.** "Y. Btw, Just infer is probably gonna be `x _ = 10`" (quoted in D17), "Theirs don't have a name
first, right?", "Woah, if we keep Go's, our `_` wouldn't be consistent. It means just like Wax", "Tbh, we don't know
our loops yet", then, asked "Just these three, with loops decided later:", the owner chose: "Y"

## D19. Facts, as Wax has them: `xs.len` is a list's length

2026-11-30.

**Chosen.** Just takes Wax's facts (Unio D79, Wax D28): something a value already knows about itself, read without
running anything, written after a `.` with no `()`. So after a `.` there are three kinds of thing:
- **a field,** stored in the value: `goblin.hp`;
- **a fact,** known about the value and read-only: `xs.len`;
- **a method,** which does something, with `()`: `goblin.hit(5)` (D10).

A length is the fact `.len`, replacing Go's built-in `len(xs)`, and text names its unit on it, changing D8:

```
count _ = xs.len
chars _ = name.len.egc
size _ = name.len.bytes
```

**Weighed.**
- Go's `len(xs)`, a built-in function. It reads right to left, and D8's `len.egc(name)` with it.
- `xs.len()`, a method, keeping Just to fields and methods. A length isn't work a list does, and the `()` would say
  it is.

**Why this won.** It reads left to right, a length looks like what it is, something known rather than done, and Just
reads as Wax does.

**Tankun's words.** "Let me see lists in Just", "xs.len?", "Is `len` a method?", then, asked "Go with `xs.len` as a
fact?", the owner chose: "ctx dependant pro max, yes"

## Open

- **Loops** (D18).
- **The required formatting itself** (D17).
- **The word for public** (D12).
- **How a map is written** (D16 settles lists and arrays).
- **Whether types are capitalised** (D14, being looked at again).
- **The package manager's name,** which is the command people type (D11).

- **Where `share` or `copy` must be written.** The design session's recommendation: for the values Go would share
  (slices, maps, and anything holding them), a plain `b = a` is refused, so one of the two must be written. Go's
  built-in `copy(dst, src)` would go.
- **Which door `unsafe` goes behind** (D4).
- **The manifest,** which replaces `package` and `import` (Tankun's sketch).
- **The rest of Go's type names:** the design session's suggestions were `codepoint` for `rune`, `list[int]`,
  `array[int, 4]`, `dict[text, int]` and `channel[int]`, `uintptr` and most pointers behind `unsafe`'s door, `complex`
  in the library, and `error` and `any` gone.
- **How a text is reached by position and walked through** (D8).
- **The rest of the sketch:** `record … end`, fields as `name text`, `proc.main()`, and blocks closing with `end`.
