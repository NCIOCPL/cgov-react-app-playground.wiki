## Our Standards

### Tests
1. Tests for a module/component shall be placed in a `__tests__` folder where that component is located.
   1. The test scripts shall be named `<module/component>.test.js`.
   1. If the module exports multiple functions, then it is best break up the tests into files named `<module/component>.<function>.test.js`. The key thing is to ensure the test file is not thousands of lines and hard to determine what tests exist. (Remember, you have positive and negative tests, and usually multiple permutations...) 

When testing react components be sure to avoid common React Testing Library mistakes - https://kentcdodds.com/blog/common-mistakes-with-react-testing-library.

### Source Control
#### Commits
1. There should only be 1 github issue per commit. And unless extreme circumstances, 1 commit per github issue.
2. The commit message should begin with the number, and contain a short message for the first line. (e.g `(#33) Fixing Chicken Problems`). The following lines should have enough detail that you can easily see in the history why something might have changed, but no so much that it is a book.

#### Pull Requests
**FROM A FORK** 
(e.g. a pr by an individual to a feature branch, develop, release, etc)
1. Pull requests FROM A FORK should contain only 1 github issue, unless you have some issues that are closely related. (This means, based on our commit rules, a pull request should ideally be 1 commit.)
2. The Pull request message body should list the issues it closes, as well as information about what the commit fixes
3. The Pull request title should list the issue number it is closing, along with a short descriptive text
   * If you follow the 1 commit/1 PR practice, Github rewards you with automatically populating the title and body as defined here. You only need to add the closes statement. 
4. Pull requests FROM A FORK should use the "[Rebase and Merge](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-request-merges#rebase-and-merge-your-pull-request-commits)" option in Github. This does not leave dirty commit messages all over the place.


**FROM ANOTHER BRANCH**
(e.g. release/v1.1.1 -> master)
This should not be done via Github. 


### React Best Practices
> Should I useEffect or useCallback?
```
- If it involves updating something NOT requiring of user interaction: useEffect
- If it involves updating something because of user interaction: useCallback
```

> Should I useState or useReducer?

[https://kentcdodds.com/blog/should-i-usestate-or-usereducer](https://kentcdodds.com/blog/should-i-usestate-or-usereducer)

```
TLDR:
- When it's just an independent element of state you're managing: useState
- When one element of your state relies on the value of another element of your state in order to update: useReducer
```

* Functions, Components and Functional Components should only do one thing.  If you don't understand what it is doing, it is too complex and will be impossible to write tests for anyway.

[React Project Linter Configs](react-project-linter-configs) - These apply to many of our JS apps as well.


## Using @nciocpl scoped packages

For projects using packages from the NCIDS or any other projects using the @nciocpl organizational namespace, configure the organization by adding the following to your `.npmrc` file:
```
@nciocpl:registry=https://npm.pkg.github.com
```

