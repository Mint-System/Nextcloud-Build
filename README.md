Nextcloud Build
===

[![matrix-badge](https://matrix.to/img/matrix-badge.svg)](https://matrix.to/#/#nextcloud-build:mint-system.ch)

This is the [Mint System](https://www.mint-system.ch/) Nextcloud development environment.

This projects provides a highly opinionated way to develop Nextcloud and Nextcloud apps.

## Requirements

The Nextcloud development environment has the following requirements:

* [Docker](https://docs.docker.com/engine/install/) and [Docker Compose](https://docs.docker.com/compose/)
* [uv](https://docs.astral.sh/uv/) for the documentation build
* bash/zsh alias `task='./task'` with optional [completion](https://github.com/janikvonrotz/dotfiles/blob/master/oh-my-zsh-completions/_task)

## Usage

Clone this repository.

```bash
git clone git@github.com:Mint-System/Nextcloud-Build.git
cd Nextcloud-Build
```

**Start Nextcloud**

Run docker compose. Nextcloud is available at <http://localhost> with user `admin` and password `admin`.

```bash
task start
```

See [Usage](usage.md) for details about the project commands.

## Documentation

Initialize the documentation build dependencies:

```bash
task init-zensical-docs
```

Run the documentation development server:

```bash
task dev-zensical-docs
```

Build the documentation website:

```bash
task build-zensical-docs
```

Serve the built documentation:

```bash
task serve-zensical-docs
```
