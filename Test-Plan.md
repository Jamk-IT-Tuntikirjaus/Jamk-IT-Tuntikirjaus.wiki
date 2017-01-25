#Test plan

author : Simo Samuli Salonen

Is good to think always testing or under mind from start of project. In beginning there is no hurry maybe. Bugs should be fixed in places, which are unsure, place is complicated or state is suspicious. Of course, you can use "Testlink"-program if you know how to use it. Before Christmas there may we explore automated testing, but I am not sure about that. Right now there is no automated testing.

Founding errors may indeed be hard, even you restrict problem to parts. It is not good if you find hole in your program, when it is almost ready to go. Sometimes you just do not find problem in beginning.

When you are programming it is useful you do some reasonable tests, if there is errors or there is coming errors. For testing programs, there is many several tools for example in visual studio unit testing. It is recommended to use as many as possible testing tools. Some testing tools are free, but some pays. It is like a jungle of testing tools. There are also companies, which test programs. In Visual Studio there is free program called Nunit, which you can download from package manager. It should be similar to Visual Studios own unit testing.

Testing is profession. Some functions can be tested by all values. That is called dynamic testing and it is executed for example when program seems to be finished. In testing you should test most important part first. If code won’t start working, you should not give up, because you should get help from somebody. The question as a matter of fact is, that is whole plan even possible. In testing you will find, which systems works instead that it works in every system. When program is moved to different hardware, there may be mistakes. Some problems come from humans instead from code or computers. Also other programs or operating systems may be incompatible with your program. This happen for example is some part of those have new version.

Alpha testing is first testing. In beta testing program will be released to restricted group or everyone and it do not contain many bugs. Feedback from customers is noticed and there should be as many as possible users.

#Testing ways

In black box model testing, black box means, that you do not know what it contains, but you can give values to it and get values from it. White box means that all you know content and you can access it. Grey box is more or less between white and black. In that you can access partially, but testing happens in black box level.

Integration testing means, that you test functionality between parts.

In regression testing some part of program may change and you should do same tests again and also new tests. Then you see, that is problem solved.

In acceptance testing you give work to customer and bills can were payed.

In non-functional testing you measure for example performance, stress ability, ergonomics of user interface (comfort, easiness) and security. International testing test functionality in foreign countries and local testing in home country.

In destructive testing you try to crash program or find out, how program stands stress using.

#Parts of testing

In requirements analysis tester together programmer checks parts, which will be tested. Testing plan is needed if there is much test material. You must choose testing tools. Tester run tests and report errors to programmer. In report there is produced charts and that can program be published. Testing result are usually looked with customer and then they find what to do errors and when.
 
#Tuntikirjaus - Aikavelhot Hour entry - Time Wizards

First we should test primitive code, but you can also have imagination and forecast future. The most important thing could be teacher’s user name and password and authentication. You can also start test visual interface and of course actual code, same time when programming work starts. Every group member could take part in own or others part testing, but there can also be specific testing person. When there are many testers, bugs will be found better, because people have different views. Other way tester can be experienced for example from testers own code or find more and different kind of bugs than others.

In program you should for example check is hours be added in positive integers or natural numbers and that there are no letters in that. Most important tested is of course information security. Other way is good that user interface and code is intact. Object-oriented programming principles are very good and recommend to use if possible. Databases should be accurate and it is useful check xml, json, binary, MySql and sql for example every day, although they are in server. Password should not be published in project. Testing and planning is imagining past, this time and future. All test should also be recorded.

We should test that is code timed right and how it works in smartphone. Every button should do what is need and do not mistakes. If we need to write or read text, it must be in right format and if is not, function should be prevented.

Navigation between views, screens and pages should be checked.

Teacher names should be listed properly and everybody of them should see only their own places.

We should check performance and fitness in smartphones. Security test is also important.

Also customer, in this case teacher can take part to testing.

# Karma and Jasmine

With Angular 2 there comes Karma testing framework and Jasmine, which test JavaScript. They work well together. There is also Mocha, QUnit, TravisCi and CircleCi, but we maybe don't use them in this project.

# Robot Framework and Selenium

These top level tests in end of the project may be heavy, but really useful. They are first heavy to learn how to use, but when you learn them, they can test much more than human can test. That is because they are automated. You must remember you can test much, but you can't test everything.

Sources

Wikiapedia : Ohjelmiston testaaminen