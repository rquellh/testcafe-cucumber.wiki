Cucumber and TestCafe both have reporting capabilities. Since we are using Cucumber to "drive" the tests and TestCafe to "execute" the tests, the Cucumber reporting tool will be better suited to handle reporting. 

## Creating a report
Creating a report is really easy in Cucumber. You can create a report with the following command line command.
```console
./node_modules/.bin/cucumber-js.cmd --format json:./reports/report.json
```

or you could use one of the built in scripts in the `package.json` file
```console
test-report
test-chrome-report
test-ie-report
test-edge-report
test-firefox-report
test-opera-report
test-safari-report
```
These commands will create a JSON report. What's really nice is there are a lot of projects that can consume the JSON file and create really nice HTML reports. I've been using [cucumber-html-reporter](https://github.com/gkushang/cucumber-html-reporter) which creates bootstrap styled reports that are really intuitive to use and navigate. 

![cucumber report](https://github.com/gkushang/cucumber-html-reporter/blob/develop/samples/html_report_snapshots/cucumber_report_bootstrap_snapshot.png)

## Taking Screenshots





