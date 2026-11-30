# Sol's decisions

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

## Open

- **Where `share` or `copy` must be written.** The design session's recommendation: for the values Go would share
  (slices, maps, and anything holding them), a plain `b = a` is refused, so one of the two must be written. Go's
  built-in `copy(dst, src)` would go.
- **Which door `unsafe` goes behind** (D4).
- **The manifest,** which replaces `package` and `import` (Tankun's sketch).
- **The rest of the sketch:** `record … end`, fields as `name text`, `proc.main()`, and blocks closing with `end`.
