# Getting started

## Installation

Just clone the repo and add the git dir to the PATH variable:

```
git clone git@github.com:OpenCockpit/SkinMosaic.git
```

## Quick start

```
ymlcompile <domain> [srcbase] [dstbase] [cmnbase]
```

`<domain>` is the plugin's directory name. The base directories are optional, see below.

## Directories and git repositories

A plugin's skin lives in three places, each its own git repository:

| Role | Directory | Content |
|---|---|---|
| **src** | `<srcbase>/<domain>` (`$HOME/git/dev/<domain>`) | the plugin's development repository; its skin sources are in `src/skin/<skin>/`: `skin.yml` and the `*.yml` of its screens, bodies and parts, and the plugin's own images in `src/skin/images/` |
| **cmn** | `<cmnbase>/Common` (`$HOME/git/dev/Common`) | the shared building blocks of all plugins, in `src/skin/default/`: the frame (`screenpart_Window`), `frames`, `colors`, `fonts`, `defaults`, `lists`, the pager, the player parts, ..., with their icons and images |
| **dst** | `<dstbase>/<domain>` (`$HOME/git/rel/<domain>`) | the plugin's release repository, what its package is built from; the compiled `skin.xml` is written to `src/skin/<skin>/` |

```mermaid
flowchart LR
    subgraph DEV["$HOME/git/dev"]
        SRC["src: &lt;domain&gt;/src/skin/&lt;skin&gt;<br/>skin.yml, *.yml"]
        CMN["cmn: Common/src/skin/default<br/>shared *.yml, icons, images"]
    end
    subgraph REL["$HOME/git/rel"]
        DST["dst: &lt;domain&gt;/src/skin/&lt;skin&gt;<br/>skin.xml"]
    end
    SRC -->|"ymlcompile (SkinMosaic)"| DST
    CMN -.->|included| DST
```

- **An include is looked up in src first, then in cmn**, so a plugin overrides a shared building block by placing a `.yml` of the same name in its own skin directory (see [Where an include is found](Mosaic-Compiler#where-an-include-is-found)).
- **A skin variant is compiled if its directory exists in dst**: `ymlcompile` goes through the directories of `<dstbase>/<domain>/src/skin` and compiles the ones that have a `skin.yml` in src.
- **Only dst is packaged**: the package of a plugin installs its compiled `skin.xml` (and images), not the Mosaic sources.
- **SkinMosaic** itself is in `$HOME/git/dev/SkinMosaic`, on the `PATH`.

The base directories default to `$HOME/git/dev` (src and cmn) and `$HOME/git/rel` (dst); pass them to `ymlcompile` to build against a different checkout (e.g. a worktree) without touching `$HOME/git`.

## A skin in one directory

A skin that is all in one directory needs no src, cmn and dst: give the compiler the `skin.xml` (see [`yml2xml`](Authoring-in-Mosaic#tools)) and the file to write, and it uses the directory of the source for all three:

```
yml2xml skin.yml skin.xml
xmlinc skin.xml out.xml
```

Every part the skin includes has to be in that directory (or the one above it): there is no `Common` to fall back on, so a part that is not there is reported as `ERROR: inc file: ... not found.` A skin that uses the shared parts gives the common directory (and the destination, if it differs from the source) as the third and fourth argument:

```
xmlinc <source file> <destination file> [<destination dir> [<common dir>]]
```

## How a skin is compiled

For every skin variant of the plugin (the directories of `src/skin`, e.g. `default`), `ymlcompile` converts `skin.yml` and compiles it, with everything it includes, into the flat `skin.xml` of the dst tree. [The Mosaic compiler](Mosaic-Compiler#how-a-skin-is-compiled) describes the steps.

## Compiling one screen

To debug a single screen without compiling all the others, compile the skin completely once, then recompile only the `screen_*` file you are working on — its screen replaces the one of the same name in the compiled `skin.xml`:

```
xmlcompilescreen <domain> <screen_file | screen name> [srcbase] [dstbase] [cmnbase]
```

A screen name (not `screen_...`) is the screen of that name wherever the skin defines it. The other screens are not touched, so a change somewhere else (the globals, a part several screens include) needs a full compile.