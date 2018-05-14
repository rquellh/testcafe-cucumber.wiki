## Intro
Let's start by opening the [testcafe-cucumber repo](https://github.com/rquellh/testcafe-cucumber) in VSCode. If you are lost please refer to the [intro](https://github.com/rquellh/testcafe-cucumber/wiki/Initial-Setup#download-the-repo).

Now that the repo is open let's run the cucumber files that are in there as an example. Type `npm run test` into the command line. Four tests will be run and three will pass and one will fail. You'll also see what step in Cucumber failed and TestCafe will show where in the code the failure occurred. The following pages will help you become familiar with what's going on. 

## A fresh new file
Lets take out the current tests from the project. 
1. Expand the `features` folder and remove the `github.feature` and `google.feature` files. 
2. Expand the `step_definitions` folder and remove the `github.js` and `google.js` files.
3. Expand the `support` folder and expand the `pages` folder and remove the `github-page.js` file
4. The folder structure should look like the following

![folder structure](https://image.ibb.co/cPVrOy/2018_05_14_08_53_03_gitignore_testcafe_cucumber_wiki_Visual_Studio_Code.png)

