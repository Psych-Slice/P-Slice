# HR-Slice

**HR-Slice** is an independent fork of [P-Slice](https://github.com/Psych-Slice/P-Slice), a Friday Night Funkin' engine that combines ideas and features from Psych Engine and newer versions of FNF (V-Slice).

This repository is intended to evolve beyond a simple rebrand: HR-Slice will maintain the P-Slice foundation while developing its own improvements, quality-of-life features, and identity.

> HR-Slice is a community project and is not affiliated with the official Friday Night Funkin' team.

## Project goals

- Preserve the useful foundations and existing functionality inherited from P-Slice.
- Develop original gameplay, interface, and quality-of-life improvements.
- Keep changes maintainable and compatible with the engine's existing architecture.
- Provide clear builds and release notes when changes are ready.

## Current foundation

HR-Slice inherits the P-Slice feature set, which includes:

- A V-Slice-inspired Freeplay menu.
- Results screen and character selection.
- Pausable cutscenes and gameplay interface features.
- Player editor and other engine customizations.

The inherited features and their status may change as HR-Slice develops. See the [upstream project](https://github.com/Psych-Slice/P-Slice) for its original documentation and history.

## Roadmap

The fork's development will focus on improvements such as:

- More configurable controls and gameplay options.
- Better practice and training tools.
- Additional HUD customization and clearer gameplay feedback.
- Further interface and usability refinements.

This roadmap is a set of development goals, not a claim that every item is already implemented.

## Downloads

When available, builds will be published in the repository's [Actions](https://github.com/DemonDevvv/HR-Slice/actions) or [Releases](https://github.com/DemonDevvv/HR-Slice/releases).

Only use builds from workflows or releases that have completed successfully.

## Building from source

HR-Slice uses the Haxe/Lime toolchain inherited from P-Slice.

### Requirements

- Git
- Haxe 4.3.6 or newer
- The libraries and platform dependencies required by P-Slice
- On Windows, the Visual Studio C++ build tools and a supported Windows SDK

### Setup

1. Clone this repository.
2. Run the setup script for your platform from the `setup` directory:
   - Windows: `setup/Windows.bat`
   - Linux/macOS: `setup/Unix.sh`
3. Build with Lime, replacing `<platform>` with your target:

```sh
lime test <platform>
```

For platform-specific requirements or troubleshooting, consult the [P-Slice wiki](https://github.com/Psych-Slice/P-Slice/wiki) and the upstream setup documentation. Some instructions may be updated as HR-Slice diverges from upstream.

## Branches

- `master`: main HR-Slice branch.
- `master-dev`: development branch, if/when maintained.

Branch availability and stability can change during development.

## Credits

HR-Slice is based on [P-Slice](https://github.com/Psych-Slice/P-Slice). Full credit for inherited code, assets, and contributions remains with their original authors and contributors.

- [P-Slice repository](https://github.com/Psych-Slice/P-Slice)
- [P-Slice contributors](https://github.com/Psych-Slice/P-Slice/graphs/contributors)
- [P-Slice wiki](https://github.com/Psych-Slice/P-Slice/wiki)

## License

HR-Slice retains the license applicable to the upstream code. See the repository's [LICENSE](LICENSE) file for the exact terms.
