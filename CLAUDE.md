# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

A small learning project for Jest basics. There is no build step and no linter configured.

## Commands

```bash
npm install                                  # install dependencies
npm test                                     # run all tests
npm run test-verbose                         # list each test name
npm run testwatch                            # rerun all tests on change
npx jest chunk.test.js                       # run one test file
npx jest -t "String should reverse with"     # run tests whose name matches a pattern
```

## Structure

- Flat layout: each module `<name>.js` sits at the repository root next to its `<name>.test.js`.
- CommonJS (`require` / `module.exports`), with no Babel or Jest config; Jest 30 runs on its defaults.
- `anagram.js`, `chunk.js` and `reversestring.js` each export a single function. `functions.js` exports an object of small functions, each there to demonstrate a Jest matcher or feature in `functions.test.js`, whose comments serve as learning notes (including commented-out setup/teardown hooks).
- `package.json` names `index.js` as `main`, but no such file exists.

## Network-dependent tests

The Promise and async/await tests in `functions.test.js` call `functions.fetchUser()`, which makes a real request to `jsonplaceholder.typicode.com` through axios; nothing is mocked. `fetchUser` catches errors and resolves to the string `"error"`, so a network failure shows up as a failed assertion on `data.name` (received `undefined`) rather than as a request error.
