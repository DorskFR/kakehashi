<img src="docs/assets/icon.svg" width="64" height="64" alt="">

# kakehashi

Mounts real compiled Svelte 5 components inside React.

```mermaid
flowchart LR
  S[Svelte component] -->|toReact| K[kakehashi] --> R[React tree]
```

Scoped CSS, effects and internal state behave as in a Svelte app. Props stay reactive: updates mutate the component's props instead of remounting it.

## Install

```sh
npm i -D @dorsk/kakehashi
```

Requires Svelte 5, React 18 or 19, and a bundler that compiles `.svelte` and `.svelte.js`.

## Usage

```jsx
import { toReact } from '@dorsk/kakehashi';
import ButtonSvelte from './Button.svelte';

const Button = toReact(ButtonSvelte, 'Button');

<Button variant="primary" onclick={save}>Save</Button>
```

React children are passed as the default snippet.

### Named snippets

A React element prop becomes a named snippet. A function prop is an event handler unless wrapped in `snippet()`; the Svelte side then calls `{@render name(...args)}` and the function receives those arguments.

```jsx
import { snippet, toReact } from '@dorsk/kakehashi';
import TabsSvelte from './Tabs.svelte';

const Tabs = toReact(TabsSvelte, 'Tabs');

<Tabs
  items={['One', 'Two']}
  item={snippet((label, i) => <span>{i + 1}. {label}</span>)}
  panel={<p>Panel content</p>}
/>
```

Snippet props are fixed at mount.

### Renamed props

React never forwards `key`. A Svelte prop with a reserved name is mapped from another React prop:

```tsx
const SortableList = toReact(SortableListSvelte, 'SortableList', { rename: { itemKey: 'key' } });

<SortableList items={items} itemKey={(item) => item.id} />
```

## Limitations

- `bind:` two-way props
- SSR

## Development

```sh
npm ci
npm test
```

## License

MIT, see [LICENSE](LICENSE).
