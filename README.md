# tree-sitter-jakt

[![CI](https://github.com/grammar-grove/tree-sitter-jakt/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-jakt/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Jakt, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Taken with its history from [SerenityOS/tree-sitter-jakt](https://github.com/SerenityOS/tree-sitter-jakt). Upstream
changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- `comptime` generic parameters (`fn f<comptime N: i32>()`) are errors.
- Type aliases (`type Id = i32`) are read as two expressions.
- `relative parent(n)` imports and generic trait arguments in `implements(Add<A, B>)` are errors.
- Open problems are tracked in the [issues](https://github.com/grammar-grove/tree-sitter-jakt/issues).

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

Upstream's work is under the [BSD 2-Clause License](LICENSE-BSD-2-Clause), with upstream's authorship retained; our
changes are under the [MIT License](LICENSE). [NOTICE](NOTICE) lists the modified files and the code taken from other
projects.
