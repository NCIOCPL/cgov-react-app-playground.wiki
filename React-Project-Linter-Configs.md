We use the following ESLint plugins & rules for our React projects and most of the rules for normal JS projects.

## Plugins with recommended rules
Most of the links go to a web page with some sort of table that lists which rules come in the recommended set.
* [eslint:recommended](https://eslint.org/docs/rules/) - These provide basic Javascript best practices.
* [plugin:react/recommended](https://github.com/yannickcr/eslint-plugin-react#list-of-supported-rules) - Provides React best practices
  * Disables:
    * `react/display-name` - it becomes cumbersome to handle functions like `const a = (something) => (other) => { do(something, other)}` since this rule requires the anonymous function `(other)` to have a name.
* [plugin:react-hooks/recommended](https://www.npmjs.com/package/eslint-plugin-react-hooks) - This plugin enforces the [Rules of Hooks](https://reactjs.org/docs/hooks-rules.html). The project page does not actually cover what comes with recommended. (Technically I think there are only 2 rules)
  * Disables:
    * `react-hooks/exhaustive-deps` - this would require us to name all vars used in our useEffect hooks.
* [plugin:jsx-a11y/recommended](https://github.com/jsx-eslint/eslint-plugin-jsx-a11y#rule-strictness-in-different-modes) - This plugin enforces accessibility for JSX elements.
* [plugin:jest/recommended](https://github.com/jest-community/eslint-plugin-jest#rules) - This plugin enforces Jest testing best practices.
  * Additional Rules:
    * [consistent-test-it](https://github.com/jest-community/eslint-plugin-jest/blob/main/docs/rules/consistent-test-it.md) - Require tests to use `it`. Setting `["error", {"fn": "it"}]`
    * [no-if](https://github.com/jest-community/eslint-plugin-jest/blob/main/docs/rules/no-if.md)
    * [no-test-return-statement](https://github.com/jest-community/eslint-plugin-jest/blob/HEAD/docs/rules/no-test-return-statement.md)
    * [require-to-throw-message](https://github.com/jest-community/eslint-plugin-jest/blob/HEAD/docs/rules/require-to-throw-message.md)
    * [require-top-level-describe](https://github.com/jest-community/eslint-plugin-jest/blob/HEAD/docs/rules/require-top-level-describe.md)
* [plugin:jest/style](https://github.com/jest-community/eslint-plugin-jest#rules) - Jest style rules. (These are all the items marked as "style" on the documentation page.)
* [plugin:testing-library/react](https://github.com/testing-library/eslint-plugin-testing-library#supported-rules) - These are the React Testing-Library recommended rules. On the documentation page look for React under the configurations column to see what is enabled by that config. (They don't have a "recommended" since they have recommendations for each framework)
  * Additional Rules:
    * [no-await-sync-events](https://github.com/testing-library/eslint-plugin-testing-library/blob/main/docs/rules/no-await-sync-events.md)
    * [no-manual-cleanup](https://github.com/testing-library/eslint-plugin-testing-library/blob/main/docs/rules/no-manual-cleanup.md)
    * [no-render-in-setup](https://github.com/testing-library/eslint-plugin-testing-library/blob/main/docs/rules/no-render-in-setup.md)
    * [prefer-explicit-assert](https://github.com/testing-library/eslint-plugin-testing-library/blob/main/docs/rules/prefer-explicit-assert.md)
    * [prefer-wait-for](https://github.com/testing-library/eslint-plugin-testing-library/blob/main/docs/rules/prefer-wait-for.md)
* [plugin:prettier/recommended](https://github.com/prettier/eslint-plugin-prettier#recommended-configuration) - So this rule *MUST* come last. This uses your prettier config to check the code, also it disables some rules from other plugins that would be a conflict or a duplication.
