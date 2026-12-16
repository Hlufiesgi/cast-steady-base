# cast-steady-base

![CI](https://img.shields.io/github/actions/workflow/status/Hlufiesgi/cast-steady-base/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/Hlufiesgi/cast-steady-base?color=blue) ![Version](https://img.shields.io/badge/version-2.7.7-green)

cast-steady-base is a command-line tool for processing and transforming text files with configurable pipelines. It reads input files, applies line-by-line transformations (trim, uppercase, line numbering), and writes results with colored, structured terminal output via Rich. Supports YAML configuration files and verbose logging mode.

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Running Tests](#running-tests)
- [Contributing](#contributing)
- [Changelog](#changelog)
- [License](#license)

## Features

- Full type annotations with mypy/pyright compatibility
- Stdin support for piping: `cat data.txt | cast-steady-base --output -`
- Cross-platform: tested on Linux, macOS, and Windows
- Line-by-line text processing with configurable trim, uppercase, and line numbering
- Rich terminal output with colored, structured formatting and progress indicators
- YAML configuration file support for reusable processing pipelines

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install cast-steady-base
# or
pipx install cast-steady-base
# or from source
git clone https://github.com/Hlufiesgi/cast-steady-base.git
cd cast-steady-base && pip install -e .
```

## Usage

```bash
# Process a file with default settings
cast-steady-base --input data.txt --output result.txt

# Use a YAML config file and verbose logging
cast-steady-base --config config.yaml --verbose

# Pipe from stdin
cat data.txt | cast-steady-base --output -

# Show help and version
cast-steady-base --help
cast-steady-base --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
cast-steady-base/
├── src/cast_steady_base/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 kenji park.

## Acknowledgements

- Built with Click, Rich, and PyYAML
- CI/CD powered by [GitHub Actions](https://github.com/features/actions)
- Badges by [shields.io](https://shields.io)
- Inspired by best practices from the open-source community
