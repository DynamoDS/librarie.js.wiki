!Welcome to the librarie.js wiki!
# Setup Testframework for Library.js
Jest is a testframeowrk for writing UI unit tests for React applications.

## Set up
Installing all dependencies

    $ npm install
    $ npm install --save-dev jest babel-jest react-addons-test-utils

## Configuration to package.json
- Uninstall types@mocha if its already installed in your local directory
- Configure command for running tests by adding following lines to package.json 
    `"scripts": {
    "testjest": "jest"
    }`
  This script will be called when command run "testjest" is called
## Additional configurations to use babel 
  - Create a config file “.babelrc”.
 ` $ npm install echo '{ "presets": ["es2015"] }' > .babelrc `
 Babel is used for translating the typescript to es2015 from es2016 at compile time.
## Configuration to support typescript
- Install npm install --save-dev ts-jest @types/jest
- Add following lines to package.json to support typescript which is used in the project extensively.
  ```
  "jest": {
     "transform": {
       ".(ts|tsx)": "<rootDir>/node_modules/ts-jest/preprocessor.js"
    },
     "testRegex": "(/__tests__/.*|\\.(test|spec))\\.(ts|tsx|js)$",
     "moduleFileExtensions": [
       "ts",
       "tsx",
       "js",
       "json"

   ```
## Filter for the types of files that will be excluded by testrunner
- Add the following lines to pacakge.json 
   ```
    "moduleNameMapper": {
       "\\.(jpg|jpeg|png|gif|eot|otf|webp|svg|ttf|woff|woff2|mp4|webm|wav|mp3|m4a|aac|oga)$": "<rootDir>/__mocks__/fileMock.ts",
       "\\.(css|less)$": "<rootDir>/__mocks__/styleMock.ts"
     }
   ```
## Run Tests
- Run UI test

    `$ npm run testjest`

    Test file is at folder `./__test__/`

   ![ (https://github.com/monikaprabhu/librarie.js/blob/4eb275717309d07e17504f0f146a0630ab56d862/docs/wikifortest/testreport.png)

## Libraries for testing
- Chai, Enzyme are some of the assertion libraries useful for react testing.

## Structure of Jest test has following sections :
- Create a component from libraryUI. The following example is for item “LibraryItem”

### Step 1 - Import libraries required for creating libraryItem
- Import UI components 
    ```typescript
    import * as LibraryEntryPoint from '../src/entry-point';
    import { LibraryContainer }  from '../src/components/LibraryContainer';
    import { LibraryItem } from '../src/components/LibraryItem';
    import { ItemData } from "../src/LibraryUtilities";
    ```

### Step 2 - Definition of test
- An example test looks like following 

    ```typescript
    describe("sample test", function () {
        it("should add two numbers", function () {
        expect(1 + 2).to.equal(3);
    });
    });
    ```

    - Define a test suite by keyword “describe”.
    - Define a test  “it”.
    - Define data for each test by “beforeEach” 
    - Verify results by  “expect”  

### Step 3 - Populate the item 
-  Create data for the component  

    ```typescript  
    let data = new ItemData("");
    data.text = "TestItem";
    data.itemType = "none";
    ```
### Step 4 - Render the component for querrying 
-  Render the component using “enzyme” function "mount" as we want to test the nested items

    ```typescript  
    let libraryItem = mount(<LibraryItem libraryContainer={libContainer} data={data} />);
    ```
    Enzyme API focusses on rendering the react component and retrieving specific nodes from the rendered tree. 
    There are many ways to render a component.

    shallow: renders only the component under test. Dependent components
    are not rendered.
    mount: mounts the full component in JSDOM.

### Step 5 - Verify results 
- Using asserting for attributes
   
    ```typescript
    expect(libraryItem).to.have.lengthOf(1);
    ```
- Verify "Props" to test for attributes 
   
    ```typescript
    expect(libraryItem.props().data.text).to.equal("TestItem");
    ```
- Verify "State" for testing events
   
    ```typescript
    header.simulate('click'); // enzyme function to simulate mouse click
    expect(libraryItem.state('expanded')).to.be.true; // verify the state is changed
    ```
Example test is found at -https://github.com/DynamoDS/librarie.js/pull/62 

## Setup and create coverage report :
- Coverage:

Add configuration to Package.json:

    ```
    "scripts": {
    "testcover": "jest --coverage"
    }
    ```
   ` $“npm run testcover” `

Sample Coverage report
![](https://github.com/monikaprabhu/librarie.js/blob/4eb275717309d07e17504f0f146a0630ab56d862/docs/wikifortest/coveragereport.png)