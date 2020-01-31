## Our Standards

### Tests
1. Tests for a module/component shall be placed in a `__tests__` folder where that component is located.
   1. The test scripts shall be named `<module/component>.test.js`.
   1. If the module exports multiple functions, then it is best break up the tests into files named `<module/component>.<function>.test.js`. The key thing is to ensure the test file is not thousands of lines and hard to determine what tests exist. (Remember, you have positive and negative tests, and usually multiple permutations...) 