# lazy-snap

Tiny hashing library for CLI tools.

## Why

The goal is a small, predictable tool that is easy to read and easy to test.

## Features

- Fast startup time
- Clear progress output for long runs
- Works well with pipes

## Getting started

```bash
cargo install lazy-snap
```

## Usage

```rust
$ lazy-snap --help
$ lazy-snap --input data.txt
$ lazy-snap --input data.txt --verbose
```

## Roadmap

- Publish prebuilt binaries
- Improve error messages for common mistakes
- Add a Windows-specific test matrix

## Contributing

Pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

MIT — see [LICENSE](LICENSE).
