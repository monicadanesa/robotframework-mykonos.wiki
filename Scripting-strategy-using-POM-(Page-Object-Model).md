![POM](https://i.ibb.co/wWyX0S1/POM.png)

**Definitions:**

Page Object Model is a design pattern to create an Object Repository for UI elements, it is a better approach to maintain the script by creating a separate subclass file which would find the page elements. The class can be reused in all the script using that element.\
If there is a change to the element in the future, we just need to make a change in just 1 class file and not in 10 different scripts. The Code becomes less and optimised because of the reusable page methods in the POM classes.

**The Folders:**

src, is a root of all files for automation.

Main, contains your application code and resource.

Test, hold the functional test for testing.

Commons is to store the common step on the app, it might consist of DQ Query's, ID's of the element, navigation, and header footer

Modules is a collection of the keyword from Pages for one process, for example, login module that consist the step of filling the username, password, press login button and verify its login

Pages is to store all the keyword specific pages on the app. Created  Keyword 

Resources consist of the Setup file, Login Data information and any kind of entry data, there will be a different file on 1 folder for the specific resource.

Logics to store all the looping process and condition.

**Writing Tips:**

All file under Main should start with a lowercase text\
All file under Test should start in Camelcase if it is required\
For the Variable element, locator should be written in lowercase and with an underscore for the text space\
If you want to create a keyword, the body should indent then the title keyword.\
if you using argument in a keyword, you should be using some tabs after using the keyword\

**resource.robot file :**

Add Settings for add library it will be used

Add Variables for add setup apps, testrail  will be used

Add Keywords for add keyword which is will be used in every test case, like Open App, get device dimension, create test rail or other keywords frequently used

**importer.robot file :**
Add Settings for add resources it will be used fit with the path. for example, you can put this : 

