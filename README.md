# jest-testing-basics

A small learning project for the basics of testing JavaScript with [Jest](https://jestjs.io/). It contains a few simple functions, each with tests that demonstrate how Jest works.

## Technologies

- [Node.js](https://nodejs.org/) with CommonJS modules
- [Jest](https://jestjs.io/) 30 as the test runner and assertion library
- [axios](https://axios-http.com/) 1.x for the HTTP request in the asynchronous tests
- [`@types/jest`](https://www.npmjs.com/package/@types/jest) 30 for editor completion, enabled in `jsconfig.json`

## Requirements

- Node.js `^18.14.0 || ^20.0.0 || ^22.0.0 || >=24.0.0` (the range Jest 30 supports; this project has been tested on 24.22.0)
- npm

## Getting started

```bash
git clone https://github.com/KariNarhi/jest-testing-basics.git
cd jest-testing-basics
npm install
```

## Running tests

| Command                      | What it does                              |
| ---------------------------- | ----------------------------------------- |
| `npm test`                   | Run all tests                             |
| `npm run test-verbose`       | Run all tests and list each test by name  |
| `npm run testwatch`          | Rerun all tests when files change         |
| `npx jest chunk.test.js`     | Run a single test file                    |
| `npx jest -t "should exist"` | Run the tests whose names match a pattern |

## What is covered

| Source             | Tests                   | Topics                                                          |
| ------------------ | ----------------------- | --------------------------------------------------------------- |
| `anagram.js`       | `anagram.test.js`       | Checking for anagrams; `toBeTruthy`, `toBeFalsy`                |
| `chunk.js`         | `chunk.test.js`         | Splitting an array into chunks; `toBeDefined`, `toEqual`        |
| `reversestring.js` | `reversestring.test.js` | Reversing a string into lowercase                               |
| `functions.js`     | `functions.test.js`     | Common matchers, `describe` blocks, `beforeEach`, async testing |

`functions.test.js` is the broadest example. It covers:

- Matchers such as `toBe`, `not`, `toBeNull`, `toBeFalsy`, `toEqual`, `toBeLessThanOrEqual`, `toMatch` and `toContain`
- Grouping tests with `describe`
- Setup and teardown hooks (`beforeEach` in use; `afterEach`, `beforeAll` and `afterAll` as commented-out examples)
- Testing asynchronous code with promises and with `async`/`await`, using `expect.assertions`

## Network access

Two tests in `functions.test.js` fetch a user from [JSONPlaceholder](https://jsonplaceholder.typicode.com/). The request is not mocked, so these tests fail without a network connection.

## License

[MIT](LICENSE) © 2020 Kari Närhi
