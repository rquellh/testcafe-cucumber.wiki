## Selecting Elements on a page
In order to perform an action (click, hover, type, etc.) on a element on a website we need to first uniquely identify the element. This is where selectors can help us. Follow the example below. (I'm going to use Google Chrome as the browser in my example, but most of the popular modern browsers have these capabilities)

1. Open a browser and navigate to the test website: http://www.globalsqa.com/samplepagetest/ 
2. Let's try and find the unique identifier for the "Name" textbox. We can do this by right clicking inside the textbox and selecting "Inspect". This will pull up [Chrome's DevTools](https://developer.chrome.com/devtools) which allows you to see the code behind the application. 
![devtools](https://image.ibb.co/eSvezS/inspect_devtools.gif)

3. From here we can see that the name field can be identified using the id "g2599-name"
4. Lets create a selector in the automation code by adding the following line
```js
const nameField = Selector('#g2599-name');
```

