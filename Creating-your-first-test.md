## Disclaimer 
This documentation is suppose to complement the [TestCafe documention](http://devexpress.github.io/testcafe/documentation/). My additions are to give ideas that were helpful to me when learning TestCafe.

If you already have a good handle on TestCafe and just want to learn about the TestCafe + CucumberJS integration, skip ahead to INSERT URL WHEN COMPLETE

I'll be using [Visual Studio Code](https://code.visualstudio.com/) (VSCode) as my IDE. You can use whatever IDE you want, but I might be using specific features in VSCode that you may or may not have. 

# Creating your first test
If you started with the [Initial Setup wiki](https://github.com/rquellh/testcafe-cucumber/wiki/Initial-Setup) then close that project for now. We'll get back to the project in later lessons.

## Create a new project in VSCode
1. Clicking on the Explorer icon
2. Click the "Open Folder" button
3. Navigate to the directory where you want your new project 
4. Right click and create a new folder called "testcafe-tutorial"
5. Click "Select Folder"
6. Create a new file and call it "simple-test.js"

![new_project](https://image.ibb.co/cM5PTc/new_project.gif)

## Install TestCafe in the new project (locally)
1. Create a new file called package.json. This will contain information about your project that npm can use.
2. Add the following information into the JSON file. You might want to change the author and TestCafe version to the latest.
```json
{
  "name": "testcafe-tutorial",
  "version": "1.0.0",
  "description": "Tutorial of TestCafe",
  "author": "Ryan Quellhorst",
  "dependencies": {
    "testcafe": "^0.19.2"
  }
}
```
3. Open the terminal by using the shortcut (Ctrl + ~) or you can open the terminal by going to View -> Integrated Terminal
4. In the terminal, type `npm install` and click Enter. This will install a local version of TestCafe and create a package-lock.json file and a node_modules folder will all of the TestCafe dependencies. 

## Creating your first test
1. In the simple-test.js file do the following steps.
2. Lets first import the selector module that we'll be using later by typing 
```js
const {Selector} = require('testcafe')
```
3. In TestCafe, tests are organized into fixtures, so a fixture needs to be called before the first test. Add the following line. Note the punctuation marks around the fixture name are backticks (`) and not apostrophes ('). 
```js
fixture `First Test`
``` 
4. Next we need to create the test function where are the steps of our test will be executed. Add the following line.

```js
test('First test - Visit Website', async function(t){
    // Test steps
});
```

5. Lets add a step to our test. This step will navigate to the page we'll use for upcoming exercises. Amend the test function to the following. 

```js
test('First test - Visit Website', async function(t){
    await t.navigateTo(http://www.globalsqa.com/samplepagetest/)
});
```

If you followed the last steps correctly the entire file should look like this

```js
const {Selector} = require('testcafe')

fixture `First Test`

test('First test - Visit Website', async function(t){
    await t.navigateTo('http://www.globalsqa.com/samplepagetest/')
});
```

## Running your first test
1. Open the terminal if not already open.
2. Type `testcafe chrome simple-test.js`
3. Press Enter
4. You should see the chrome browser pop up and navigate to the site

Note: You can change the browser that TestCafe uses; [click here](http://devexpress.github.io/testcafe/documentation/using-testcafe/common-concepts/browsers/browser-support.html#locally-installed-browsers) for more information.

![first-test-run](https://image.ibb.co/bDTNjS/first_test_run.gif)

http://www.globalsqa.com/angularJs-protractor/Multiform/#/form/profile

http://www.globalsqa.com/samplepagetest/