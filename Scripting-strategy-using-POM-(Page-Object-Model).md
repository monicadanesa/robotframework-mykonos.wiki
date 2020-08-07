![POM](https://i.ibb.co/wWyX0S1/POM.png)

**Definitions:**

Page Object Model is a design pattern to create an Object Repository for UI elements, it is a better approach to maintain the script by creating a separate subclass file which would find the page elements. The class can be reused in all the script using that element.\
If there is a change to the element in the future, we just need to make a change in just 1 class file and not in 10 different scripts. The Code becomes less and optimised because of the reusable page methods in the POM classes.

**The Folders:**
1. src, is a root of all files for automation.
2. Main, contains your application code and resource.
3. Test, hold the functional test for testing.
4. Commons is to store the common step on the app, it might consist of DQ Query's, ID's of the element, navigation, and header footer
5. Modules is a collection of the keyword from Pages for one process, for example, login module that consist the step of filling the username, password, press login button and verify its login
6. Pages is to store all the keyword specific pages on the app. Created  Keyword
7. Resources consist of the Setup file, Login Data information and any kind of entry data, there will be a different file on 1 folder for the specific resource.
8. Logics to store all the looping process and condition.

**Writing Tips:**
1. All file under Main should start with a lowercase text.
2. All file under Test should start in Camelcase if it is required.
3. For the Variable element, locator should be written in lowercase and with an underscore for the text space.
4. If you want to create a keyword, the body should indent then the title keyword.
5. if you using argument in a keyword, you should be using some tabs after using the keyword.

**resource.robot file :**
1. Add Settings for add library it will be used.
2. Add Variables for add setup apps, testrail  will be used.
3. Add Keywords for add keyword which is will be used in every test case, like Open App, get device dimension, create test rail or other keywords frequently used.

**importer.robot file :**\
Add Settings for add resources it will be used fit with the path. for example, you can put this : 

> *** Settings ***

> Resource           ../Resources/resource.robot

examplePage.robot file :

Add keywords in example page it will be used in exampleModule or another module needed.\
Example : 
>Tap Mulai Jualan
>>Wait Until Element Is Visible       id=login_button
>>Tap                                 id=login_button

**exampleModule.robot file :**

Add Settings for add resources it will be used fit with the path. If you need keyword from other pages, you should put the other pages in your settings.\ 
Example:
> *** Settings ***

>> Resource      ../../Main/Pages/homePage.robot

>> Resource      ../../Main/Pages/login.robot

Add Keyword from collection pages, not only from 1 page. Example :

> Login With User Online

>> homePage.Assert Login As Agent

>> homePage.Login As Agent Page

>> login.Assert Wording On Top

>> login.Input Username            ${USER.USEREMAIL}

>> login.Input Password            ${USER.USERPASSWORD}

>> login.Tap Mulai Jualan

**credentials.robot file :**
This file only using a variable for test data. The Variable using Key and it will be used by keywords. Example : 

>&{USER}        KEY=user

>...            USERNAME=081219xxxxx

>...            USEREMAIL=user@mailinator.com

>...            USERPASSWORD=blabla

**testCases.robot file :**

This file is a test script to collect the module file and test data file. Example :

>*** Settings ***

>Test Setup               Open Kudo Application

>Test Teardown            Run Keywords Loaded Test Status AND Close Application

>Resource                 ../../Main/Resources/importer.robot

>*** Test Case ***

>FAQ

 >>booting.First Page Loaded

 >>loginModule.Login With User Online

 >>helpModule.Open Help Menu

 >>helpModule.Hubungi Kami

 >>helpModule.Assert Bantuan Page