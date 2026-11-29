# SkinForge - Next generation Enigma2 skin design with 3-tier high level skin design language

An enigma2 skin is natively just a flat XML file: no includes, no macros, no relative positioning, no variables, no reuse. If you maintain more than one plugin and want a consistent look — or want to change a button style in one place instead of in every `skin.xml` that copy-pasted it — you're stuck hand-editing pixel coordinates in N files at once.

Modern enigma2 distributions add some more advanced features like includes, templates, panels. But those only provide limited support for hierarchical design with reusable building blocks. As those skin elements are rendered directly on the box on the fly, those shortcomings were probably required due to limited box processing power. This can be avoided by using an offline skin compiler.

SkinForge doesn't change what enigma2 itself understands — it compiles a richer source down to the plain, flat XML enigma2 actually loads.

## Language levels

0. **XML** — the original flat XML language enigma2 itself understands; nothing to compile since it already is the target format.
1. **XML+** — the enhanced hierarchical XML dialect (includes, variables, relative positioning, compile-time color/formula checking) compiled end-to-end to XML with `xmlcompile`. See [The XML+ compiler](XML-Plus-Compiler).
2. **YAML** — a readable YAML dialect (`skin.yml` / `*.ymlinc`) that losslessly round-trips to/from XML+, compiled end-to-end with `ymlcompile`. Editors like Notepad++ allow to edit YAML sources conveniently. See [Authoring in YAML](Authoring-in-YAML).
3. **ZAML** (Zenith Advanced Markup Language) — an optional thin layer on top of YAML that adds a `for` loop (a screen repeating the same block N times with an index or a list of values), tables (elements laid out in rows and columns, their positions and sizes worked out) and lists (a `Listbox` whose template row is written as a table). Its source expands to plain YAML before anything else runs, compiled end-to-end with `zmlcompile`. See [Authoring in ZAML](Authoring-in-ZAML).

The latter three (XML+, YAML, ZAML) share the same compiler and the same `Common` directory of reusable building blocks (buttons, title bars, colors, ...) — ZAML expands to YAML, which is simply converted to XML+, then compiled the same way.

SkinForge is not just a theoretical design study but has proven to work. The system skin `MaterialSkinCockpit` with about 300 screens has been designed and compiled with it.

```mermaid
flowchart TD
    ZML[".zml / .zmlinc<br/>ZAML source"] -->|zml2ymldomain| YML
    YML[".yml / .ymlinc<br/>YAML source"] -->|"yml2xmldomain (.yml only)"| XMLP
    HAND["hand-written XML+"] -.-> XMLP
    XMLP[".xml / .xmlinc<br/>XML+ source"] -->|"xmlprettydomain, then xmlinc"| FLAT
    COMMON[("Common/<br/>shared building blocks")] -.->|resolved by xmlinc| FLAT
    FLAT["flat XML<br/>compiled, unformatted"] -->|xmlpretty| FINAL(["skin.xml<br/>what enigma2 loads"])
```

## Pages

| Page | Content |
|---|---|
| [Getting started](Getting-Started) | Installation, the `zmlcompile` command and how `.xmlinc` files are generated on demand |
| [ZAML & YAML skin example](Skin-Example) | One complete screen in ZAML and YAML, and the layout graphic generated during compile |
| [Skin design guide](Skin-Design-Guide) | How to structure a screen (frame, header, body, footer), the frame variables, writing a body with `$width`/`$height`, dialogs, the output resolution, checking a layout and changing a skin with the SVG tools |
| [Authoring in YAML](Authoring-in-YAML) | The YAML dialect: tools, mapping from XML, the `<convert>` template notation and formatting conventions |
| [Authoring in ZAML](Authoring-in-ZAML) | The `for` loop, tables, lists, `zml2tablesvg` and the `zmlcompile` command |
| [The XML+ compiler](XML-Plus-Compiler) | `xmlinc`: includes, `$vars`, relative positioning, colors, defaults, formulas and checks |
| [Other tools](Other-Tools) | `xmlscale`, `xmlmerge`, `xmlpretty`, `xmlsplit`, `svgscale`, `svgscaledir` |
