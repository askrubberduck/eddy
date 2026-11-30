# eddy

**A state manager for TypeScript. From [askrubberduck](https://github.com/askrubberduck).**

- **Domains that never import each other.** One domain reacts to another by naming its address, a
  string the type checker holds to a declared list.
- **Async calls that cancel themselves.** Mark a command `latest` and a newer call aborts the older
  one's signal; the stale answer never lands.
- **Derived values that live in state.** A view is read like a field and recomputes only when its
  input moves.

No runtime dependencies. React hooks are an optional import.

Explain your state to a rubber duck and somewhere in the middle of the sentence you hear it: this
part is a search, that part is a history, and the history only cares when a search comes back. eddy
lets you write the sentence down.

## How it fits together

```text
  component · test · socket
            │
            │  scope.emit('search.run', { text })
            ▼
  ┌─────────────────────────── scope ───────────────────────────┐
  │                                                             │
  │   search ─────── 'search.run.done' ───────▶ history         │
  │   state + views                             state + views   │
  │                                                             │
  │   every domain that answers folds in one transaction        │
  └─────────────────────────────────────────────────────────────┘
            │
            │  after commit
            ▼
  subscribe · watch · effects · scope.on · useDomain
```

Six words carry the model:

- **domain**: a named slice of state with its actions, views and declared neighbours.
- **action**: something that happens. A `reduce` folds at once; a `cmd` folds, runs a handler, then
  folds its outcome.
- **address**: where an action lands, `domain.action`, plus `.done` and `.failed` for a command.
- **fold**: one action applied to every domain that answers it, all or nothing.
- **view**: a derived value declared on a domain and read beside its fields.
- **scope**: the object that holds the state. Two scopes share nothing.

## Sixty seconds

A typeahead and a history of what was searched: two domains, one command, one wire between them.
Save it as `demo.mts`, run `npx tsx demo.mts`, and it prints what follows.

```ts
import { cmd, createScope, defineDomain, reduce, view } from '@askrubberduck/eddy'
import type { Cmd, DomainType } from '@askrubberduck/eddy'

type SearchState = { query: string; results: string[]; pending: boolean }
type SearchActions = { run: Cmd<{ text: string }, string[]> }

type HistoryState = { queries: string[] }
type HistoryViews = { recent: string[] }

declare module '@askrubberduck/eddy' {
  interface Domains {
    search: DomainType<SearchState, SearchActions>
    history: DomainType<HistoryState, {}, HistoryViews, 'search'>
  }
}

const api = {
  async search(text: string, signal: AbortSignal): Promise<string[]> {
    await new Promise(resolve => setTimeout(resolve, 10))
    return signal.aborted ? [] : ['duck', 'duckling', 'ducat'].filter(word => word.startsWith(text))
  },
}

const search = defineDomain('search', [], {
  state: { query: '', results: [], pending: false },
  actions: {
    run: cmd(async (input, ctx) => api.search(input.text, ctx.signal), {
      latest: true,
      called: (_state, action) => ({ query: action.input.text, pending: true }),
      done: (_state, action) => ({ results: action.result, pending: false }),
      failed: { pending: false },
    }),
  },
})

const history = defineDomain('history', ['search'], {
  state: { queries: [] },
  actions: {},
  views: {
    recent: view(
      state => state.queries,
      queries => queries.slice(-5).reverse(),
    ),
  },
  on: {
    'search.run.done': reduce((state, action) => ({ queries: [...state.queries, action.input.text] })),
  },
})

const scope = createScope({ domains: [search, history] })
scope.on('*', action => console.log(action.type))

const slow = scope.emit('search.run', { text: 'duc' })
const fast = scope.emit('search.run', { text: 'duck' })

await fast
console.log(scope.read('search').results, scope.read('history').recent)
await slow.catch((error: Error) => console.log(error.message))
```

It prints:

```
search.run
search.run
search.run.done
[ 'duck', 'duckling' ] [ 'duck' ]
Command 'search.run' was superseded by a newer call
```

Line by line:

- Two `search.run` lines: two calls went out. Each folded `query` and `pending` into state.
- One `search.run.done`: `latest` aborted the first call. Its answer never reached state.
- `[ 'duck', 'duckling' ] [ 'duck' ]`: the result landed in `search` and `history` in one
  transaction. `history` names `search` as a neighbour and listens on `search.run.done`. `recent` is
  a view, read like a field.
- The last line: the first call's promise rejected with `CommandAborted`.

## The same program in Redux Toolkit

The same typeahead and history, the same final state, with Redux Toolkit 2 and `createAsyncThunk`. The
two numbered comments mark what you write by hand to make the newest call win.

<details>
<summary>Show the Redux Toolkit program (about 70 lines)</summary>

```ts
import { configureStore, createAsyncThunk, createSelector, createSlice } from '@reduxjs/toolkit'
import type { Middleware } from '@reduxjs/toolkit'

const api = {
  async search(text: string, signal: AbortSignal): Promise<string[]> {
    await new Promise(resolve => setTimeout(resolve, 10))
    return signal.aborted ? [] : ['duck', 'duckling', 'ducat'].filter(word => word.startsWith(text))
  },
}

const run = createAsyncThunk('search/run', (text: string, { signal }) => api.search(text, signal))

const search = createSlice({
  name: 'search',
  initialState: { query: '', results: [] as string[], pending: false },
  reducers: {},
  extraReducers: builder =>
    builder
      .addCase(run.pending, (state, action) => {
        state.query = action.meta.arg
        state.pending = true
      })
      .addCase(run.fulfilled, (state, action) => {
        state.results = action.payload
        state.pending = false
      })
      .addCase(run.rejected, (state, action) => {
        // 1. the aborted call rejects after the newer one started: leave `pending` alone
        if (!action.meta.aborted) state.pending = false
      }),
})

const history = createSlice({
  name: 'history',
  initialState: { queries: [] as string[] },
  reducers: {},
  extraReducers: builder =>
    builder.addCase(run.fulfilled, (state, action) => {
      state.queries.push(action.meta.arg)
    }),
})

const log: Middleware = () => next => action => {
  const result = next(action)
  console.log((action as { type: string }).type)
  return result
}

const store = configureStore({
  reducer: { search: search.reducer, history: history.reducer },
  middleware: getDefault => getDefault().concat(log),
})

type RootState = ReturnType<typeof store.getState>
const selectRecent = createSelector(
  (state: RootState) => state.history.queries,
  queries => queries.slice(-5).reverse(),
)

// 2. hold the previous call somewhere, and abort it before the next one
let inFlight: ReturnType<ReturnType<typeof run>> | undefined
function runLatest(text: string) {
  inFlight?.abort()
  inFlight = store.dispatch(run(text))
  return inFlight.unwrap()
}

const slow = runLatest('duc').catch((error: { message: string }) => error.message)
const fast = runLatest('duck')

await fast
console.log(store.getState().search.results, selectRecent(store.getState()))
console.log(await slow)
```

It prints the same state:

```
search/run/pending
search/run/pending
search/run/rejected
search/run/fulfilled
[ 'duck', 'duckling' ] [ 'duck' ]
Aborted
```

</details>

Both marked pieces earn their place. Drop the check under 1 and `pending` reads `false` while the
newest call is still running. Drop the `abort()` under 2 and `history` records the stale `duc` as
well.

The listener middleware (`cancelActiveListeners`) or RTK Query can hold "newest wins" in one place
too. Either is a second mechanism beside the thunk; in eddy it is an option on the command.

### What changes

|                           | Redux Toolkit with `createAsyncThunk`               | eddy                                     |
| ------------------------- | --------------------------------------------------- | ---------------------------------------- |
| newest call wins          | an `aborted` check and a `runLatest` wrapper        | `latest: true`                           |
| where "newest wins" lives | in the wrapper, which every caller must use         | on the command, for every caller         |
| another slice reacts      | it imports the thunk from the search slice's module | it names `'search.run.done'`, no import  |
| a derived value           | a selector, on the slice or beside it, given state  | a view on the domain, read as a field    |
| a spy on every action     | a middleware                                        | `scope.on('*', ...)`                     |
| how many stores           | one per app, by convention                          | as many scopes as you need, sharing none |

What eddy asks in return: a type registry. Each domain is declared once in a
`declare module '@askrubberduck/eddy'` block, so every address string is checked. Redux Toolkit
infers its types from the code and needs no such block. The registry is also where `history` still
depends on `search`: it lists `search` as a neighbour, and the input type comes from `search`'s
actions. eddy removes the import, not the dependency.

### Where the rest of Redux Toolkit went

| Redux Toolkit                       | eddy                                                                             |
| ----------------------------------- | -------------------------------------------------------------------------------- |
| a slice                             | a domain                                                                         |
| `createAsyncThunk`                  | a `cmd`, with `called`, `done`, `failed`, `finally`                              |
| `extraReducers`                     | `on`, keyed by address                                                           |
| listener middleware                 | `effects` keyed by address, and `watch` on a value                               |
| `condition` (skip a duplicate call) | `join` on a command: the second call gets the first call's result                |
| `cancelActiveListeners`             | `latest` on a command                                                            |
| `createEntityAdapter`               | an `instanced` domain: a whole copy of the domain per id, not a normalised table |
| the store                           | a scope                                                                          |

From Zustand: a scope stands where the store did.

## In React

The hooks come from the scope. A component re-renders only when the domain it read moves.

```tsx
import { CommandAborted } from '@askrubberduck/eddy'
import { createScopeHooks } from '@askrubberduck/eddy/react'

// `scope` is the one from the sixty-second program above
const { useDomain, useEmit } = createScopeHooks(scope)

function Search() {
  const { query, results, pending } = useDomain('search')
  const emit = useEmit()

  const search = (text: string) => {
    emit('search.run', { text }).catch(error => {
      if (!(error instanceof CommandAborted)) console.error(error)
    })
  }

  return (
    <>
      <input value={query} onChange={event => search(event.target.value)} />
      <p>{pending ? 'Searching…' : results.join(', ')}</p>
    </>
  )
}
```

A superseded call rejects with `CommandAborted`; that is the expected outcome while typing, so the
component ignores it and reports anything else.

## Who it is not for

- One component and two setters. `useState` already holds that.
- An application that wants to plug things into its state manager. Nothing plugs into eddy;
  [Design](https://github.com/askrubberduck/eddy/wiki/Design) says why.
- State that holds a `Map`, a `Set`, a class instance or a function. State here is plain data, so
  it can be compared, frozen in development and persisted.
- A build that needs an ECMAScript module artifact. The package is CommonJS.

## Install

```sh
npm install @askrubberduck/eddy
```

Node 20 or later. TypeScript 5.4 or later for the declarations. React 18 or 19, only if you import
`@askrubberduck/eddy/react`. `/react` and `/testing` have fallbacks for resolvers that predate
`exports`, so a React Native application on an older Metro bundles them too.

Upgrading from 0.4.1 or earlier? Remove any `.npmrc` line that routes `@askrubberduck` to GitHub
Packages.

Until `1.0.0`, a minor release may break a public API. `CHANGELOG.md` ships in the package and says
what changed.

## Read on

The [wiki](https://github.com/askrubberduck/eddy/wiki) is the specification. Each question below is one page.

- How do I declare a domain and say what it may reach? [Domains](https://github.com/askrubberduck/eddy/wiki/Domains)
- What does `emit` promise, and when is a command cancelled or shared? [Actions](https://github.com/askrubberduck/eddy/wiki/Actions)
- When does a derived value recompute? [Views](https://github.com/askrubberduck/eddy/wiki/Views)
- What may state hold, and how do I save and restore it? [State](https://github.com/askrubberduck/eddy/wiki/State)
- Who hears an action, and in what order? [Reactions](https://github.com/askrubberduck/eddy/wiki/Reactions)
- How do I create, inspect and dispose a scope? [Scopes](https://github.com/askrubberduck/eddy/wiki/Scopes)
- How does one domain hold a row per id? [Instances](https://github.com/askrubberduck/eddy/wiki/Instances)
- How does a component read and emit? [React](https://github.com/askrubberduck/eddy/wiki/React)
- How do I hold a domain in a signal? [Signals](https://github.com/askrubberduck/eddy/wiki/Signals)
- How do I test a domain without sleeping? [Testing](https://github.com/askrubberduck/eddy/wiki/Testing)
- Where do errors go, and what never leaves the process? [Diagnostics](https://github.com/askrubberduck/eddy/wiki/Diagnostics)
- Why is it built this way, and what does it decline to build? [Design](https://github.com/askrubberduck/eddy/wiki/Design)

The repository holds a small shop that asserts twelve wiki contracts by running them, and
`npm run check:example-runs` runs it against the source.

## Ask the duck

- Which of your slices change because something happened somewhere else, and how does each one find
  out today?
- When an asynchronous call is replaced by a newer one, what stops the old answer from landing?
- Is there a value three components derive three ways?
- Have you ever needed a second copy of the same state, a preview beside the real thing, and what
  did it cost?

## Agent instructions

The package ships agent instructions in `skills/eddy/`. `SKILL.md` gives the model and the rules.
It routes to one file per topic in `reference/`, so an agent reads only the file its task needs.
Point to them from `AGENTS.md`:

```md
## @askrubberduck/eddy

Before you write a domain, a scope, a React binding or a test, locate the installed
`@askrubberduck/eddy` package. Read `skills/eddy/SKILL.md` in it, then the `reference/` file it
routes you to.
```

Nothing is copied, so nothing goes stale on upgrade. The entry says _locate_ and names no path,
because pnpm and hoisted workspaces do not put the package in `node_modules/@askrubberduck/eddy/`.

## Working on it

```sh
npm ci
npm test                    # type-checks the suite, then runs it
npm run check:examples      # the shop compiles
npm run check:example-runs  # the shop runs
npm run check:wiki-anchors  # every `file.ts#symbol` the wiki names exists
npm run check:format
```

The wiki lives in `wiki/` and is published from there; behaviour and its page change in the same
commit. A change lands on `main` through a pull request, squash-merged, with its argument in the
description.

MIT. askrubberduck builds tools in the voice of the duck you explain your problem to: it doesn't
judge, doesn't repeat, listens, and helps you think until the answer is yours.
