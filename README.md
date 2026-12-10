# quorum-ai

Skills that help AI coding assistants work with the Quorum programming
language. The repository is a Claude Code plugin marketplace: a catalog of
plugins that you add once, then install the plugins you need.

## Plugins

| Plugin | For | Skill |
|---|---|---|
| `quorum` | anyone writing Quorum programs | **quorum-compile**: compile and run programs with the `quorum` command, read errors, and make JavaScript or Python versions |
| `quorum-language` | people changing Quorum's compiler or standard library | **quorum-language-development**: test changes in a quorum-language checkout against its own library |
| `quorum-test` | people writing Quorum's tests | **quorum-test**: the layout of quorum-test, adding tests and testers, back ends, and running the suite |

## Installing

In Claude Code:

```
/plugin marketplace add qorf/quorum-ai
/plugin install quorum@quorum-ai
```

Install `quorum-language@quorum-ai` and `quorum-test@quorum-ai` the same way
if you work on those repositories. To get changes later, refresh the
marketplace from the `/plugin` menu.

A repository can suggest these plugins to everyone who opens it by
committing a `.claude/settings.json` like this one:

```json
{
  "extraKnownMarketplaces": {
    "quorum-ai": {
      "source": { "source": "github", "repo": "qorf/quorum-ai" }
    }
  },
  "enabledPlugins": {
    "quorum-test@quorum-ai": true
  }
}
```

Each person still installs the plugin once, and the settings only apply
after they trust the folder.

## Layout

```
.claude-plugin/marketplace.json        the catalog: lists the plugins below
plugins/<plugin>/
  .claude-plugin/plugin.json           the plugin's name, version and description
  skills/<skill>/SKILL.md              the skill Claude Code reads
```

To add a plugin, make a folder like the others under `plugins/`, and add an
entry for it in `marketplace.json`. Skills here are read by anyone, so they
must not name one person's folders or files, and should describe Quorum as
it is released.
