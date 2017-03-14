Documentation is meant to be read by other designers in your team, developers and product managers. It is the place where you describe the design decisions and considerations, the edge cases and the API of the block. The place for documentation is an `.md` file in the directory of a block.

This file is written in [Markdown](https://daringfireball.net/projects/markdown/syntax), a simple syntax for writing formatted documents. It also supports [Github Flavored Markdown](https://help.github.com/categories/writing-on-github/) and some custom additions outlined below.

## Setting Up

```markdown
---
imports:
    - hotels.location: next
    - hotels.thumb
    - hotels.snippet: 2015-12-25
date: 2016-02-13
---
```

This text in the beginning of the file describes the blocks required to render it. It is in the same YAML format used in the *page settings*.

## Code Examples

To show examples, wrap them in `{{#example}}{{/example}}`.

    {{#example}}
    <Browser>
        <head>
            <Tabs>
                <tab State="active">Yandex</tab>
                <tab State="release">Lenta.ru</tab>
                <newtab/>
            </Tabs>
            <Addressbar>https://yandex.ru</Addressbar>
        </head>
        <content>
            <Webview State="active" url="https://yandex.ru"/>
            <Webview State="release" url="http://lenta.ru"/>
        </content>
    </Browser>
    {{/example}}

Examples may have parameters set:

```
{{#example preset="iphone6" transparent=true height=300}}
...
{{/example}}
```

Possible parameters:

- `preset` — width and height preset. The supported values are `iphone5`, `iphone` (same as `iphone5` for now), `iphone6`, `nexus5`.

- `width` — width.

- `height` — height.

- `src` — path to the example if you want to paste it from a file.

- `platform` — a fixed platform which will not changed when the doc platform is changed.

- `transparent` — make the background checkered. May be `true` or `false`.

## Cross-Platform Blocks

Sometimes certain block functions don't make sense on certain platforms. You can mark parts of text which you want to be visible only on these platforms. Wrap them in `{{#platform 'foo'}}...{{/platform}}`:

```markdown
{{#platform "desktop" "tablet"}}
You can see this only on desktop and tablets.
{{/platform}}
```

Or vice versa, with `platformNot`:

```markdown
{{#platformNot "mobile"}}
You can not see this on anything other than mobile.
{{/platformNot}}
```

You can list any number of platforms, separated by spaces. Every platform name must be in quotes.