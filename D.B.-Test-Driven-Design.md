# Daniel Bullimore's Test Driven Design Method

## Introduction
This document describes how to use my agile development method D.B.TDD, or Daniel Bullimore's Test Driven Design. D.B.TDD is a combination of F.D.D and T.D.D. Features are planned in more detail closer to their development time and developed in an ordered and prioritized way.
A features failed code shouldn't be deleted until all tests are passed, make a copy then comment out the old code or rename the file. 

## 1. Feature List
Make a list of all the things the software must be programmed to perform. Put the list into a table so each feature has a name and description. Insure the description states what the feature preforms and what objects the user interacts with to trigger a feature or process. Also mention any features that interact with each other and how the interaction will be perceived by users. Detail is good here. Prioritize the list, prioritized by most required first and lest required last. Feature dependencies also need consideration when prioritizing a feature list. 


## 2. Testing Plan
Design a test for each feature that will prove the feature is operating correctly and conforms to all requirements. Either manual and or programmatic test can be used.

## 3. Results Register
Make a table document for each feature to record the test results in. Record the test results for each test conducted

## 4. Prototyping
Build the GUI showing all the objects mentioned in your feature list


## 5. Method
Select the highest priority incomplete feature from Feature List. Complete detailed planning of that feature (low level DFD, database diagrams, work breakdown etc.) then:

### Start Test Phase
1. Write enough code so a feature should work
2. Examine code for syntax, typo, errors etc.
3. Apply test and record results
4. Revise failed code and attempt to patch failures in test register
Repeat steps 2 – 4 a maximum of 4 times. If the test still fails consider a roll back or rewrite phase.


### Roll back phase
1.	roll back to the original failed code and its test results
2.	revise failed code attempt to patch failures in test register
3.	Examine code for syntax, typo, errors etc.
4.	reapply test and record results
5.	Repeat steps 2 – 4 a maximum of 5 times. If the test still fails Consider a rewrite phase or change management

### Rewrite phase
1.	write enough code so a feature should work in a different way to the test phase
2.	examine code for syntax errors
3.	apply test and record results
4.	revise failed code (attempt to fix errors in test register)
5.	Repeat steps 2 – 4 a maximum of 4 times. If the test still fails, start change management

### Change Management
> Changes to deliverable features may be negotiated using the change management form provided in Appendix 1.

1. Can the feature's functionality be changed or reduced to avoid the problem?
Request change, update feature list keeping the old description and adding the new one then design new test in Testing Plan. Go back to Test Phase. This can only be done once per feature otherwise step 2 should be applied.

2. Can the feature be left out?
Request change to abort feature development

## 6. Progress
Progress will be measured during agile development by giving all tasks an initial completeness of 0%. The completeness will be added to or subtracted from according to these rules:

Initial feature base code is written +30%
Feature passes test +70%
Has been tested +30%
Fails a test -10%
Code revision +10%
Enters rewrite -30%
Enters roll back phase -10%
Enters change control -30%

Over all progress will be measured using the total number of complete features out of total number of features in the Feature List.


## 7. Finally write user documentation.
