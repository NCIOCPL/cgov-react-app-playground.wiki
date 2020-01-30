
# FEATURE FILE SYNTAX EXAMPLES

**Feature:** some feature description to test

**Background:**
**Given** user is on page
* contains any setup required for execution of scenarios
* feature file can only have ONE background
* background will be executed before each scenario, but after Before(()=>{some code});

## Below is example of steps Keywords

**Scenario**: description of some action

**When** user clicks on search button

**Then** search is executed

**And** something else

**But** something else


## Below is example of passing a parameter to the test

**Scenario**: description of some action

**When** user clicks on search button

**Then** search is executed

**And** "results" are displayed

* "results" is a string parameter that will be passed to the step definition

## Below is an example of running the same test against multiple sets of data**

_it is using keywords 'Scenario Outline' and 'Examples' table with columns separated with pipes_

**Scenario Outline**: description of some action

**When** user clicks on search button

**Then** <"result"> is displayed and value is <"values">

**Examples:**

|result|value|

|cancer|metastatic|



## NOTES

* CYPRESS/INTEGRATION/COMMON/index.js contains all common (shared) step definitions across all feature files

* **Before(()=>{});** implemented in stepDefinition(home.js) will be executed before **Background**:

* **beforeEach(()=>{};** before each scenario, and before background

* Atom editor has a plugin 'Step definition generator' which will generate folder, something.js file and implement all the steps from specified Feature.feature

* VSCode has an extension 'Gherkin step autocomplete' that will suggest all existing steps for your Feature.feature file - just start typing Then, And, When and it will prompt what has already been declared in existing files
* adding the following line` /// <reference types="Cypress" />` in your .js file will enable cypress code intelliSense feature in VSCode 
* cypress.json can contain certain properties, ex.:
`"env": {
  "baseUrl" : "http://localhost:3000/"
  }` which can be retrieved by calling it `Cypress.env('baseUrl')`
