# Getting started

## Installation

Just clone the repo and add the git dir to the PATH variable:

```
git clone git@github.com:OpenCockpit/SkinForge.git
```

## Quick start

```
zmlcompile <domain> [srcbase] [dstbase] [cmnbase]
```

`<domain>` is the plugin's directory name. The base directories are optional, see below.

## Directories and git repositories

A plugin's skin lives in three places, each its own git repository:

| Role | Directory | Content |
|---|---|---|
| **src** | `<srcbase>/<domain>` (`$HOME/git/dev/<domain>`) | the plugin's development repository; its skin sources are in `src/skin/<skin>/`: `skin.zml` and the `*.zmlinc` of its screens, bodies and parts, and the plugin's own images in `src/skin/images/` |
| **cmn** | `<cmnbase>/Common` (`$HOME/git/dev/Common`) | the shared building blocks of all plugins, in `src/skin/default/`: the frame (`screenpart_Window`), `frames`, `colors`, `fonts`, `defaults`, `lists`, the pager, the player parts, ..., with their icons and images |
| **dst** | `<dstbase>/<domain>` (`$HOME/git/rel/<domain>`) | the plugin's release repository, what its package is built from; the compiled `skin.xml` is written to `src/skin/<skin>/` |

```mermaid
flowchart LR
    subgraph DEV["$HOME/git/dev"]
        SRC["src: &lt;domain&gt;/src/skin/&lt;skin&gt;<br/>skin.zml, *.zmlinc"]
        CMN["cmn: Common/src/skin/default<br/>shared *.zmlinc, icons, images"]
    end
    subgraph REL["$HOME/git/rel"]
        DST["dst: &lt;domain&gt;/src/skin/&lt;skin&gt;<br/>skin.xml"]
    end
    SRC -->|"zmlcompile (SkinForge)"| DST
    CMN -.->|included| DST
```

- **An include is looked up in src first, then in cmn**: in the plugin's `src/skin/<skin>`, in its `src/skin`, in `Common/src/skin/<skin>`, in `Common/src/skin`. A plugin overrides a shared building block by placing a `.zmlinc` of the same name in its own skin directory.
- **A skin variant is compiled if its directory exists in dst**: `zmlcompile` goes through the directories of `<dstbase>/<domain>/src/skin` and compiles the ones that have a `skin.zml` in src.
- **Only dst is packaged**: the package of a plugin installs its compiled `skin.xml` (and images), not the ZAML sources.
- **SkinForge** itself is in `$HOME/git/dev/SkinForge`, on the `PATH`.

The base directories default to `$HOME/git/dev` (src and cmn) and `$HOME/git/rel` (dst); pass them to `zmlcompile` to build against a different checkout (e.g. a worktree) without touching `$HOME/git`.

## How a skin is compiled

For every skin variant of the plugin (the directories of `src/skin`, e.g. `default`), `zmlcompile`

1. converts `skin.zml` to `skin.xml` with `zml2xml`, when `skin.zml` changed or there is no `skin.xml` yet. This `skin.xml` is the list of what the skin includes: its globals and its screens.
2. compiles it with the compiler (`xmlinc`, see [The ZAML compiler](ZAML-Compiler)) into the `skin.xml` of the destination tree. Each `.zmlinc` the skin includes (its screens, their bodies and parts, the shared building blocks of `Common`) is converted when the compiler reaches it, in a temporary directory; nothing is written next to the sources.
3. replaces `%PLUGIN%` with the plugin's name and formats the result with `xmlpretty`.

The result is the flat `skin.xml` enigma2 loads.

## Compiling one screen

To debug a single screen without compiling all the others, compile the skin completely once, then recompile only the `screen_*` file you are working on — its screen replaces the one of the same name in the compiled `skin.xml`:

```
xmlcompilescreen <domain> <screen_file | screen name> [srcbase] [dstbase] [cmnbase]
```

A screen name (not `screen_...`) is the screen of that name wherever the skin defines it, e.g. a member of a `screenfamily`. The other screens are not touched, so a change somewhere else (the globals, a part several screens include) needs a full compile.

## One file

`zml2xml <.zml/.zmlinc file> [dst .xml/.xmlinc]` converts a single file to XML, with its loops, tables and lists expanded, to see what they become; `zml2svg` draws its layout (see [Checking a layout](Skin-Design-Guide#checking-a-layout)).
