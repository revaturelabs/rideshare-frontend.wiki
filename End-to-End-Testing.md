The protractor tests are in the e2e/test folder.

Run "**npm install -g protractor**" to install protractor.

Update the Selenium Server:

**webdriver-manager update**

Start the Selenium Server using: 

**webdriver-manager start**

The command to run the tests  is: 

**protractor e2eTestsConf.js**

In case of issues, you can get some information running:

**webdriver-manager status**

When running the tests on the front-end, make sure the service is running on the back-end.