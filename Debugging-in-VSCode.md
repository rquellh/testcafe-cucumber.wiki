My editor of choice is VSCode for being lighter than a traditional IDE but a little more than a text editor. It can be frustrating setting up the debugger, hopefully the 

## Setting up the launch.json file
1. If you don't already have this, create a folder in the root directory called `.vscode`
2. Create a file under the `.vscode` folder called `launch.json`

![.vscode launch](https://image.ibb.co/cm4FQo/2018_05_18_14_59_28_launch_json_testcafe_cucumber_wiki_Visual_Studio_Code.png)

3. Copy and paste the following code into the `launch.json` file

```js
{
    // Use IntelliSense to learn about possible Node.js debug attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "type": "node",
            "request": "launch",
            "name": "Debug",
            "runtimeExecutable": "npm.cmd",
            "cwd": "${workspaceRoot}",
            "env":{
               "NODE_PATH": "${workspaceRoot}/node_modules"
            },
            "runtimeArgs": [
                "run-script", "debug"
            ],
            "port": 1337
        }
    ]
} 
```

## Setting up the package.json script
You probably already have this script in the `package.json` file but let's make sure

1. Open the `package.json` file in the root directory
2. Under `"scripts"` make sure you have the following code for `"debug"`
```json
"scripts": {
  "debug": "node --inspect=1337 --debug-brk --nolazy node_modules/cucumber/bin/cucumber-js --tags @debug --format json:./reports/report.json"
}
```
