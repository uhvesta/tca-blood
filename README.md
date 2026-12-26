# tca-blood

[The Composable Architecture](https://github.com/pointfreeco/swift-composable-architecture) for
[Blood](https://github.com/anomalyco/blood), and a sibling of
[tca-rs](https://github.com/uhvesta/tca-rs). A feature is its state, the actions that change it, and
a reducer. For each action the reducer changes the state and says what work follows.

```bash
blood pkg add github:uhvesta/tca-blood@v0.1.0
```

The package is called `tca`. It needs Blood 0.0.23 and depends on nothing but `std`.

```blood
@derive(Eq, Show) enum Action { Load, Loaded(str), Typed(str) }
@derive(Eq, Show) enum Request { Fetch, Search(str) }
@derive(Eq, Show) struct Page { text: str = "", loading: bool = false }

priv fn reduce(mut s: Page, move a: Action, mut fx: tca.Effect<Action, Request>) {
    match move a {
        .Load => { s.loading = true; fx.run(.Fetch) }
        .Loaded(text) => { s.text = move text; s.loading = false }
        // A later one with the same name takes its place.
        .Typed(text) => fx.debounce("search", 300_000_000, .Search(move text))
    }
}
```

## Effects are data

An effect doesn't do anything itself. It carries a `Request`, an enum of yours, and only the loop that
owns the store performs it. A reducer needs no service, so the compiler refuses one that reads a file
or starts a process, and a test compares effects with `==`.

```blood
while store.next_request(now) is .Some(r) {
    match r {
        .Fetch => store.send(.Loaded(fetch()))
        .Search(text) => ..
    }
}
```

`Store` lives on the thread that made it. `send` reduces an action, and every action it sends back,
before it returns. `store.next_deadline()` says when to come back for delayed work, and `store.rev`
goes up with each `send`, for views that cache.

| On an `Effect` | |
|---|---|
| `send(action)` | gives the reducer another action |
| `run(request)`, `run_as(id, request)` | asks for work; with an id it can be cancelled |
| `debounce(id, ns, request)` | asks once things have been quiet for `ns` nanoseconds |
| `cancel(id)` | drops work that hasn't started |
| `lift(child) { move a => .. }` | adds a child reducer's effect to its parent's |

`Store.park()` gives a store without its reducer, which is only data, so a library can hold it between
calls from C. `Parked.wake(reduce)` brings it back.

## Tests

`TestStore` is exhaustive: a step has to change the state exactly as the test says, and nothing an
effect asked for may be left over.

```blood
test "loading a page" {
    let t = tca.TestStore.new<Page, Action, Request>(Page {}, reduce)
    t.send(.Load) { mut s => s.loading = true }?
    t.requested(.Fetch)?
    t.send(.Loaded("hello")) { mut s => { s.text = "hello"; s.loading = false } }?
    t.finish()?
}
```

It has no navigation, `IdentifiedVec`, shared state or bindings, which `tca-rs` does have.
[ycode](https://github.com/uhvesta/ycode) is a whole editor built on it.
