# Leo 🦁

Leo is a command-line tool for running scripts as subcommands. In its simplest form, an executable
named `leo-hello` in your `PATH` or in a Leo workspace runs as `leo hello`.

Use `leo kv` to save and query values in a local JSON file. On macOS,
`leo clip` copies saved values or files to the clipboard.

## Installation

```sh
brew install --cask stealthfactory/leo/leo
```

You can also grab a macOS binary from [GitHub Releases](https://github.com/StealthFactory/leo/releases).

## Usage

### Adding a command

```sh
leo generate hello
leo hello world
# leo hello: world
```

Leo puts the generated script in `~/.config/leo/commands` by default. Edit it
or drop in an executable script you already have with a `leo-` prefix. Add a
`# leo:` or `// leo:` comment near the top to give it a description in
`leo help`.

### The store

```sh
leo kv deploy.host staging.example.com
leo kv deploy.host                     # staging.example.com
leo kv -s deploy                       # find saved values
leo kv limits '{"cpu":2}'
leo kv --query '.cpu' limits           # 2
leo kv -d deploy.host
```

`kv` is an alias for `store`. Run it on its own to list what you've saved.
Leo parses valid JSON and saves everything else as a string. It'll ask
before replacing a value. Use `-f` to skip the prompt.

`--secret` hides a value from lists and search results. The store is still a
plain text file at `~/.config/leo/store.json` by default. Run `leo kv --help`
for the other options.

### Clipboard (macOS)

```sh
leo clip limits                        # copy the JSON
leo kv logo "$PWD/logo.png"            # save the path to a file
leo clip logo                          # copy the file
```

If `logo.png` exists, you can paste the file into Finder or Slack.
You can also pass the path directly with `leo clip ./logo.png`.

## Configuration

Run `leo config show` to see where Leo looks for things, or `leo config setup`
to change those paths. To keep work and personal scripts in separate
directories, put this in `~/.config/leo/config.toml`.

```toml
[[workspace]]
name = "personal"
path = "~/.config/leo/commands"

[[workspace]]
name = "work"
path = "~/work/leo-commands"
```

Leo looks in `LEO_PATH` first, then your workspaces, then your shell's `PATH`.

## Development

- `make build` builds `./leo` with [Rust](https://rustup.rs).
- `make check` runs formatting checks, Clippy, and tests. The CLI compatibility
  tests use Python 3.
- `make install` installs Leo in `~/.local/bin`.
- See [Releasing](.github/RELEASING.md) for the release steps.

Stealth Factory Make #1

<img width="300" alt="Stealth Factory logo" src="https://github.com/user-attachments/assets/507399d5-2300-4550-9a0b-166d0a81a34a" />

## License

[MIT](LICENSE)
