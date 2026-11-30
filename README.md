# eddy

**State for TypeScript apps: the newest async call wins, slices never import each other, derived
values read like fields. From [askrubberduck](https://github.com/askrubberduck).**

```sh
npm install @askrubberduck/eddy
```

## What it takes off your hands

| You have this problem                                    | In eddy                                                 |
| -------------------------------------------------------- | ------------------------------------------------------- |
| A slow answer lands last and overwrites a newer one      | `latest: true` on the command                           |
| Every async action hand-writes `pending` and `error`     | `called`, `done`, `failed` stages on the command        |
| One slice reacts to another, so it imports it            | `on: { 'search.run.done': ... }`, by address, no import |
| A value is derived in three places, three ways           | a view: declared once, read like a field                |
| Two slices update and a render sees only one of them     | one action updates every domain in one transaction      |
| A preview, a test or a server request needs its own copy | `createScope` again; scopes share nothing               |
| Three components fire the same request at once           | `join: true`: one request, one shared result            |
| Each row of a list needs its own local state             | an `instanced` domain, one copy per id                  |
| Tests sleep until async work is done                     | `await settled(scope)` from `/testing`                  |
| State must be saved and restored                         | `getState()` out, `preloadedState` back in              |

The two steps below show the first six. The [wiki](https://github.com/askrubberduck/eddy/wiki)
covers the rest.

## Step 1: one domain, one async command

You type `duc`, then `duck`. Two requests go out. `duc` is slower, answers last, and overwrites the
results for `duck`. Save this as `demo.mts` and run `npx tsx demo.mts`.

```ts
import { cmd, createScope, defineDomain } from '@askrubberduck/eddy'
import type { Cmd, DomainType } from '@askrubberduck/eddy'

// A fake API: 'duc' answers in 50 ms, 'duck' in 10 ms.
async function fetchWords(text: string): Promise<string[]> {
  await new Promise(resolve => setTimeout(resolve, text === 'duc' ? 50 : 10))
  return ['duck', 'duckling', 'ducat'].filter(word => word.startsWith(text))
}

type SearchState = { results: string[]; pending: boolean }

declare module '@askrubberduck/eddy' {
  interface Domains {
    search: DomainType<SearchState, { run: Cmd<string, string[]> }>
  }
}

const search = defineDomain('search', [], {
  state: { results: [], pending: false },
  actions: {
    run: cmd(text => fetchWords(text), {
      latest: true,
      called: { pending: true },
      done: (_state, action) => ({ results: action.result, pending: false }),
      failed: { pending: false },
    }),
  },
})

const scope = createScope({ domains: [search] })

const slow = scope.emit('search.run', 'duc').catch((error: Error) => error.name)
await scope.emit('search.run', 'duck')
await new Promise(resolve => setTimeout(resolve, 100)) // give 'duc' time to answer

console.log(await slow, scope.read('search').results)
```

It prints:

```
CommandAborted [ 'duck', 'duckling' ]
```

Delete `latest: true` and it prints `[ 'duck', 'duckling', 'ducat' ]` twice: the stale `duc`
answer landed last and won.

What you just used:

- **`defineDomain`** declares a slice of state: its fields and its actions.
- **`cmd`** is an async action. `called`, `done` and `failed` say how state changes at each stage.
  The fetch function never touches `pending`; the stages do.
- **`latest: true`** lets only the newest call land. The older call's promise rejects with
  `CommandAborted`, and its answer never reaches state. A real handler takes `(text, ctx)` and
  passes `ctx.signal` to `fetch`, so the old request is cancelled too.
- **`declare module`** registers the domain's types once. After that `'search.run'` and its input
  are type-checked everywhere.
- **`createScope`** holds the state. `emit` sends an action; `read` returns the state.

## Step 2: a second domain, no import

Add a history of searches that succeeded. It lives in its own domain and never imports `search`.
Append this to `demo.mts`:

```ts
import { reduce, view } from '@askrubberduck/eddy'

declare module '@askrubberduck/eddy' {
  interface Domains {
    // state, actions, views, neighbours
    history: DomainType<{ queries: string[] }, {}, { recent: string[] }, 'search'>
  }
}

const history = defineDomain('history', ['search'], {
  state: { queries: [] },
  actions: {},
  views: {
    recent: view(
      state => state.queries,
      queries => queries.slice(-3).reverse(),
    ),
  },
  on: {
    'search.run.done': reduce((state, action) => ({ queries: [...state.queries, action.input] })),
  },
})

const app = createScope({ domains: [search, history] })
await app.emit('search.run', 'du')
await app.emit('search.run', 'duck')

console.log(app.read('history').recent)
```

It prints `[ 'duck', 'du' ]`.

- `history` reacts to `'search.run.done'`, a string address. It lists `search` as a neighbour, and
  the type checker holds it to that list.
- `search` and `history` change in one transaction. A subscriber sees both changes or neither.
- `recent` is a **view**: a derived value, memoised on `queries`, read like a field.
- `app` is a second scope over the same domains. It starts from the seed state and shares
  nothing with `scope`.

## In React

```tsx
import { CommandAborted } from '@askrubberduck/eddy'
import { createScopeHooks } from '@askrubberduck/eddy/react'

const { useDomain, useEmit } = createScopeHooks(scope)

function Search() {
  const { results, pending } = useDomain('search')
  const emit = useEmit()

  const search = (text: string) => {
    emit('search.run', text).catch(error => {
      if (!(error instanceof CommandAborted)) console.error(error)
    })
  }

  return (
    <>
      <input onChange={event => search(event.target.value)} />
      <p>{pending ? 'Searching…' : results.join(', ')}</p>
    </>
  )
}
```

The component re-renders only when `search` changes. A call superseded while typing rejects with
`CommandAborted`, so the component ignores that error and reports any other.

## The whole model

```text
  component · test · socket
            │
            │  emit('search.run', 'duck')
            ▼
  ┌─────────────────────────── scope ───────────────────────────┐
  │                                                             │
  │   search ─────── 'search.run.done' ───────▶ history         │
  │   state + views                             state + views   │
  │                                                             │
  │   one action, every domain that listens, one transaction    │
  └─────────────────────────────────────────────────────────────┘
            │
            │  after commit
            ▼
  subscribe · watch · effects · scope.on · useDomain
```

| Word        | Means                                                                   |
| ----------- | ----------------------------------------------------------------------- |
| **domain**  | A slice of state with its actions, views and declared neighbours.       |
| **action**  | Something that happens. `reduce` is synchronous; `cmd` is async.        |
| **address** | Where an action lands: `search.run`, plus `search.run.done`, `.failed`. |
| **view**    | A derived value, read like a field.                                     |
| **scope**   | The object that holds the state. Two scopes share nothing.              |

## Compared with Redux Toolkit

The same search and history in Redux Toolkit 2, with `createAsyncThunk`, need two extra pieces to
let the newest call win:

1. A check in `rejected`. Without it, the aborted call sets `pending` to `false` while the newer one
   is still running.
2. A `runLatest` wrapper that aborts the previous call. Without it, the race comes back: the `duc`
   answer lands last, and history records `duc`.

<details>
<summary>Show the Redux Toolkit program</summary>

```ts
import { configureStore, createAsyncThunk, createSelector, createSlice } from '@reduxjs/toolkit'

async function fetchWords(text: string): Promise<string[]> {
  await new Promise(resolve => setTimeout(resolve, text === 'duc' ? 50 : 10))
  return ['duck', 'duckling', 'ducat'].filter(word => word.startsWith(text))
}

const run = createAsyncThunk('search/run', (text: string) => fetchWords(text))

const search = createSlice({
  name: 'search',
  initialState: { results: [] as string[], pending: false },
  reducers: {},
  extraReducers: builder =>
    builder
      .addCase(run.pending, state => {
        state.pending = true
      })
      .addCase(run.fulfilled, (state, action) => {
        state.results = action.payload
        state.pending = false
      })
      .addCase(run.rejected, (state, action) => {
        // 1. the aborted call rejects while the newer one runs: leave `pending` alone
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

const store = configureStore({ reducer: { search: search.reducer, history: history.reducer } })

type RootState = ReturnType<typeof store.getState>
const selectRecent = createSelector(
  (state: RootState) => state.history.queries,
  queries => queries.slice(-3).reverse(),
)

// 2. keep the previous call, and abort it before every new one
let inFlight: ReturnType<ReturnType<typeof run>> | undefined
function runLatest(text: string) {
  inFlight?.abort()
  inFlight = store.dispatch(run(text))
  return inFlight.unwrap()
}

const slow = runLatest('duc').catch((error: { name: string }) => error.name)
await runLatest('duck')
await new Promise(resolve => setTimeout(resolve, 100))

console.log(await slow, store.getState().search.results, selectRecent(store.getState()))
```

It prints `AbortError [ 'duck', 'duckling' ] [ 'duck' ]`.

</details>

|                      | Redux Toolkit                                             | eddy                                        |
| -------------------- | --------------------------------------------------------- | ------------------------------------------- |
| newest call wins     | a guard in `rejected` and a wrapper every caller must use | `latest: true` on the command               |
| another slice reacts | `extraReducers`, importing the thunk                      | `on: { 'search.run.done': ... }`, no import |
| derived value        | `createSelector`, called with the state                   | a view, read as a field                     |
| typing               | inferred from the code                                    | a `declare module` registry                 |

The registry is eddy's cost. It is also where `history` still depends on `search`: eddy removes the
import, not the dependency. RTK's listener middleware or RTK Query can also make the newest call
win; both are a mechanism beside the thunk, where eddy has an option on the command.

<details>
<summary>Where the rest of Redux Toolkit went</summary>

| Redux Toolkit                       | eddy                                                          |
| ----------------------------------- | ------------------------------------------------------------- |
| a slice                             | a domain                                                      |
| `createAsyncThunk`                  | a `cmd`, with `called`, `done`, `failed`, `finally`           |
| `extraReducers`                     | `on`, keyed by address                                        |
| listener middleware                 | `effects` keyed by address, and `watch` on a value            |
| `condition` (skip a duplicate call) | `join`, which shares the first call's result instead          |
| `cancelActiveListeners`             | `latest`                                                      |
| `createEntityAdapter`               | closest: an `instanced` domain, one copy of the domain per id |
| the store                           | a scope                                                       |

</details>

## Who it is not for

- One component and two setters. `useState` already holds that.
- An application that wants to plug things into its state manager. Nothing plugs into eddy;
  [Design](https://github.com/askrubberduck/eddy/wiki/Design) says why.
- State that holds a `Map`, a `Set`, a class instance or a function. State here is plain data, so
  it can be compared, frozen in development and persisted.
- A build that needs an ECMAScript module artifact. The package is CommonJS.

## Requirements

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
