
## Code Syntax Checking
Sinopia BFE uses [ESLint][ESLINT] for checking the "correctness" of the Javascript and Node.js codebase. 

#### ESLint Plugins
*  Support for [Jest][JEST] - https://www.npmjs.com/package/eslint-plugin-jest
*  [Node.js][NODE] specific syntax - https://www.npmjs.com/package/eslint-plugin-node
*  Security - https://www.npmjs.com/package/eslint-plugin-security

## Running
Use `grunt test` to run [ESLint][ESLINT] on current source code in th `src/` directory.

[ESLINT]: https://eslint.org/
[JEST]: https://jestjs.io/
[NODE]: https://nodejs.org/en/