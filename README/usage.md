Import the module in the configuration of the site or module:

```yaml
module:
  imports:
    - path: github.com/faetools/module-katex
```

Then write formulas with the `tex` shortcode:

```go-html-template
We can write {{< tex inline=true >}}e=mc^2{{< /tex >}} in the text, or on its own:

{{< tex >}}e=mc^2{{< /tex >}}
```

Write `\lt` instead of `<` in a formula, which the browser would take for the start of a tag.

Each page needs the script and the style of [module-css-bundler](https://github.com/faetools/module-css-bundler) in its head:

```go-html-template
{{ partial "inject/tex" . }}
{{ partial "head/css" . }}
```
