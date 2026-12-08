# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a fork of Chromium, the open-source browser project. It uses GN (a meta-build system) to generate Ninja build files, and Siso/Ninja for compilation.

## Key Architecture

**Major Components:**
- `//chrome/`: Chrome/Chromium browser application and related code
- `//content/`: Core browser engine and rendering pipeline  
- `//chromeos/`: Chrome OS specific code
- `//components/`: Shared components used across products
- `//base/`: Fundamental utilities and abstractions
- `//build/`: Build system configuration and scripts
- `//third_party/`: External dependencies (WebKit, V8, etc.)

**Build System:**
- GN: Meta-build system that generates Ninja files (see `gn help`)
- Siso/Ninja: Actual compilation (with optional remote execution)
- `args.gn`: Per-build-directory configuration

## Essential Commands

**Setup (one-time):**
```bash
./build/install-build-deps.sh  # Install system dependencies
gn gen out/Default             # Generate Ninja files for Default build
gclient runhooks               # Download additional binaries
```

**Building:**
```bash
autoninja -C out/Default chrome               # Build the browser
autoninja -C out/Default chrome/test:unit_tests  # Build test suite
gn ls out/Default | grep test                 # List all test targets
```

**Running:**
```bash
out/Default/chrome                            # Launch the browser
out/Default/unit_tests --gtest_filter="TestName.*"  # Run specific tests
```

**Development:**
```bash
git rebase-update  # Update branch on top of origin/main
gclient sync       # Sync dependencies after git operations
git diff HEAD~1    # See changes (Chromium uses Gerrit, not GitHub PRs)
```

## Build Configuration

Edit `out/Default/args.gn` for build options:
- `is_debug=true/false`: Debug vs Release build
- `is_component_build=true`: Faster incremental builds (larger binaries)
- `symbol_level=0/1/2`: Debug symbol granularity (affects build time)
- `use_remoteexec=true`: Enable remote caching/execution if available

See [GN build configuration docs](https://www.chromium.org/developers/gn-build-configuration).

## Finding Tests

To find which test target contains a test file:
```bash
gn refs out/Default --testonly=true --type=executable --all path/to/test.cc
```

## Documentation

- [Build instructions](./docs/linux/build_instructions.md) (platform-specific)
- [How to extend web test framework](./docs/how_to_extend_web_test_framework.md)
- [Full docs index](./docs/README.md)
- [Directory structure guide](https://www.chromium.org/developers/how-tos/getting-around-the-chrome-source-code)

## Tips

- **Slow builds?** Try `is_component_build=true` or reduce `symbol_level`
- **Out of memory?** See the linker crash section in build docs
- **Code navigation:** Use `gn refs` and `gn desc` to understand dependencies
- **Large repo:** Use `watchman` to speed up `git status` (see build instructions)
