> [!WARNING]
> **Deprecated.** The signals moved into [`@monstermann/stdlib`](https://github.com/MichaelOstermann/stdlib) (`Signal`, `Memo`, `Effect`), the React integration into `@monstermann/stdlib-react`, the transform into `@monstermann/stdlib-transform`, and the modals into `Dialogs` and `Modals` of `@monstermann/stdlib-react`. This repository is archived.

<div align="center">

<h1>signals</h1>

**A signals library.**

</div>

| Package                                                          | Description                                                 |
| ---------------------------------------------------------------- | ----------------------------------------------------------- |
| [`@monstermann/signals`](./packages/signals)                     | The library.                                                |
| [`@monstermann/signals-transform`](./packages/signals-transform) | Disposes effects during HMR and writes useSignal for React. |
| [`@monstermann/signals-react`](./packages/signals-react)         | React integration for @monstermann/signals.                 |
| [`@monstermann/signals-modal`](./packages/signals-modal)         | Composable modal management.                                |

## Development

```sh
bun install
bun run bundles
bun run checks
```

The packages use each other through their builds, so `bundles` comes first.
