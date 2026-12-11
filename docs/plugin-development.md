# Developing the DocForge.live plugin

The plugin lives in [r9s9/docforge-claude-plugin](https://github.com/r9s9/docforge-claude-plugin).
It holds only what installing and listing it needs:

```
.claude-plugin/plugin.json          the plugin manifest (that repository is the plugin)
.claude-plugin/marketplace.json     lets Claude Code add it as a marketplace
skills/docforge/SKILL.md            what Claude reads first: routing, setting up and running the toolkit
skills/docforge/references/         the three workflows, plus rules and formats
commands/                           /docforge-live:make-template, fill-template, check-document
assets/icon.svg                     the listing icon (the docforge.live mark, no <style>)
README.md, LICENSE, SECURITY.md     the listing description, license and security contact
```

Everything else lives here, in docforge-toolkit:

- `plugin_checks/`: the plugin's checks
- `plugin_evals/`: its eval cases
- `.github/workflows/plugin.yml`: runs the checks against the plugin
- this file

Why it's split this way: Anthropic's directory refuses code from an
organization it hasn't verified, and refuses files an AI agent may take as
instructions, such as `CLAUDE.md`. So the plugin holds no code, no CI, no
evals and no developer notes. The code its skill runs is this repository's
`docforge-live` package, installed from PyPI at the version `SKILL.md` pins.

The three commands are entry points only. Each one names a workflow and hands
over to the docforge skill, which holds the rules. They load as slash commands
in Claude Code and Cowork, and as skills in claude.ai chat, so they hold no
paths or placeholders other than one `$ARGUMENTS`.

## Rules

- **Until the first version is published,** plugin changes go to its `main`
  branch.
- **After the first version is published,** never commit to the plugin's
  `main` directly. Do each new version on its own branch (for example
  `release/1.1.0`), raise `version` in `.claude-plugin/plugin.json` there, and
  merge into `main` only when the owner says the version is ready. The
  directory tracks `main`: every commit pushed to it becomes a new version.
- Only these files belong in the plugin; `plugin_checks` refuses anything
  else at the top level, any code, and any agent instruction file.
- Pin a toolkit version only once it is on PyPI.

## Checks

`plugin_checks/` covers:

- only the files, types, sizes and counts the directory and Claude's uploaders
  accept, and no agent instruction files
- text the directory's scan reads as shell commands
- the Agent Skills spec, the commands, the hand-over rules, and the eval cases
  in `plugin_evals/`
- the toolkit commands the skill mentions, which must all exist
- one pinned `docforge-live` version everywhere
- no whole-disk file searches in the skill
- the whole make, fill and check flow, set up by following `SKILL.md`'s own
  steps: install the pinned version from PyPI into a fresh environment, then
  run the workflows

`.github/workflows/plugin.yml` runs them against the plugin's `main` on every
push here and every day. To check a release branch, run that workflow by hand
from the Actions tab with the branch name.

Before pushing to the plugin, run them locally: with the plugin next to this
repository and this package installed with pytest, run pytest on
`plugin_checks` with `--plugin` pointing at the plugin. Also run
`claude plugin validate --strict` on the plugin.

## Changing the toolkit

1. Change it here and release a new version (README, "Releasing").
2. In the plugin, raise the pinned version in `skills/docforge/SKILL.md`
   everywhere it appears ("Run the toolkit") and in the README; the checks
   fail if two pins disagree.
3. Raise `version` in the plugin's `.claude-plugin/plugin.json` and release
   the plugin (see "Rules").

## Evals

`plugin_evals/` holds six cases in the format of Claude Code's plugin evals
("Plugin evals" in the Claude Code docs):

- make a template that keeps the boilerplate fixed
- make a Full template from one report, and hand over its files
- fill from a brief
- check and fix
- batch
- one ordinary Word request that must not use the plugin

Each case asks Claude to generate the demo documents first, so no binary
fixtures are needed. Run them from the plugin's folder with Claude Code's
plugin eval command, pointing `--eval-dir` at this repository's
`plugin_evals` and allowing the Bash, Write and Edit tools.

- **Toolkit:** the runs use Claude Code's sandboxed Bash, which is offline,
  so have the pinned `docforge-live` version in your `python3` beforehand.
- **Cost:** evals use your Claude plan. Each case runs once per arm (with and
  without the plugin). Use `--runs 3` before a release for steadier scores.

## Testing the plugin in Claude

- **Claude Code:** start it with `--plugin-dir` pointing at the plugin, then
  ask for something the skill covers, or run `/docforge-live:docforge` or one
  of the three commands, such as `/docforge-live:make-template`.
- **claude.ai and Cowork:**
  1. Zip the plugin repository.
  2. Upload it under **Customize > Plugins > Add > Upload plugin**.
  3. Turn on code execution and file creation.
- **claude.ai, skill only:** zip the `skills/docforge` folder, so that
  `docforge/SKILL.md` is at the top, then **Customize > Skills > Upload a
  skill**.

The first test in a new environment shows the toolkit being installed from
PyPI; later ones find it already there.

## Releasing the plugin

1. On a release branch, raise `version` in `.claude-plugin/plugin.json`.
2. Run `plugin.yml` by hand on that branch, and `claude plugin validate
   --strict`.
3. Test the branch in Claude (see above).
4. Merge into `main` only when the owner says the version is ready. The
   directory then picks it up and scans it; publish it from the developer
   portal at [claude.ai/directory/manage](https://claude.ai/directory/manage).
