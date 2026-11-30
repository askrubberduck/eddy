# eddy

**State for TypeScript, cut into domains that never import each other.**

Explain your state to a rubber duck and you hear it: this part is a search, that part is a history,
and the history only cares when a search comes back. eddy lets you write that sentence down.

```sh
npm install @askrubberduck/eddy
```

- **Domains, not one big store.** Each domain lists the neighbours it hears. It never imports them.
- **Async is an action.** `called`, `done` and `failed` are stages you declare on the command.
- **The newest call wins.** `latest: true`, and a stale answer never lands.
- **Derived values live in state.** Read a view like a field.
- **One action, one transaction.** Every domain that listens changes together, or none does.
- **As many scopes as you need.** A preview, a test, a server request: each gets its own state.
- **Zero dependencies.** React hooks ship in the box, and Preact uses them through `preact/compat`.

## First, declare a domain

```ts
import { cmd, defineDomain } from '@askrubberduck/eddy'
import type { Cmd, DomainType } from '@askrubberduck/eddy'
import { fetchWords } from './api' // (text, signal) => Promise<string[]>; 'duc' answers slower

type SearchState = { results: string[]; pending: boolean }

declare module '@askrubberduck/eddy' {
  interface Domains {
    search: DomainType<SearchState, { run: Cmd<string, string[]> }>
  }
}

export const search = defineDomain('search', [], {
  state: { results: [], pending: false },
  actions: {
    run: cmd((text, ctx) => fetchWords(text, ctx.signal), {
      latest: true,
      called: { pending: true },
      done: (_state, action) => ({ results: action.result, pending: false }),
      failed: { pending: false },
    }),
  },
})
```

The `declare module` block registers the domain once. From then on every address, like
`'search.run'`, and its input are type-checked.

## Then create a scope

```ts
import { createScope } from '@askrubberduck/eddy'

export const scope = createScope({ domains: [search] })

await scope.emit('search.run', 'duck')
scope.read('search').results // ['duck', 'duckling']
```

## Then bind your components

No provider needed. A component re-renders only when the domain it read changes.

```tsx
import { CommandAborted } from '@askrubberduck/eddy'
import { createScopeHooks } from '@askrubberduck/eddy/react'

const { useDomain, useEmit } = createScopeHooks(scope)

// typing supersedes calls; that rejection is expected, anything else is not
const report = (error: unknown) => {
  if (!(error instanceof CommandAborted)) console.error(error)
}

function Search() {
  const { results, pending } = useDomain('search')
  const emit = useEmit()

  return (
    <>
      <input onChange={event => emit('search.run', event.target.value).catch(report)} />
      <p>{pending ? 'Searching…' : results.join(', ')}</p>
    </>
  )
}
```

## The newest call wins

You type `duc`, then `duck`. `duc` is slower and answers last. Without `latest: true`, it overwrites
the results for `duck`. With it, the older call's signal aborts, its promise rejects with
`CommandAborted`, and its answer never reaches state.

```ts
const stale = scope.emit('search.run', 'duc')
await scope.emit('search.run', 'duck')
await stale.catch(error => error.name) // 'CommandAborted'
```

Want the opposite, one request shared by every caller? `join: true`.

## Listen to a domain without importing it

```ts
import { reduce, view } from '@askrubberduck/eddy'

declare module '@askrubberduck/eddy' {
  interface Domains {
    // state, actions, views, neighbours
    history: DomainType<{ queries: string[] }, {}, { recent: string[] }, 'search'>
  }
}

export const history = defineDomain('history', ['search'], {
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
```

`history` names the address `'search.run.done'`, and the type checker holds it to its neighbour
list. Add it to the scope with `createScope({ domains: [search, history] })`, and the search result
and the history entry commit in one transaction. `recent` is a view: read it
as `scope.read('history').recent`, and it recomputes only when `queries` changes.

## A second copy costs one line

```ts
const preview = createScope({ domains: [search, history] })
const restored = createScope({ domains: [search, history], preloadedState: scope.getWrittenState() })
```

