# dfw-productivity-tools

## GitMan

This repository uses [GitMan](https://gitman.readthedocs.io/) to download all dfw repositories.

### Prerequisites

- Python 3.6 or higher
- pip (Python package manager)

### Installation

1. Install gitman using pip:

```bash
pip install gitman
```

2. Verify the installation:

```bash
gitman --version
```

### Usage

#### Initialize and Download All Repositories

To download all the repositories defined in `gitman.yml`:

```bash
gitman install
```

This will clone all repositories into the `repositories` directory.

#### Update All Repositories

To update all repositories to their latest versions:

```bash
gitman update
```

#### List the Status of All Repositories

To see the status of all repositories:

```bash
gitman list
```

#### Configuration

The configuration is stored in `gitman.yml`.

To add new repositories, edit the `gitman.yml` file and add a new entry under the `sources` section:

```yaml
- name: your-repo-name
  type: git
  repo: https://your-repo-url
  rev: branch-or-tag
```