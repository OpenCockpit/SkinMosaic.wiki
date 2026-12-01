# SkinForge - Next generation Enigma2 skin design with a high level skin design language

An enigma2 skin is natively just a flat XML file: no includes, no macros, no relative positioning, no variables, no reuse. If you maintain more than one plugin and want a consistent look — or want to change a button style in one place instead of in every `skin.xml` that copy-pasted it — you're stuck hand-editing pixel coordinates in N files at once.

Modern enigma2 distributions add some more advanced features like includes, templates, panels. But those only provide limited support for hierarchical design with reusable building blocks. As those skin elements are rendered directly on the box on the fly, those shortcomings were probably required due to limited box processing power. This can be avoided by using an offline skin compiler.

SkinForge doesn't change what enigma2 itself understands — it compiles a richer source down to the plain, flat XML enigma2 actually loads.

SkinForge is not just a theoretical design study but has proven to work. The system skin `MaterialSkinCockpit` with about 300 screens has been designed and compiled with it.

## Source and output

A skin is written in **ZAML** (Zenith Advanced Markup Language): a `skin.zml` and the `.zmlinc` parts it includes, see [Authoring in ZAML](Authoring-in-ZAML). `zmlcompile` compiles it into the **XML** enigma2 itself understands, the `skin.xml` the box loads, see [The ZAML compiler](ZAML-Compiler).

All plugins share the same compiler and the same `Common` directory of reusable building blocks (buttons, title bars, colors, frames, ...).

```mermaid
flowchart TD
    SKIN["skin.zml<br/>the skin: what it includes"] --> XMLINC{{"zmlcompile<br/>the compiler"}}
    PARTS[".zmlinc<br/>screens, bodies, parts"] --> XMLINC
    COMMON[("Common/<br/>shared .zmlinc building blocks")] --> XMLINC
    XMLINC --> FINAL(["skin.xml<br/>compiled, what enigma2 loads"])
```

## Pages

| Page | Content |
|---|---|
| [Getting started](Getting-Started) | Installation, the `zmlcompile` command, the directories and git repositories (src, cmn, dst) and how a skin is compiled |
| [Skin examples](Skin-Example) | Examples of `for`, `table` and `list` from the Cockpit skins, each with what it becomes, a whole screen built from a table and lists, why most screens fit that pattern, and the layout graphic generated during compile |
| [Skin design guide](Skin-Design-Guide) | How to structure a screen (frame, header, body, footer), the frame variables, writing a body with `$width`/`$height`, dialogs, the output resolution, checking a layout and changing a skin with the SVG tools |
| [Authoring in ZAML](Authoring-in-ZAML) | The language, from the simple constructs to the complex ones: syntax, elements, variables, formulas, includes and parameters, frames, screen families, default widgets, loops, tables, list templates and lists, and the tools |
| [The ZAML compiler](ZAML-Compiler) | How the compiler works through a skin: the steps of a compile, where an include is found, how positions and default widgets are resolved, what it checks and reports, and how it is run |
