<p align="center">
  <img alt="satisfies-labs — Type-safe developer tools for the terminal." src="./assets/banner.png" width="100%">
</p>

## About

**satisfies-labs** builds open-source developer tools for the terminal, written in strict TypeScript.
We focus on tools that need no setup, respect your existing environment, and stay out of your way.

## Projects

| Project | Description | Status |
| --- | --- | --- |
| [**tuiaux**](https://github.com/satisfies-labs/tuiaux) | Monitor GitHub Actions and GitLab CI pipelines (self-hosted included) from a keyboard-driven terminal UI, built with [OpenTUI](https://github.com/anomalyco/opentui). | Active development |

Try tuiaux without any token:

```sh
bunx tuiaux --demo
```

## Engineering principles

- **Type safety first.** Every project runs with `strict: true`. We avoid `any` and type assertions, and prefer `satisfies` and runtime validation at system boundaries.
- **Zero configuration by default.** Tools reuse what is already there (existing CLI logins, git remotes, terminal themes) and work out of the box.
- **Secure by design.** No secrets are stored. Credentials come from your environment or your existing tooling.
- **Small, reviewed changes.** Conventional commits, automated releases, and CI checks on every pull request.

## Contributing

Contributions are welcome, from bug reports to new features.

1. Read the `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` of the repository you want to contribute to.
2. Look for issues labelled `good first issue` or `help wanted`.
3. Open an issue to discuss significant changes before submitting a pull request.

## Security

Please do not report security vulnerabilities through public issues. Follow the instructions in each repository's `SECURITY.md` to report them privately.

## License

Unless stated otherwise, our projects are released under the [MIT License](https://opensource.org/licenses/MIT).