Scopes share nothing. `getWrittenState()` gives plain data to save; `preloadedState` takes it back.

## Test without sleeping

```ts
import { createTestScope, settled } from '@askrubberduck/eddy/testing'

const test = createTestScope({ domains: [search] })
void test.emit('search.run', 'duck')
await settled(test)
test.actionTypes() // ['search.run', 'search.run.done']
```

## Why eddy over Redux Toolkit?

- No `requestId` guards or abort wrappers. `latest: true` lives on the command.
- No slice imports another. A domain names the address it hears.
- No selectors to call. A view is a field of state, memoised on its input.
- No middleware to watch actions. `scope.on('*', listener)`.
- The cost: a `declare module` registry. Redux Toolkit infers its types without one.

<details>
<summary>The same search and history in Redux Toolkit</summary>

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

It prints `AbortError [ 'duck', 'duckling' ] [ 'duck' ]`. Remove the check under 1 and `pending`
drops to `false` while the newer call runs. Remove the `abort()` under 2 and the stale `duc` answer
lands last.

</details>

## Why eddy over Zustand?

- Async state is declared once per command, not written by hand in every `set` call.
- Slices hear each other by address. They do not call each other's setters.
- Derived values are views in state. Zustand has none built in; you derive in selectors.

## Who it is not for

- One component and two setters. `useState` already holds that.
- An app that wants plugins or middleware. Nothing plugs into eddy.
- State with a `Map`, a `Set`, a class or a function. State here is plain data.
- A build that needs an ES module artifact. The package is CommonJS.

Node 20+. TypeScript 5.4+. React 18 or 19, only for `/react`. Until `1.0.0`, a minor release may
break the API; `CHANGELOG.md` says what changed.

## Read on

The [wiki](https://github.com/askrubberduck/eddy/wiki) is the specification, one contract per page:
[Domains](https://github.com/askrubberduck/eddy/wiki/Domains) ·
[Actions](https://github.com/askrubberduck/eddy/wiki/Actions) ·
[Views](https://github.com/askrubberduck/eddy/wiki/Views) ·
[State](https://github.com/askrubberduck/eddy/wiki/State) ·
[Reactions](https://github.com/askrubberduck/eddy/wiki/Reactions) ·
[Scopes](https://github.com/askrubberduck/eddy/wiki/Scopes) ·
[Instances](https://github.com/askrubberduck/eddy/wiki/Instances) ·
[React](https://github.com/askrubberduck/eddy/wiki/React) ·
[Signals](https://github.com/askrubberduck/eddy/wiki/Signals) ·
[Testing](https://github.com/askrubberduck/eddy/wiki/Testing) ·
[Diagnostics](https://github.com/askrubberduck/eddy/wiki/Diagnostics) ·
[Design](https://github.com/askrubberduck/eddy/wiki/Design)

## Ask the duck

- Which of your slices change because something happened somewhere else? How does each find out?
- When a call is replaced by a newer one, what stops the old answer from landing?
- Is there a value three components derive three ways?
- What would a second copy of your state, a preview beside the real thing, cost you today?

## Agent instructions

The package ships agent instructions in `skills/eddy/`. Point to them from `AGENTS.md`:

```md
## @askrubberduck/eddy

Before you write a domain, a scope, a React binding or a test, locate the installed
`@askrubberduck/eddy` package. Read `skills/eddy/SKILL.md` in it, then the `reference/` file it
routes you to.
```

The entry says _locate_ and names no path: pnpm and hoisted workspaces put the package elsewhere.

## Working on it

```sh
npm ci
npm test                    # type-checks the suite, then runs it
npm run check:examples      # the shop compiles
npm run check:example-runs  # the shop runs
npm run check:wiki-anchors  # every `file.ts#symbol` the wiki names exists
npm run check:format
```

Behaviour and its wiki page change in the same commit. A change lands on `main` as one squashed pull
request.

MIT. The duck doesn't judge, doesn't repeat, listens, and helps you think until the answer is yours.
