!Welcome to the librarie.js wiki!

# Setup Test framework for librarie.js
Jest is a test framework for writing UI unit tests for React applications.
Chai, Enzyme are some of the assertion libraries useful for react testing.

## Set up
Installing all dependencies
   ...*$ npm install
   ...*$ npm install --save-dev jest babel-jest react-addons-test-utils...
   ...*To support typescript...
   ...*$npm install --save-dev ts-jest @types/jest...

## Run 

`$ npm test jest`

Test file is at folder `./__test__/`
Test report 

## Libraries for testing
Chai, Enzyme are some of the assertion libraries useful for react testing.

## Jest test structure:

### An example test

Steps:
   1) Define a test suite by keyword “describe”.
   2) Define a test  “it”. 
   3) Verify results by  using “expect”.
 
```typescript
describe("sample test", function () {
  it("should add two numbers", function () {
    expect(1 + 2).to.equal(3);
  });
});
```

## Test with Jest + Enzyme

Enzyme API focusses on rendering the react component and retrieving specific nodes from the rendered tree. There are many ways to render a component.

### UI test with shallow
   
   Shallow: Renders only the component under test. Dependent components
   are not rendered. So very useful in writing unit tests.
     
```typescript
it("should create a LibraryContainer", function () { 
let libContainer = shallow(
      libController.createLibraryContainer(layoutSpecsJson, loadedTypesJson)
    );
expect(libContainer.find('SearchView')).to.have.lengthOf(1);
let libraryItem = libContainer.find('LibraryItem');
expect(libraryItem).to.have.lengthOf(1); } 
```

### UI test with mount
          
Render the component using “enzyme” function "mount" as we want to test the nested items. Example test to verify the mouse event expands the library item. 

Steps:
    1)   Create libraryItem for unit test.
    2)	 Mouse is implemented on header which is child item of libraryItem.
    3)	 Access child item to simulate the mouse click using enzyme function simulate.
    4)	 Verify "Props" to test for attributes. 
    5)	 Verify "State" for testing events.

```typescript
          it("should create a LibraryContainer", function () {
          let libContainer = libController.createLibraryContainer(layoutSpecsJson, loadedTypesJson);

          let libraryItem = mount(<LibraryItem libraryContainer={libContainer} data={data} />); 

          expect(libraryItem.props().data.showHeader).to.be.true;
          expect(libraryItem.props().data.childItems[0].text).to.equal("Child0"); 

          let header = libraryItem.find(('div.LibraryItemHeader')).at(0);
          expect(header).to.have.lengthOf(1);             // verify that there is a header

          header.simulate('click');            // enzyme function to simulate mouse click
          expect(libraryItem.state('expanded')).to.be.true; }
```
## Create coverage report :

Run Coverage
  ` $“npm run testcover” `

Sample Coverage report looks like