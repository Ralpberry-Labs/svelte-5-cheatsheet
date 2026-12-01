# Svelte 5 Cheat Sheet: Runes, Components, Events, Snippets and SvelteKit Basics

A compact, example-first **Svelte 5 cheat sheet** for developers learning runes (`$state`, `$derived`, `$effect`, `$props`), the new event syntax, snippets, attachments, shared state, transitions and the basics of **SvelteKit** routing, loading and form actions. Use it as a quick reference while coding, as a migration guide from Svelte 4, or as a study sheet for your first Svelte 5 project.

> Last reviewed: December 2026 (Svelte 5.59, SvelteKit 3.x). Features marked *since 5.x* need at least that version. Svelte moves quickly, so check the [official Svelte docs](https://svelte.dev/docs/svelte) for anything newer.

## Table of Contents

- [Quick start](#quick-start)
- [Component anatomy](#component-anatomy)
- [Runes at a glance](#runes-at-a-glance)
- [$state](#state)
- [$derived](#derived)
- [$effect](#effect)
- [$props and $bindable](#props-and-bindable)
- [$inspect, $host and $props.id](#inspect-host-and-propsid)
- [Template syntax](#template-syntax)
- [Events](#events)
- [Bindings](#bindings)
- [Classes and styles](#classes-and-styles)
- [Snippets and children](#snippets-and-children)
- [Attachments](#attachments)
- [Shared state in .svelte.js files](#shared-state-in-sveltejs-files)
- [Context](#context)
- [Reactive built-ins (svelte/reactivity)](#reactive-built-ins-sveltereactivity)
- [Lifecycle and utilities](#lifecycle-and-utilities)
- [Special elements](#special-elements)
- [Transitions, animations and motion](#transitions-animations-and-motion)
- [Async Svelte and boundaries](#async-svelte-and-boundaries)
- [TypeScript](#typescript)
- [Svelte 4 to Svelte 5 migration table](#svelte-4-to-svelte-5-migration-table)
- [SvelteKit basics](#sveltekit-basics)
- [Remote functions (experimental)](#remote-functions-experimental)
- [State management options compared](#state-management-options-compared)
- [Ecosystem picks](#ecosystem-picks)
- [FAQ](#faq)
- [Where to go next](#where-to-go-next)
- [Common gotchas](#common-gotchas)
- [Resources](#resources)
- [Contributing](#contributing)
- [More free resources](#more-free-resources)

---

## Quick start

```bash
# New SvelteKit app (the official CLI)
npx sv create my-app
cd my-app
npm install
npm run dev        # http://localhost:5173

# Add integrations later (Tailwind, ESLint, Vitest, Playwright, ...)
npx sv add
```

Try Svelte without installing anything in the [online playground](https://svelte.dev/playground).

---

## Component anatomy

```svelte
<!-- Counter.svelte -->
<script lang="ts">
  // Instance script: runs once per component instance
  let { start = 0, label = 'Count' } = $props();
  let count = $state(start);
  let doubled = $derived(count * 2);
</script>

<button onclick={() => count++}>
  {label}: {count} (doubled: {doubled})
</button>

<style>
  /* Scoped to this component by default */
  button { font: inherit; padding: 0.5rem 1rem; }
</style>
```

- One component per `.svelte` file. The file name is the component name (`Counter.svelte` -> `<Counter />`).
- `<script module>` runs once when the module first loads and can `export` values shared by all instances.
- Styles are scoped. Use `:global(selector)` to escape scoping for one selector.

---

## Runes at a glance

| Rune | What it does | Typical use |
| --- | --- | --- |
| `$state(v)` | Reactive, deeply proxied state | Counters, form values, lists |
| `$state.raw(v)` | Reactive but not deep; reassign to update | Large arrays/objects you replace wholesale |
| `$state.snapshot(v)` | Plain, non-proxied copy | Logging, `structuredClone`, sending to APIs |
| `$state.eager(v)` | Latest value even while the UI waits on async work | Active nav link while the next page loads (*since 5.41*) |
| `$derived(expr)` | Value computed from other state | Totals, filtered lists |
| `$derived.by(fn)` | Derived value from a function body | Multi-line computations |
| `$effect(fn)` | Side effect after DOM updates | Canvas drawing, subscriptions, logging |
| `$effect.pre(fn)` | Effect before DOM updates | Measuring scroll position before update |
| `$effect.tracking()` | `true` if inside a tracking context | Library code |
| `$effect.pending()` | Number of pending promises in the current boundary | Inline spinners |
| `$effect.root(fn)` | Effect scope you clean up manually | Effects outside components |
| `$props()` | Component inputs | Every component with props |
| `$props.id()` | Unique, hydration-safe ID per instance | `id`/`for`/`aria-*` attributes |
| `$bindable(fallback)` | Marks a prop as two-way bindable | Custom inputs |
| `$inspect(...values)` | Logs values when they change (dev only) | Debugging |
| `$inspect.trace()` | Logs which state caused an effect/derived to rerun | Debugging performance |
| `$host()` | The host element in a custom element | Dispatching DOM events from web components |

Runes are compiler keywords: no import needed, only valid in `.svelte`, `.svelte.js` and `.svelte.ts` files.

---

## $state

```svelte
<script>
  let count = $state(0);
  let user = $state({ name: 'Ada', tags: ['math'] });
  let todos = $state([{ text: 'Learn runes', done: false }]);

  function addTag() {
    user.tags.push('computing');   // deep: mutation is reactive
  }

  function add(text) {
    todos.push({ text, done: false });
  }
</script>

<p>{user.name} ({user.tags.join(', ')})</p>
<button onclick={addTag}>Add tag</button>
<button onclick={() => add('New todo')}>Add todo ({todos.length})</button>
```

### Raw state for big, replace-only data

```js
let rows = $state.raw([]);          // not proxied
rows = [...rows, newRow];           // reassign to trigger updates
// rows.push(newRow)                // would NOT update the UI
```

### State in classes

```js
// counter.svelte.js
export class Counter {
  count = $state(0);
  doubled = $derived(this.count * 2);

  increment = () => {               // arrow function keeps `this` when passed as a handler
    this.count++;
  };
}
```

### Snapshots

```js
console.log($state.snapshot(user));   // plain object, not a Proxy
await fetch('/api', { method: 'POST', body: JSON.stringify(user) }); // JSON.stringify works on proxies too
```

### Rules

- Destructuring breaks reactivity: `let { name } = user` copies the current value.
- Only `$state` declared with `let` (or class fields) is reactive. Plain `let x = 0` is not reactive in runes mode.
- Deep reactivity applies to plain objects and arrays. Class instances, `Map`, `Set` and `Date` are not proxied; use the reactive versions from `svelte/reactivity`.

---

## $derived

```svelte
<script>
  let items = $state([{ price: 3, qty: 2 }, { price: 10, qty: 1 }]);
  let filter = $state('');

  let total = $derived(items.reduce((sum, i) => sum + i.price * i.qty, 0));

  let visible = $derived.by(() => {
    const q = filter.trim().toLowerCase();
    return q ? items.filter((i) => String(i.price).includes(q)) : items;
  });
</script>

<input bind:value={filter} placeholder="Filter by price" />
<p>Total: {total}</p>
<p>Showing {visible.length} items</p>
```

- Derived values must be free of side effects. Do not change state inside `$derived`.
- Dependencies are tracked automatically: whatever state is read synchronously while computing.
- You can **temporarily override** a derived value by assigning to it (*since 5.25*), useful for optimistic UI; it recomputes when its dependencies change.
- Use `untrack(() => value)` from `svelte` to read state without depending on it.

---

## $effect

```svelte
<script>
  let size = $state(50);
  let color = $state('#ff3e00');
  let canvas;

  $effect(() => {
    const ctx = canvas.getContext('2d');
    ctx.clearRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = color;           // tracked
    ctx.fillRect(0, 0, size, size);  // tracked
  });

  $effect(() => {
    const id = setInterval(() => console.log('tick'), 1000);
    return () => clearInterval(id);  // teardown: before rerun and on destroy
  });
</script>

<canvas bind:this={canvas} width="200" height="200"></canvas>
<input type="range" bind:value={size} min="10" max="200" />
<input type="color" bind:value={color} />
```

Use effects as an escape hatch, not for syncing state:

```js
// Avoid: syncing state with an effect
let a = $state(1);
let b = $state(0);
$effect(() => { b = a * 2; });

// Prefer: derive it
let b2 = $derived(a * 2);
```

- Effects run only in the browser, after mount. They do not run during server-side rendering.
- Values read **after** an `await` or inside `setTimeout` are not tracked.
- `$effect.pre` runs before the DOM updates (for example, to check whether a chat log is scrolled to the bottom before new messages render).

---

## $props and $bindable

```svelte
<!-- Button.svelte -->
<script lang="ts">
  import type { Snippet } from 'svelte';
  import type { HTMLButtonAttributes } from 'svelte/elements';

  interface Props extends HTMLButtonAttributes {
    variant?: 'primary' | 'ghost';
    children: Snippet;
  }

  let { variant = 'primary', children, ...rest }: Props = $props();
</script>

<button class={['btn', variant]} {...rest}>
  {@render children()}
</button>
```

```svelte
<!-- usage -->
<Button variant="ghost" onclick={() => alert('hi')} disabled={false}>Click me</Button>
```

- Defaults use destructuring defaults: `let { size = 'md' } = $props()`.
- Rename reserved words: `let { class: klass } = $props()`.
- Rest props: `let { a, b, ...others } = $props()`.
- Props are read-only in spirit. Mutating an object prop you do not own triggers an `ownership_invalid_mutation` warning; pass a callback or use `$bindable`.

### Two-way binding with $bindable

```svelte
<!-- FancyInput.svelte -->
<script>
  let { value = $bindable(''), ...props } = $props();
</script>

<input bind:value {...props} />
```

```svelte
<!-- Parent.svelte -->
<script>
  import FancyInput from './FancyInput.svelte';
  let message = $state('hello');
</script>

<FancyInput bind:value={message} />
<p>{message}</p>
```

---

## $inspect, $host and $props.id

```svelte
<script>
  let count = $state(0);
  let user = $state({ name: 'Ada' });

  $inspect(count, user);                       // logs on change (dev builds only)
  $inspect(count).with((type, value) => {
    if (type === 'update') console.trace(value);
  });

  const uid = $props.id();                      // e.g. for label/input pairs
</script>

<label for="{uid}-name">Name</label>
<input id="{uid}-name" bind:value={user.name} />
```

```js
$effect(() => {
  $inspect.trace();          // first statement: logs why this effect reran
  doSomething(count);
});
```

`$host()` is only available in components compiled as custom elements (`<svelte:options customElement="my-el" />`) and returns the host element, for example to call `$host().dispatchEvent(new CustomEvent('change'))`.

---

## Template syntax

```svelte
<!-- Expressions -->
<p>{user.firstName} {user.lastName}</p>
<img src={avatarUrl} alt="Avatar of {user.firstName}" />
<input {disabled} />                <!-- shorthand for disabled={disabled} -->
<div {...attrs}></div>              <!-- spread -->

<!-- if / else if / else -->
{#if score > 90}
  <p>Excellent</p>
{:else if score > 50}
  <p>Passed</p>
{:else}
  <p>Try again</p>
{/if}

<!-- each with index and key -->
<ul>
  {#each todos as todo, i (todo.id)}
    <li>{i + 1}. {todo.text}</li>
  {:else}
    <li>Nothing to do</li>
  {/each}
</ul>

<!-- each with destructuring, or without an item (since 5.4) -->
{#each points as { x, y }}<span>{x},{y}</span>{/each}
{#each { length: 3 }, i}<span>Star {i}</span>{/each}

<!-- await -->
{#await fetchUser(id)}
  <p>Loading...</p>
{:then user}
  <p>{user.name}</p>
{:catch error}
  <p role="alert">{error.message}</p>
{/await}

<!-- key: recreate the block when the value changes (replays transitions) -->
{#key selectedId}
  <Profile id={selectedId} />
{/key}

<!-- raw HTML: never pass untrusted input -->
{@html trustedHtml}

<!-- local constants in markup (since 5.56, replaces {@const}) -->
{#each boxes as box}
  {const area = box.width * box.height}
  <p>{box.width} x {box.height} = {area}</p>
{/each}

<!-- debugger -->
{@debug user}
```

Before Svelte 5.56, use `{@const area = box.width * box.height}`; it still works but is considered legacy.

---

## Events

Svelte 5 uses plain attributes for DOM events, the same names as the DOM properties (`onclick`, `oninput`, `onkeydown`, ...).

```svelte
<script>
  let count = $state(0);
  function handleKey(event) {
    if (event.key === 'Enter') count++;
  }
  function onclick() {
    count = 0;
  }
</script>

<button onclick={() => count++}>Clicked {count}</button>
<input onkeydown={handleKey} />
<button {onclick}>Reset (shorthand for onclick={onclick})</button>
```

### No more modifiers

```svelte
<script>
  function once(fn) {
    return function (event) {
      if (fn) fn.call(this, event);
      fn = null;
    };
  }
</script>

<form onsubmit={(e) => { e.preventDefault(); save(); }}>...</form>
<button onclick={once(() => console.log('only once'))}>Once</button>
<div onscrollcapture={log}>...</div>   <!-- capture phase: add "capture" -->
```

For `passive` or `nonpassive` listeners, use `on(element, 'touchstart', handler, { passive: true })` from `svelte/events` inside an effect or attachment.

### Component events are callback props

```svelte
<!-- Stepper.svelte -->
<script>
  let { value = 0, onchange } = $props();
</script>

<button onclick={() => onchange?.(value - 1)}>-</button>
<span>{value}</span>
<button onclick={() => onchange?.(value + 1)}>+</button>
```

```svelte
<!-- Parent.svelte -->
<script>
  import Stepper from './Stepper.svelte';
  let n = $state(0);
</script>

<Stepper value={n} onchange={(v) => (n = v)} />
```

`createEventDispatcher` still exists for legacy components but callback props are the Svelte 5 way.

### Window and document events

```svelte
<svelte:window onkeydown={handleShortcut} />
<svelte:document onvisibilitychange={handleVisibility} />
```

---

## Bindings

```svelte
<script>
  let name = $state('');
  let agree = $state(false);
  let flavor = $state('vanilla');
  let toppings = $state([]);
  let amount = $state(1);
  let notes = $state('');
  let files = $state();
  let width = $state(0);
  let el;
</script>

<input bind:value={name} />
<input type="checkbox" bind:checked={agree} />
<input type="number" bind:value={amount} />       <!-- number, not string -->
<input type="range" bind:value={amount} min="0" max="10" />
<textarea bind:value={notes}></textarea>

<select bind:value={flavor}>
  <option value="vanilla">Vanilla</option>
  <option value="chocolate">Chocolate</option>
</select>

<input type="radio" bind:group={flavor} value="vanilla" /> Vanilla
<input type="checkbox" bind:group={toppings} value="nuts" /> Nuts

<input type="file" bind:files />
<div bind:clientWidth={width} bind:this={el}>Width: {width}px</div>
```

### Function bindings (*since 5.9*)

Validate or transform on the way in and out:

```svelte
<input
  bind:value={
    () => name,
    (v) => (name = v.trimStart().toLowerCase())
  }
/>
```

Other useful bindings: `bind:indeterminate`, `bind:open` on `<details>`, `bind:currentTime`/`bind:paused`/`bind:volume` on media, `bind:innerHTML`/`bind:textContent` on `contenteditable`, `bind:clientHeight`/`bind:offsetWidth`/`bind:contentRect` for size.

---

## Classes and styles

```svelte
<script>
  let active = $state(true);
  let size = $state('lg');
  let color = $state('tomato');
</script>

<!-- Objects and arrays (since 5.16, clsx-style) -->
<div class={{ card: true, active, 'card-lg': size === 'lg' }}>...</div>
<div class={['card', active && 'active', size]}>...</div>

<!-- Directive form still works -->
<div class="card" class:active>...</div>

<!-- Styles -->
<p style:color style:font-size="{size === 'lg' ? 20 : 14}px">Styled</p>
<p style:--brand={color}>Uses a CSS custom property</p>

<style>
  .card { border: 1px solid #ddd; }
  .active { border-color: var(--brand, rebeccapurple); }
  :global(body) { margin: 0; }
</style>
```

---

## Snippets and children

Snippets replace slots. They are reusable chunks of markup that you can pass around like values.

```svelte
<!-- Local snippet with parameters -->
{#snippet row(item)}
  <tr><td>{item.name}</td><td>{item.qty}</td></tr>
{/snippet}

<table>
  {#each items as item}
    {@render row(item)}
  {/each}
</table>
```

### Passing snippets to components

```svelte
<!-- Table.svelte -->
<script lang="ts" generics="T">
  import type { Snippet } from 'svelte';

  let { data, header, row, empty }: {
    data: T[];
    header: Snippet;
    row: Snippet<[T]>;
    empty?: Snippet;
  } = $props();
</script>

<table>
  <thead><tr>{@render header()}</tr></thead>
  <tbody>
    {#each data as item}
      <tr>{@render row(item)}</tr>
    {:else}
      {#if empty}<tr><td>{@render empty()}</td></tr>{/if}
    {/each}
  </tbody>
</table>
```

```svelte
<!-- usage: snippets declared inside the component tag become props -->
<Table data={fruits}>
  {#snippet header()}
    <th>Fruit</th><th>Qty</th>
  {/snippet}
  {#snippet row(fruit)}
    <td>{fruit.name}</td><td>{fruit.qty}</td>
  {/snippet}
</Table>
```

### children

Content placed directly inside a component tag becomes the `children` snippet:

```svelte
<!-- Card.svelte -->
<script>
  let { title, children } = $props();
</script>

<article>
  <h2>{title}</h2>
  {@render children?.()}
</article>
```

```svelte
<Card title="Hello">
  <p>This paragraph is the children snippet.</p>
</Card>
```

---

## Attachments

Attachments (*since 5.29*) are functions that run when an element mounts and rerun when their state dependencies change. They replace most uses of `use:` actions.

```svelte
<script>
  import { tick } from 'svelte';

  let content = $state('Hover me');

  function tooltip(text) {
    return (node) => {
      node.title = text;                    // rerenders when `text` changes
      return () => node.removeAttribute('title');
    };
  }

  function autofocus(node) {
    tick().then(() => node.focus());
  }
</script>

<button {@attach tooltip(content)}>{content}</button>
<input {@attach autofocus} />
```

- An attachment can return a cleanup function.
- Attachments can be passed through props (spread `{...rest}` onto an element) because `createAttachmentKey()` from `svelte/attachments` creates a prop key that behaves as an attachment.
- Convert an old action with `fromAction(action, () => params)` from `svelte/attachments`.

---

## Shared state in .svelte.js files

Runes work in `.svelte.js` / `.svelte.ts` modules, which is how you share state between components.

```js
// cart.svelte.js
export const cart = $state({ items: [] });

export function addToCart(item) {
  cart.items.push(item);
}

export function cartTotal() {
  return cart.items.reduce((sum, i) => sum + i.price, 0);
}
```

```svelte
<script>
  import { cart, addToCart, cartTotal } from './cart.svelte.js';
</script>

<button onclick={() => addToCart({ name: 'Mug', price: 12 })}>Add mug</button>
<p>{cart.items.length} items, total {cartTotal()}</p>
```

Rules:

- You **cannot export a `$state` variable that you reassign** (`export let count = $state(0); count = 5` breaks importers). Export an object and mutate its properties, export a class instance, or export getter functions.
- On the server (SvelteKit SSR), module-level state is **shared between all users and requests**. Keep per-user data in context, `load` data or the URL, not in module state.

---

## Context

```js
// theme-context.svelte.js (since 5.40: type-safe createContext)
import { createContext } from 'svelte';

export const [getTheme, setTheme] = createContext();
```

```svelte
<!-- App.svelte -->
<script>
  import { setTheme } from './theme-context.svelte.js';
  let theme = $state({ mode: 'dark' });
  setTheme(theme);                        // pass reactive state, not a primitive
</script>
```

```svelte
<!-- DeepChild.svelte -->
<script>
  import { getTheme } from './theme-context.svelte.js';
  const theme = getTheme();
</script>

<p>Mode: {theme.mode}</p>
```

The classic key-based API also works: `setContext('key', value)` / `getContext('key')` / `hasContext('key')`. Context must be set and read during component initialization (top level of `<script>`), not in event handlers.

---

## Reactive built-ins (svelte/reactivity)

```svelte
<script>
  import { SvelteMap, SvelteSet, SvelteDate, SvelteURL, MediaQuery } from 'svelte/reactivity';
  import { innerWidth, online } from 'svelte/reactivity/window';

  const scores = new SvelteMap();          // reactive Map
  const selected = new SvelteSet();        // reactive Set
  const now = new SvelteDate();            // reactive Date
  const url = new SvelteURL('https://example.com/?q=svelte');
  const large = new MediaQuery('min-width: 800px');

  $effect(() => {
    const id = setInterval(() => now.setTime(Date.now()), 1000);
    return () => clearInterval(id);
  });
</script>

<p>{now.toLocaleTimeString()}</p>
<p>Query: {url.searchParams.get('q')}</p>
<p>{large.current ? 'Wide layout' : 'Narrow layout'} at {innerWidth.current}px, {online.current ? 'online' : 'offline'}</p>
```

`createSubscriber` (also in `svelte/reactivity`) wraps any external event source (WebSocket, `matchMedia`, a store from another library) so it becomes reactive when read inside effects or the template.

---

## Lifecycle and utilities

| Function (import from `svelte`) | Purpose |
| --- | --- |
| `onMount(fn)` | Runs once after the component mounts; can return a cleanup. Not run on the server. |
| `onDestroy(fn)` | Runs before the component is destroyed (also on the server). |
| `tick()` | Promise that resolves after pending state changes are applied to the DOM. |
| `settled()` | Promise that resolves after state changes *and* the async work they caused (*since 5.36*). |
| `untrack(fn)` | Reads state inside `fn` without creating dependencies. |
| `flushSync(fn?)` | Applies pending updates synchronously. |
| `getAbortSignal()` | Signal that aborts when the current derived or effect reruns or is destroyed. |
| `mount(Component, { target, props })` | Mounts a component imperatively (client). |
| `hydrate(Component, { target, props })` | Hydrates server-rendered HTML. |
| `unmount(instance)` | Removes a mounted component. |
| `createRawSnippet(fn)` | Builds a snippet programmatically. |

`beforeUpdate`/`afterUpdate` are legacy; use `$effect.pre` and `$effect`.

```js
// main.js: client-only entry without SvelteKit
import { mount } from 'svelte';
import App from './App.svelte';

const app = mount(App, { target: document.getElementById('app') });
export default app;
```

---

## Special elements

| Element | Use |
| --- | --- |
| `<svelte:window>` | Listen to window events, bind `innerWidth`, `scrollY`, `online`... |
| `<svelte:document>` | Document events (`visibilitychange`, `selectionchange`) and attachments |
| `<svelte:body>` | Body events (`mouseenter`, `mouseleave`) |
| `<svelte:head>` | Insert `<title>`, `<meta>` into `document.head` |
| `<svelte:element this={tag}>` | Render a dynamic HTML tag |
| `<svelte:boundary>` | Error and async boundary |
| `<svelte:options>` | Compiler options per component (`customElement`, `namespace`, `css="injected"`) |

```svelte
<svelte:head>
  <title>{post.title} | My Blog</title>
  <meta name="description" content={post.excerpt} />
</svelte:head>

<svelte:element this={level === 1 ? 'h1' : 'h2'}>{text}</svelte:element>
```

Dynamic components do not need `<svelte:component>` in runes mode: `<Thing />` updates when the `Thing` variable changes, e.g. `const Thing = $derived(isAdmin ? AdminPanel : UserPanel);`.

---

## Transitions, animations and motion

```svelte
<script>
  import { fade, fly, slide, scale, blur, draw, crossfade } from 'svelte/transition';
  import { flip } from 'svelte/animate';
  import { quintOut } from 'svelte/easing';

  let visible = $state(true);
  let items = $state([1, 2, 3]);
</script>

<button onclick={() => (visible = !visible)}>Toggle</button>

{#if visible}
  <p transition:fade={{ duration: 200 }}>Fades in and out</p>
  <p in:fly={{ y: 20, easing: quintOut }} out:fade>Flies in, fades out</p>
{/if}

<ul>
  {#each items as item (item)}
    <li animate:flip={{ duration: 300 }} transition:slide>{item}</li>
  {/each}
</ul>
```

- Transitions are local by default: they only play when their own block is added or removed. Add `|global` to also play when a parent block changes.
- `animate:` only works on the direct child of a keyed `{#each}` block.

### Motion classes (*since 5.8*)

```svelte
<script>
  import { Tween, Spring } from 'svelte/motion';
  import { cubicOut } from 'svelte/easing';

  const progress = new Tween(0, { duration: 400, easing: cubicOut });
  const pos = new Spring({ x: 0, y: 0 }, { stiffness: 0.1, damping: 0.25 });
</script>

<progress value={progress.current}></progress>
<button onclick={() => (progress.target = Math.random())}>Random</button>

<svelte:window onmousemove={(e) => (pos.target = { x: e.clientX, y: e.clientY })} />
<div style:transform="translate({pos.current.x}px, {pos.current.y}px)">Follower</div>
```

`prefersReducedMotion` from `svelte/motion` is a `MediaQuery` you can check before animating.

---

## Async Svelte and boundaries

### Error boundaries

```svelte
<svelte:boundary onerror={(error, reset) => console.error(error)}>
  <FlakyWidget />

  {#snippet failed(error, reset)}
    <p role="alert">Widget crashed: {error.message}</p>
    <button onclick={reset}>Try again</button>
  {/snippet}
</svelte:boundary>
```

### `await` in components (experimental)

Since Svelte 5.36 you can use `await` directly in the `<script>`, in `$derived` and in markup, once you opt in. It is still **experimental** and the flag is expected to go away in Svelte 6.

```js
// SvelteKit 3: vite.config.js
import { sveltekit } from '@sveltejs/kit/vite';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [
    sveltekit({
      compilerOptions: { experimental: { async: true } }
    })
  ]
});
```

```svelte
<script>
  let id = $state(1);
  const user = $derived(await fetch(`/api/users/${id}`).then((r) => r.json()));
</script>

<svelte:boundary>
  <p>{user.name}</p>
  {#if $effect.pending()}<span>Updating...</span>{/if}

  {#snippet pending()}
    <p>Loading first time...</p>
  {/snippet}
</svelte:boundary>
```

The `pending` snippet shows only during the first load; later updates keep the old UI visible and you can use `$effect.pending()` for inline indicators.

---

## TypeScript

```svelte
<script lang="ts">
  import type { Snippet } from 'svelte';
  import type { HTMLAttributes } from 'svelte/elements';

  type Item = { id: number; label: string };

  interface Props extends HTMLAttributes<HTMLUListElement> {
    items: Item[];
    selected?: number;
    onselect?: (item: Item) => void;
    itemView?: Snippet<[Item]>;
  }

  let { items, selected = $bindable(), onselect, itemView, ...rest }: Props = $props();
</script>

<ul {...rest}>
  {#each items as item (item.id)}
    <li>
      <button aria-pressed={selected === item.id} onclick={() => { selected = item.id; onselect?.(item); }}>
        {#if itemView}{@render itemView(item)}{:else}{item.label}{/if}
      </button>
    </li>
  {/each}
</ul>
```

- `generics="T extends { id: string }"` on `<script lang="ts">` declares generic components.
- `Component<Props>` (from `svelte`) types a component value; `ComponentProps<typeof MyComp>` extracts its props.
- Run `npx sv check` (or `svelte-check`) in CI for type errors in `.svelte` files.

---

## Svelte 4 to Svelte 5 migration table

| Svelte 4 | Svelte 5 |
| --- | --- |
| `let count = 0` (reactive) | `let count = $state(0)` |
| `$: doubled = count * 2` | `let doubled = $derived(count * 2)` |
| `$: { console.log(count) }` | `$effect(() => { console.log(count) })` |
| `export let name` | `let { name } = $props()` |
| `export let value` + `bind:value` | `let { value = $bindable() } = $props()` |
| `$$props`, `$$restProps` | `let { a, ...rest } = $props()` |
| `on:click={fn}` | `onclick={fn}` |
| `on:click\|preventDefault` | call `event.preventDefault()` in the handler |
| `createEventDispatcher()` | callback props (`onchange`, `onsave`) |
| `<slot />` | `{@render children?.()}` |
| `<slot name="x" />` + `slot="x"` | `{#snippet x()}...{/snippet}` + `{@render x()}` |
| `let:item` slot props | snippet parameters `{#snippet row(item)}` |
| `use:action` | `{@attach fn}` (actions still work) |
| `<svelte:component this={C} />` | `<C />` |
| `beforeUpdate` / `afterUpdate` | `$effect.pre` / `$effect` |
| `new App({ target })` | `mount(App, { target })` |
| `$app/stores` `$page` (SvelteKit) | `page` from `$app/state` |
| `{@const x = ...}` | `{const x = ...}` (*since 5.56*) |
| writable stores for shared state | `$state` in `.svelte.js` modules (stores still work) |

Automated help: `npx sv migrate svelte-5` migrates most syntax. Components can be migrated one at a time; Svelte 5 runs legacy-syntax components side by side with runes components.

---

## SvelteKit basics

SvelteKit is the official application framework for Svelte: file-based routing, server-side rendering, data loading, form actions and adapters for deployment targets. The notes below follow **SvelteKit 3** (released October 2026). If you are still on SvelteKit 2, see the [SvelteKit 3 migration guide](https://svelte.dev/docs/kit/migrating-to-sveltekit-3) and run `npx sv migrate sveltekit-3`.

### Project layout

```text
my-app/
├── src/
│   ├── routes/
│   │   ├── +layout.svelte        # shared layout
│   │   ├── +page.svelte          # "/"
│   │   ├── about/+page.svelte    # "/about"
│   │   ├── blog/
│   │   │   ├── +page.server.ts   # load data on the server
│   │   │   ├── +page.svelte      # "/blog"
│   │   │   └── [slug]/
│   │   │       ├── +page.ts      # universal load (server + browser)
│   │   │       └── +page.svelte  # "/blog/:slug"
│   │   └── api/health/+server.ts # endpoint: GET /api/health
│   ├── lib/                      # import via #lib/... (SvelteKit 3)
│   ├── env.ts                    # environment variable definitions (SvelteKit 3)
│   ├── hooks.server.ts
│   └── app.html
├── static/                       # served as-is
├── package.json
└── vite.config.ts                # SvelteKit options live here in SvelteKit 3
```

### Route files

| File | Runs on | Purpose |
| --- | --- | --- |
| `+page.svelte` | Server (SSR) + browser | The page component |
| `+page.ts` | Server + browser | Universal `load` (fetch public APIs, return non-serializable values) |
| `+page.server.ts` | Server only | Server `load` (DB, secrets) and form `actions` |
| `+layout.svelte` | Server + browser | Wraps child routes; render `{@render children()}` |
| `+layout.ts` / `+layout.server.ts` | as above | Layout data shared by children |
| `+server.ts` | Server only | HTTP endpoints (`GET`, `POST`, ...) |
| `+error.svelte` | Server + browser | Error page for this segment |

Route naming: `[slug]` (param), `[[lang]]` (optional), `[...rest]` (catch-all), `(group)` (layout group, not in the URL), `[id=integer]` (param with a matcher).

### Loading data

```ts
// src/routes/blog/[slug]/+page.server.ts
import { error } from '@sveltejs/kit';
import type { PageServerLoad } from './$types';
import { getPost } from '#lib/server/posts.js';

export const load: PageServerLoad = async ({ params }) => {
  const post = await getPost(params.slug);
  if (!post) error(404, 'Post not found');
  return { post };
};
```

```svelte
<!-- src/routes/blog/[slug]/+page.svelte -->
<script lang="ts">
  import type { PageProps } from './$types';
  let { data }: PageProps = $props();
</script>

<svelte:head><title>{data.post.title}</title></svelte:head>
<h1>{data.post.title}</h1>
{@html data.post.html}
```

- `error()` and `redirect()` from `@sveltejs/kit` throw; you do not need `throw` in front of them.
- In SvelteKit 3, `error(status, message)` takes a string as the second argument; extra fields go in a third argument.
- Return promises un-awaited from a server `load` to stream them to the page and render them with `{#await}`.

### Layouts

```svelte
<!-- src/routes/+layout.svelte -->
<script lang="ts">
  import type { LayoutProps } from './$types';
  import { page } from '$app/state';

  let { children }: LayoutProps = $props();
</script>

<nav>
  <a href="/" aria-current={page.url.pathname === '/' ? 'page' : undefined}>Home</a>
  <a href="/blog" aria-current={page.url.pathname.startsWith('/blog') ? 'page' : undefined}>Blog</a>
</nav>

<main>{@render children()}</main>
```

`$app/stores` was removed in SvelteKit 3. Use `page`, `navigating` and `updated` from `$app/state`, read without a `$` prefix.

### Form actions

```ts
// src/routes/login/+page.server.ts
import { fail, redirect } from '@sveltejs/kit';
import type { Actions } from './$types';

export const actions = {
  default: async ({ request, cookies }) => {
    const data = await request.formData();
    const email = String(data.get('email') ?? '');
    const password = String(data.get('password') ?? '');

    if (!email) return fail(400, { email, missing: true });

    const session = await authenticate(email, password);
    if (!session) return fail(400, { email, incorrect: true });

    cookies.set('session', session.id, { path: '/', httpOnly: true, sameSite: 'lax', secure: true });
    redirect(303, '/dashboard');
  }
} satisfies Actions;
```

```svelte
<!-- src/routes/login/+page.svelte -->
<script lang="ts">
  import { enhance } from '$app/forms';
  import type { PageProps } from './$types';

  let { form }: PageProps = $props();
</script>

<form method="POST" use:enhance>
  <input name="email" type="email" value={form?.email ?? ''} required />
  <input name="password" type="password" required />
  {#if form?.missing}<p role="alert">Email is required</p>{/if}
  {#if form?.incorrect}<p role="alert">Wrong email or password</p>{/if}
  <button>Log in</button>
</form>
```

Forms work without JavaScript; `use:enhance` upgrades them to fetch-based submissions without a full reload. Named actions use `action="?/register"` and `export const actions = { register: async (...) => {...} }`.

### Endpoints (+server.ts)

```ts
// src/routes/api/health/+server.ts
import type { RequestHandler } from './$types';

export const GET: RequestHandler = async () => {
  return Response.json({ ok: true, time: Date.now() });
};
```

SvelteKit 3 deprecates the `json()` and `text()` helpers in favor of the standard `Response.json()` and `new Response(text)`.

### Environment variables (SvelteKit 3)

Variables are declared in `src/env.ts` and are private unless marked public:

```ts
// src/env.ts
import { defineEnvVars } from '@sveltejs/kit/env';

export const variables = defineEnvVars({
  DATABASE_URL: {},                              // private (default)
  PUBLIC_SITE_NAME: { public: true }             // can be used in the browser
});
```

```ts
// server code only
import { DATABASE_URL } from '$app/env/private';
```

The older `$env/static/private`, `$env/dynamic/public` and similar modules are deprecated but still documented for SvelteKit 2 projects.

### Page options

```ts
// +page.ts or +layout.ts
export const prerender = true;   // build to static HTML
export const ssr = true;         // server-render (default)
export const csr = true;         // hydrate in the browser (default)
export const trailingSlash = 'never';
```

### Hooks

```ts
// src/hooks.server.ts
import type { Handle } from '@sveltejs/kit/hooks';

export const handle: Handle = async ({ event, resolve }) => {
  event.locals.user = await getUserFromSession(event.cookies.get('session'));
  const response = await resolve(event);
  response.headers.set('x-frame-options', 'DENY');
  return response;
};
```

In SvelteKit 3, hook types such as `Handle` are imported from `@sveltejs/kit/hooks`.

### Navigation

```ts
import { goto, refreshAll } from '$app/navigation';
import { resolve } from '$app/paths';

await goto(resolve('/blog/[slug]', { slug: 'hello-world' }));
await refreshAll();            // rerun load functions (replaces invalidateAll in SvelteKit 3)
```

### Deploying

Pick an adapter and pass it to the `sveltekit()` plugin in `vite.config.ts`:

| Target | Adapter |
| --- | --- |
| Auto-detect common platforms | `@sveltejs/adapter-auto` |
| Node server | `@sveltejs/adapter-node` |
| Static site / SPA | `@sveltejs/adapter-static` |
| Vercel | `@sveltejs/adapter-vercel` |
| Netlify | `@sveltejs/adapter-netlify` |
| Cloudflare | `@sveltejs/adapter-cloudflare` |

```ts
// vite.config.ts (SvelteKit 3)
import adapter from '@sveltejs/adapter-node';
import { sveltekit } from '@sveltejs/kit/vite';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [sveltekit({ adapter: adapter() })]
});
```

In SvelteKit 2 the same options lived in `svelte.config.js` under `kit`.

---

## Remote functions (experimental)

SvelteKit's remote functions let components call type-safe server functions directly. They live in files with `.remote` in the name, and they are **experimental**: opt in with both flags in `vite.config.ts`.

```ts
// vite.config.ts
import adapter from '@sveltejs/adapter-auto';
import { sveltekit } from '@sveltejs/kit/vite';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [
    sveltekit({
      adapter: adapter(),
      compilerOptions: { experimental: { async: true } },
      experimental: { remoteFunctions: true }
    })
  ]
});
```

```ts
// src/routes/blog/posts.remote.ts
import { query, form } from '$app/server';
import * as v from 'valibot';
import { redirect } from '@sveltejs/kit';
import { db } from '#lib/server/db.js';

export const getPosts = query(async () => {
  return db.listPosts();                     // runs on the server only
});

export const createPost = form(
  v.object({ title: v.pipe(v.string(), v.nonEmpty()) }),
  async ({ title }) => {
    const slug = await db.createPost(title);
    redirect(303, `/blog/${slug}`);
  }
);
```

```svelte
<!-- src/routes/blog/+page.svelte -->
<script lang="ts">
  import { getPosts, createPost } from './posts.remote';
</script>

<svelte:boundary>
  <ul>
    {#each await getPosts() as post (post.slug)}
      <li><a href="/blog/{post.slug}">{post.title}</a></li>
    {/each}
  </ul>
  {#snippet pending()}<p>Loading posts...</p>{/snippet}
</svelte:boundary>

<form {...createPost}>
  <input {...createPost.fields.title.as('text')} />
  <button>Create</button>
</form>
```

In SvelteKit 3, remote form inputs must be spread from `field.as(...)`; adding your own `name` attribute is rejected. Other remote helpers include `command` (mutations called from code) and `prerender` (data computed at build time). Check the [remote functions docs](https://svelte.dev/docs/kit/remote-functions) before relying on them, since experimental APIs can change between minor versions.

---

## State management options compared

| Option | Scope | Survives navigation | SSR-safe per user | Use for |
| --- | --- | --- | --- | --- |
| `$state` in a component | One component instance | No | Yes | Local UI state (open/closed, input text) |
| Props + callbacks | Parent and child | No | Yes | Passing data down, events up |
| `$bindable` props | Parent and child | No | Yes | Custom inputs |
| Context (`createContext` / `setContext`) | A component subtree | While the subtree lives | Yes | Theme, current user, form state shared by nested components |
| `$state` in a `.svelte.js` module | The whole app (one instance per server process) | Yes | **No** on the server | Client-only singletons (toast queue, media player) |
| Stores (`svelte/store`) | Anything you import | Yes | **No** at module level | Existing code, interop with libraries that expect stores |
| SvelteKit `load` data | Route | Reloaded on navigation | Yes | Data from the server or APIs |
| URL (`page.url.searchParams`) | Shareable | Yes, and bookmarkable | Yes | Filters, tabs, pagination |
| Snapshots (`export const snapshot`) | Page | Restored on back/forward | Yes | Unsaved form input when navigating away |

**Best picks:** keep state as local as possible; use context for per-request shared state in SvelteKit; use module-level `$state` only for data that is genuinely global and never user-specific on the server; put anything a user might want to share or bookmark in the URL. The SvelteKit [state management guide](https://svelte.dev/docs/kit/state-management) explains the server pitfalls in detail.

---

## Ecosystem picks

| Need | Library | Why pick it |
| --- | --- | --- |
| Headless components | [Bits UI](https://bits-ui.com/) | Accessible primitives built for Svelte 5; the base of shadcn-svelte |
| Copy-paste styled components | [shadcn-svelte](https://www.shadcn-svelte.com/) | Own the code; Tailwind styling |
| Builders for custom components | [Melt UI](https://melt-ui.com/) | Low-level accessible builders when you want full control |
| Design system on Tailwind | [Skeleton](https://www.skeleton.dev/) | Themes plus components for Svelte and Tailwind |
| Forms and validation | [Superforms](https://superforms.rocks/) + [Formsnap](https://formsnap.dev/) | Server-validated forms with progressive enhancement |
| Internationalization | [Paraglide JS](https://inlang.com/m/gerre34r/library-inlang-paraglideJs) | Compiled, tree-shakable messages; available through `npx sv add` |
| 3D | [Threlte](https://threlte.xyz/) | Declarative three.js for Svelte |
| Charts | [Layer Cake](https://layercake.graphics/) | Composable chart framework for Svelte |
| Finding packages | [svelte.dev/packages](https://svelte.dev/packages) | Official package directory |

---

## FAQ

**Is Svelte 5 backwards compatible with Svelte 4 components?**
Yes, mostly. Svelte 5 compiles components that use the old syntax in legacy mode, so you can migrate file by file. A component cannot mix runes and legacy reactive syntax (`$:`, `export let`) in the same file.

**Do I still need stores?**
Rarely. Runes in `.svelte.js` modules and classes cover most shared state. Stores are still supported and useful for interop, and `$store` auto-subscription still works in components.

**Why does my `$effect` not run on the server?**
Effects only run in the browser. Use `load` functions (SvelteKit) or plain code in `<script>` for work that must happen during server rendering.

**`$derived` vs `$effect`: which should I use?**
If you are computing a value from other values, use `$derived`. Use `$effect` only to talk to the outside world (DOM APIs, timers, analytics, third-party libraries).

**How do I pass a component as a prop?**
Pass it like any value (`<List item={Row} />`) and render it from a capitalized variable (`let { item: Item } = $props()` then `<Item />`). To pass markup instead, use a snippet.

**How do I get the current URL or route params in SvelteKit?**
`import { page } from '$app/state'` and read `page.url`, `page.params` or `page.data`. In SvelteKit 3, `page.url` is read-only; copy it with `new URL(page.url.href)` before changing it.

**What replaced `$lib` in SvelteKit 3?**
`#lib`, declared in the `imports` field of `package.json`, with explicit file extensions: `import { db } from '#lib/server/db.js'`. The `sv migrate sveltekit-3` tool updates imports for you.

**Is `await` in components production-ready?**
It is still marked experimental (opt in with `compilerOptions.experimental.async`). Many apps use it, but pin your Svelte version and read release notes when upgrading.

**SvelteKit or plain Svelte with Vite?**
SvelteKit for anything with multiple pages, SEO or server code. Plain Svelte (`npm create vite@latest` with the Svelte template) for widgets embedded in other sites or small single-page tools.

**How do I test Svelte 5 components?**
Vitest with `@testing-library/svelte` for components, Playwright for pages. `npx sv add vitest` and `npx sv add playwright` set them up. See the [testing docs](https://svelte.dev/docs/svelte/testing).

---

## Where to go next

1. Finish the official [interactive tutorial](https://svelte.dev/tutorial); it covers Svelte and SvelteKit in the browser.
2. Read [`<svelte:boundary>`](https://svelte.dev/docs/svelte/svelte-boundary), [snippets](https://svelte.dev/docs/svelte/snippet) and [`{@attach}`](https://svelte.dev/docs/svelte/@attach) in full; they are the newest building blocks.
3. Learn SvelteKit [page options](https://svelte.dev/docs/kit/page-options), [hooks](https://svelte.dev/docs/kit/hooks) and [adapters](https://svelte.dev/docs/kit/adapters) before deploying.
4. If you use AI coding tools, the official [Svelte MCP server](https://svelte.dev/docs/mcp/overview) gives them current docs.
5. Ask questions in the community Discord linked from [svelte.dev/chat](https://svelte.dev/chat).

---

## Common gotchas

| Problem | Why | Fix |
| --- | --- | --- |
| UI does not update after `arr.push()` | Array declared with `$state.raw` or plain `let` | Use `$state([])`, or reassign raw state |
| Value stops updating after destructuring | `let { x } = obj` copies the value | Read `obj.x` where you need it, or use `$derived` |
| Effect runs in a loop | Effect writes state it also reads | Derive the value instead, or `untrack` the read |
| Effect not rerunning | State read after `await` or in a callback | Read it synchronously at the top of the effect |
| "Cannot export state that is reassigned" | Exporting a reassigned `$state` from a module | Export an object/class and mutate properties |
| User A sees user B's data (SSR) | Module-level state shared across requests | Use `load` data, context or cookies for per-user data |
| `on:click` warnings | Svelte 4 syntax in runes mode | `onclick={...}` |
| `<slot>` deprecation warning | Slots are legacy | Use `children` and snippets |
| Context is undefined | `getContext` called in an event handler | Call it at the top level of `<script>` |
| `$app/stores` import fails | Removed in SvelteKit 3 | `import { page } from '$app/state'` |
| `$lib` import fails after upgrading | SvelteKit 3 uses `#lib` with file extensions | `import x from '#lib/x.js'` and add `imports` to `package.json` |

---

## Resources

Official:

- [Svelte docs](https://svelte.dev/docs/svelte)
- [SvelteKit docs](https://svelte.dev/docs/kit)
- [Interactive tutorial](https://svelte.dev/tutorial)
- [Playground](https://svelte.dev/playground)
- [Svelte CLI (`sv`) docs](https://svelte.dev/docs/cli)
- [Svelte 5 migration guide](https://svelte.dev/docs/svelte/v5-migration-guide)
- [SvelteKit 3 migration guide](https://svelte.dev/docs/kit/migrating-to-sveltekit-3)
- [Svelte blog](https://svelte.dev/blog)

Ecosystem (well-known projects):

- [Svelte Society](https://sveltesociety.dev/) - community recipes and package list
- [Bits UI](https://bits-ui.com/) - headless components for Svelte
- [shadcn-svelte](https://www.shadcn-svelte.com/) - copy-paste components built on Bits UI
- [Skeleton](https://www.skeleton.dev/) - UI toolkit for Svelte and Tailwind
- [Superforms](https://superforms.rocks/) - form validation for SvelteKit
- [Svelte for VS Code](https://marketplace.visualstudio.com/items?itemName=svelte.svelte-vscode) - official editor extension

---

## Contributing

PRs are welcome. Keep entries accurate: test snippets in the [playground](https://svelte.dev/playground) or a fresh `sv create` project, note the minimum Svelte or SvelteKit version for new features, and link to the official docs for anything subtle.

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
