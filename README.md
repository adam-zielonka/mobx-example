# MobX example

This is the finished counters app from [MobX in React](https://adam-zielonka.github.io/frontend-tutorial/ch-04-00-mobx-and-react), chapter 4 of my [Frontend tutorial](https://adam-zielonka.github.io/frontend-tutorial/). The chapter builds it step by step. The project exists to show my friends that using MobX is easy.

- [Demo](https://adam-zielonka.github.io/mobx-example/)
- [Open in StackBlitz](https://stackblitz.com/github/adam-zielonka/mobx-example) to edit it in your browser
- [Store.test.ts](https://github.com/adam-zielonka/mobx-example/blob/main/src/Store.test.ts): the store tests that lesson 6.3, [More testing](https://adam-zielonka.github.io/frontend-tutorial/06-tests/03-more-testing), points to

The code is a little older than the lessons (here `deleteCounter` and `addOne`, in the lessons `removeCounter` and `add`), so use it as a reference, not as a starting point. StackBlitz installs the dependencies with npm, so their versions can differ slightly from the pnpm lockfile.

## Edit it locally

You need Git, Node.js 24–26 and pnpm 12. No Node 24 yet? Install pnpm with the standalone script from [its installation page](https://pnpm.io/installation) and let it bring Node: `pnpm runtime set node 24 -g` (as in [lesson 2.1](https://adam-zielonka.github.io/frontend-tutorial/02-development-tools/01-run-it-locally)).

```sh
git clone https://github.com/adam-zielonka/mobx-example.git
cd mobx-example
pnpm install --frozen-lockfile
pnpm dev
```

Open the address Vite prints. Change `src/Store.ts` or `src/App.tsx`, and the page updates when you save.

```sh
pnpm test   # run the store tests once
pnpm lint   # check the code with ESLint
pnpm build  # type-check and build into dist/
```

See [DEVELOPMENT.md](DEVELOPMENT.md) for the current runtime, builds and checks.

## How to use MobX

You can find more in the documentation: [mobx.js.org/react-integration.html](https://mobx.js.org/react-integration.html)

## How I use MobX

### Installation

First I add mobx and mobx-react-lite to my project:

```bash
pnpm add mobx mobx-react-lite
```

### Create main store

Next I create a store that will contain all the other stores. If I have a lot of store classes, I create the main store in `./src/store/Store.ts`. If not, I just create a file in the src folder: `./src/Store.ts`:

```ts
import { makeAutoObservable } from 'mobx'

export class Store {
  constructor() {
    makeAutoObservable(this)
  }
}

export const store = new Store()
```

I also make this store visible in the browser by adding these two lines to the end of the main store file:

```ts
declare global { interface Window { store: Store; }}
window.store = store
```

### Add some fields, actions and computed values

An empty store is useless, so I fill it with a few things:

```ts
import { makeAutoObservable } from 'mobx'

export class Store {
  counter = 0 // I am a field

  constructor() {
    makeAutoObservable(this)
  }

  // I am a computed value
  get doubleCounter(): number {
    return this.counter * 2
  }

  // I am an action
  counterUp = (): void => {
    this.counter += 1
  }
}

export const store = new Store()
```

### Use store in React

```tsx
import { observer } from 'mobx-react-lite'
import { store } from './Store'

const App = () => {
  const { counter, doubleCounter, counterUp } = store

  return <div className='app'>
    <p>Counter: {counter}</p>
    <p>Double counter: {doubleCounter}</p>
    <p><button onClick={() => counterUp()} >+1</button></p>
  </div>
}

// App will be re-rendered if counter or doubleCounter changes
export default observer(App)
```

### Enjoy a working application

The best part of creating a working application is that it makes me happy.
