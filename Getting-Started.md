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

`<domain>` is the plugin's directory name.

The base-path arguments are optional and independently default to `$HOME/git/dev`, `$HOME/git/rel` and `$HOME/git/dev`; pass them to build against a different checkout (e.g. a worktree) without touching `$HOME/git`:
`srcbase` holds the plugin's own source (`<srcbase>/<domain>/src/skin`),
`dstbase` the destination tree (`<dstbase>/<domain>/src/skin`), and
`cmnbase` the shared `Common` tree (`<cmnbase>/Common/src/skin`).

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
