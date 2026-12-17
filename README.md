# Common Config

This repository contains shared code for all of our Elixir repositories. This includes configuration files for credo, dialyzer, formatting, and github actions. It syncs all files to repositories on a file change to this repository.

<!-- {x-release-please-start-version} -->

Currently at version `1.20.0`

<!-- {x-release-please-end} -->

## Directories

- `scripts` contains javascript and elixir scripts that are ran on each repository. These could be as simple as copying a file to the repository, or as advanced as changing the `mix.exs` AST to update dependencies.

- `templates` contains files that are copied or templated to the repository.

## Usage

- Copy [./templates/.github/workflows/common-config.yaml](./templates/.github/workflows/common-config.yaml) file into your repo's `/.github/workflows/` directory.
- Alter your common-config.yaml file by replacing `$\{{` with `${{`.
- Create a PR.
- On initial merge and on a [recurring schedule](./templates/.github/workflows/common-config.yaml#L15), updates will be synced with this repository.

## AI Agents

Every repository receives a shared `AGENTS.md` (with a `CLAUDE.md` that imports it) and a set of agent skills in `.claude/skills/` and `.agents/skills/`: `pull-request`, `incorporate-feedback`, and `pr-review`. Repository-specific agent guidance goes in `.agents/PROJECT.md`, which is never synced and is picked up by both files.

## Community Health Files

`SECURITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md` and issue templates are not synced from here. They live in each organization's [`.github` repository](https://github.com/beam-community/.github), which GitHub applies to every repository that has no file of its own. Delete a repository's copy to fall back to the organization default.

## Hex Publishing

Packages are moving from the `HEX_API_KEY` secret to Hex workload identities configured on hex.pm. See [Hex Workload Identity](./docs/hex-workload-identity.md) for the configured identities and how to add a repository.
