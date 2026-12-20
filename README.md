# flow-mcp-runtime

Signed browser runtime packages for [`flow-mcp`](https://github.com/ByteLandTechnology/flow-mcp).

`flow-mcp` injects a browser runtime into the Google Flow page as `window.__flowMcp`. The runtime holds the names of each verified Flow front-end build. When Google ships a new build, a new runtime package from this repository can add support for it. `flow-mcp` downloads the package while it runs, so the users do not have to install a new `flow-mcp` release.

## How `flow-mcp` uses a package

1. `flow-mcp serve` reads the latest release of this repository 20 seconds after it starts, and then each 6 hours.
2. It accepts the package only when all of these conditions are true:
   - The Ed25519 signature in `manifest.json.sig` agrees with a public key in the `flow-mcp` binary.
   - The SHA-256 digest and the size of `runtime.js` agree with `manifest.json`.
   - The package name is `flow-mcp-runtime`, and the interface version agrees with the binary.
   - The package version is higher than the version of the active runtime.
3. It keeps the package in `<home>/compat/` and activates it when no tool call and no job uses the browser. Then it injects the new runtime into the open page.
4. If a check fails, `flow-mcp` continues with the runtime that it has.

To stop the updates, start `flow-mcp` with `--no-compat-update` or set `FLOW_MCP_NO_COMPAT_UPDATE=1`. Then `flow-mcp` uses only its built-in runtime.

## Release files

| File | Contents |
| :--- | :--- |
| `runtime.js` | The browser runtime bundle (`esbuild`, IIFE, ES2022). |
| `manifest.json` | Package name, version, interface version, SHA-256 digest and size of `runtime.js`, verified Flow builds, and the source commit. |
| `manifest.json.sig` | Base64 Ed25519 signature of the exact bytes of `manifest.json`. |

## Commands

| Command | Effect |
| :--- | :--- |
| `npm run typecheck` | Checks the TypeScript types. |
| `npm run build` | Writes `dist/runtime.js` and `dist/manifest.json`. |
| `npm run keygen -- [PATH]` | Makes a signing key (default `~/.flow-runtime/signing-key.pem`) and prints the public key. |
| `npm run sign -- --key PATH` | Signs `dist/manifest.json`. |
| `npm run verify -- --public-key BASE64 [DIR]` | Checks a signed package. |
| `npm run sign-release -- vX.Y.Z [--key PATH]` | Builds the tag, compares the build with the draft release, signs, and publishes the release. |
| `npm run release -- [--dry-run]` | Uploads the package files to the draft release of the current version, and signs and publishes it when `RUNTIME_SIGNING_KEY` is set. The CI workflow runs it after release-please makes the draft. |
| `npm run check-changes -- BASE HEAD` | Fails when a pull request changes `COMPAT_VERSION`, or changes the package with no commit type that makes a release. |
| `npm run sync-host -- PATH` | Copies `ts/` into a `flow-mcp` work tree and checks the interface version. |

## Automatic release

[release-please](https://github.com/googleapis/release-please) manages the versions.

1. Merge pull requests with Conventional Commits into `main`. `fix` increases the patch version, `feat` increases the minor version, and a breaking change (`!`) increases the major version.
2. release-please keeps a release pull request open. It changes `COMPAT_VERSION`, `package.json`, and `CHANGELOG.md`.
3. Merge the release pull request. release-please makes the tag `vX.Y.Z` and a draft release. The CI workflow uploads `runtime.js` and `manifest.json`, signs the manifest with the `RUNTIME_SIGNING_KEY` secret, checks the signature with `publicKeys` in `runtime.config.json`, and publishes the release as the latest release.

Refer to `AGENTS.md` for the release rules.

## License

MIT
