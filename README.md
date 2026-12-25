# 2027-website

Website for Ruby Unconf 2027, https://2027.rubyunconf.eu

Plain HTML and CSS without a build step. Open `index.html` in a browser to see your changes.

## Development workflow

- Create a branch for your changes.
- Create a pull request and assign reviewers. Use a draft PR when you want early feedback.
- Squash your PR when it is approved and there are no open discussions.

## Linting

[Biome](https://biomejs.dev) checks the HTML and CSS. It needs Node.js.

```sh
npm install
npm run lint
```

## Assets

- SVG minimizer: https://svgomg.net
- PNG minimizer: https://tinypng.com
- Font: [Mona Sans](https://github.com/github/mona-sans), SIL Open Font License 1.1
