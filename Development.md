Start here if you want to change a command, refresh the Shortcut API client, or fix a guide. The [repository](https://github.com/MrFrydae/Shortcut-CLI/) contains the Rust project. The wiki has a separate Git history.

## Build and run

Use stable Rust, Cargo, Git, rustfmt, and Clippy. On Debian or Ubuntu, install `libssl-dev` and `pkg-config` if the build requires native OpenSSL headers. For a specific release, check out its tag before building.

```sh
git clone https://github.com/MrFrydae/Shortcut-CLI.git
cd Shortcut-CLI
cargo build --locked
./target/debug/shortcut --help
cargo run --locked -- story update --help
```

The binary in `target/debug` reflects the checkout. A bare `shortcut` in the same directory can still point at a Homebrew or Cargo installation. Use [the preview instructions](https://github.com/MrFrydae/Shortcut-CLI/wiki/Upgrading#try-the-preview-without-replacing-your-install) to test the revision with health support.

The build script configures Git to use the repository's [pre-commit hook](https://github.com/MrFrydae/Shortcut-CLI/blob/main/.githooks/pre-commit). It formats Rust files, re-stages previously staged Rust files, runs Clippy, and checks for secrets when Gitleaks is available. Review partial-file staging before you commit.

## Find the relevant code

| Change | Start here |
| --- | --- |
| Global options or dispatch | [CLI definitions](https://github.com/MrFrydae/Shortcut-CLI/blob/main/src/cli.rs) and [main](https://github.com/MrFrydae/Shortcut-CLI/blob/main/src/main.rs) |
| A particular command | [Command modules](https://github.com/MrFrydae/Shortcut-CLI/tree/main/src/commands) |
| Project selection and tokens | [Project discovery](https://github.com/MrFrydae/Shortcut-CLI/blob/main/src/project.rs) and [authentication](https://github.com/MrFrydae/Shortcut-CLI/blob/main/src/auth.rs) |
| API calls and multipart uploads | [API wrapper](https://github.com/MrFrydae/Shortcut-CLI/blob/main/src/api.rs) and [build script](https://github.com/MrFrydae/Shortcut-CLI/blob/main/build.rs) |
| Output modes and request previews | [Output module](https://github.com/MrFrydae/Shortcut-CLI/blob/main/src/output.rs) |
| Template parsing, variables, validation, execution, and sync | [STL modules](https://github.com/MrFrydae/Shortcut-CLI/tree/main/src/stl) and [editor schema](https://github.com/MrFrydae/Shortcut-CLI/blob/main/stl-schema.json) |
| Mock responses and integration tests | [Tests](https://github.com/MrFrydae/Shortcut-CLI/tree/main/tests) and [shared helpers](https://github.com/MrFrydae/Shortcut-CLI/tree/main/tests/support) |

## Test a change

Use a focused test target while developing, for example `cargo test --locked --test template`. The suite uses local mock servers and temporary directories. It can run without a live Shortcut workspace token.

```sh
cargo fmt --all --check
cargo clippy --all-targets --all-features --locked -- -D warnings
cargo test --all-targets --all-features --locked
RUSTDOCFLAGS="-D warnings" cargo doc --all-features --no-deps --locked
```

For a new write command, assert the method, route, and serialized body with the mock server. Compare the preview to the actual request. Test missing optional fields, invalid combinations, and user-facing errors. For commands with multiple output modes, assert the shape scripts will consume.

## Refresh the API snapshot

The build generates the client with [Progenitor](https://github.com/oxidecomputer/progenitor) from a [checked-in OpenAPI snapshot](https://github.com/MrFrydae/Shortcut-CLI/blob/main/spec/shortcut.openapi.json). Normal builds read the local copy. To refresh it in a clean checkout with `curl` and `jq` installed, run the following from the repository root.

```sh
./gen-api.sh
git diff --stat -- spec/shortcut.openapi.json
git diff -- spec/shortcut.openapi.json
```

Check that the download is complete. Compare new required fields, nullable values, enum changes, and response shapes with the [Shortcut REST reference](https://developer.shortcut.com/api/rest/v3). Keep generator compatibility adjustments in `build.rs` so refreshing the snapshot is reproducible. Rerun the tests before committing.

## Understand release publication

[CI](https://github.com/MrFrydae/Shortcut-CLI/blob/main/.github/workflows/ci.yml) checks formatting, linting, tests, and Rust documentation. The broader matrix includes macOS and Linux on x86-64 and ARM64. For a version change, maintainers can **preview** the release helper with an example version.

```sh
scripts/release.sh 0.1.0
```

Adding `--confirm` on a clean `main` checkout changes the manifest and lockfile, builds a release, commits, and pushes to `main`. After successful CI on that push, the [release workflow](https://github.com/MrFrydae/Shortcut-CLI/blob/main/.github/workflows/release.yml) publishes the archives and SHA-256 files for a new tag. An existing tag skips publication.

## Maintain this wiki

```sh
git clone https://github.com/MrFrydae/Shortcut-CLI.wiki.git
cd Shortcut-CLI.wiki
git status --short --branch
```

Edit the Markdown pages, update `Home.md` and `_Sidebar.md` for new pages, and check the rendered links. Keep examples for the published version separate from preview features. Compare the [command reference](https://github.com/MrFrydae/Shortcut-CLI/wiki/Command-Reference) with the installed binary's help. Before publishing, check for credentials and real workspace data. A push to the wiki's default branch publishes the pages independently of the Rust repository.

[Editing GitHub wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages) · [Report a documentation problem](https://github.com/MrFrydae/Shortcut-CLI/issues/new)
