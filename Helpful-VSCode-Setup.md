If you aren't using Visual Studio Code (VSCode) you can skip this page.

## Debug Setup
1. If you don't already have a `.vscode` folder in your root directory then create one
2. Create a file called `launch.json` 
3. Copy and paste the following code into the file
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
4. Verify that you have the following line in the `scripts` section of the `package.json` file. If not then add it.

```js
  "scripts": {
    "debug": "node --inspect=1337 --debug-brk --nolazy node_modules/cucumber/bin/cucumber-js --tags @debug --format json:./reports/report.json",
}
```

## Setting up Cucumber Language Support

