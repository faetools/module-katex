# Roadmap

Work not yet done in this module.

- **Load KaTeX through the bundlers.** `inject/tex` loads its scripts by itself.
  [module-js-bundler](https://github.com/faetools/module-js-bundler) could do
  it, as module-css-bundler does for the style, and the partial could go.
- **Allow `<` in a formula.** `tex` writes the formula as it is, so the browser
  takes `a<b` for the start of a tag.
