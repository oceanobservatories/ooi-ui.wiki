<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Jest | Painless Javascript Testing](#jest-|-painless-javascript-unit-testing)
- [Instulation](#instulation)
- [Setup](#setup)
- [Execution](#execution)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Jest
Painless JavaScript Unit Testing built on top of the Jasmine test framework. 

* Familiar Approach: Built on top of the Jasmine test framework, using familiar expect(value).toBe(other) assertions

* Mock by Default: Automatically mocks CommonJS modules returned by require(), making most existing code testable

* Short Feedback Loop: DOM APIs are mocked and tests run in parallel via a small node.js command line utility

## Instulation
>**Note:** You will use [npm](https://www.npmjs.com/) to install Jest. If you don't have npm you can get it by installing [node.js](http://nodejs.org/download/) which includes npm.

To install Jest:   
1. Run 
`$ npm install jest-cli --save-dev`   
2. Add the following to the `package.json` file.
```javascript
{
 ...
 "scripts": {
   "test": "jest"
 }
 ...
}
```

## Setup
1. Create a directory `__tests__/`.
  * This is where you will keep your individual tests.

## Execution   
1. Run `npm test`
  * You should see a result similar to this:   
  `[PASS] __tests__/name-of-your-test.js (0.015s)`

## Resources
* [https://facebook.github.io/jest/](https://facebook.github.io/jest/) Jest website
* [http://facebook.github.io/react/docs/test-utils.html](http://facebook.github.io/react/docs/test-utils.html) Test Utilities explained
* [https://github.com/securingsincity/react-jest-example](https://github.com/securingsincity/react-jest-example) A React/Jest examples.
* [http://jasmine.github.io/](http://jasmine.github.io/) Jasmine website.