![POM](https://i.ibb.co/wWyX0S1/POM.png)

**Definitions:**

Page Object Model is a design pattern to create an Object Repository for UI elements, it is a better approach to maintain the script by creating a separate subclass file which would find the page elements. The class can be reused in all the script using that element.\
If there is a change to the element in the future, we just need to make a change in just 1 class file and not in 10 different scripts. The Code becomes less and optimised because of the reusable page methods in the POM classes.

**The Folders:**
1. src, is a root of all files for automation.\
2. Main, contains your application code and resource.\
3. Test, hold the functional test for testing.\
4. Commons is to store the common step on the app, it might consist of DQ Query's, ID's of the element, navigation, and header footer\
5. Modules is a collection of the keyword from Pages for one process, for example, login module that consist the step of filling the username, password, press login button and verify its login\
6. Pages is to store all the keyword specific pages on the app. Created  Keyword\
7. Resources consist of the Setup file, Login Data information and any kind of entry data, there will be a different file on 1 folder for the specific resource.\
8. Logics to store all the looping process and condition.

**Writing Tips:**
1. All file under Main should start with a lowercase text\
2. All file under Test should start in Camelcase if it is required\
3. For the Variable element, locator should be written in lowercase and with an underscore for the text space\
4. If you want to create a keyword, the body should indent then the title keyword.\
5. if you using argument in a keyword, you should be using some tabs after using the keyword\

**resource.robot file :**
1. Add Settings for add library it will be used\
2. Add Variables for add setup apps, testrail  will be used\
3. Add Keywords for add keyword which is will be used in every test case, like Open App, get device dimension, create test rail or other keywords frequently used.

**importer.robot file :**\
Add Settings for add resources it will be used fit with the path. for example, you can put this : 

> *** Settings ***

> Resource           ../Resources/resource.robot
