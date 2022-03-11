Welcome to the project-test-13 wiki!

For this project, we will apply software testing techniques at various test levels in the scope of a veterinarian clinic management system which was already handed to us (implemented as a Java Spring application).
# Test Plan
We have decided to distribute the work so that each team member is working alone on one test level (i.e Unit, Integration, API, Acceptance), and two team members are working on Non-Functional testing, as this test level requires more work. We felt this was the best way to distribute the work because each individual can focus all of their attention towards one testing technique and the corresponding report, as opposed to everyone jumping between different test levels which would cause confusion by constantly having to change our mindsets. However, if any team member requires help with their assigned test level, then anyone who is ahead with their testing could offer assistance. The exact distribution of work can be found in the [Roles and Responsibilites](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#roles-and-responsibilities) section below.

The following are high-level test plans for each test level. They are described in more detail within their corresponding sections further in the report.
  
**Unit Test Plan:** We would like to achieve at least 95% test coverage for the model classes as well as 95% test coverage for the service classes. We will be testing all methods within the model and service classes with a few exceptions. We will achieve this coverage goal by adhering to the following coverage criteria used in white-box testing: Function coverage, Statement coverage, Branch coverage, Condition coverage, and Line coverage. A more detailed test plan can be found in the [Unit Testing](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#unit-testing) section below.  

**Integration Test Plan:**  We would like to cover all the methods in the persistence interfaces with our integration tests, excluding the methods implemented externally by hibernate. Since interface methods are abstract and have no body, we can not report the coverage. A more detailed test plan can be found in the [IntegrationTesting](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#integration-testing) section below.  

**API Test Plan:**  We would like to achieve at least 95% test coverage for all the controller classes. We will be testing all the endpoints within the controller classes as well as any helper methods that are called within the API endpoint methods. We will achieve this coverage goal by adhering to the following coverage criteria used in white-box testing: Function coverage, Statement coverage, Branch coverage, Condition coverage, and Line coverage. We will be using MockMVC to call the API endpoints and Mockito to mock the return values of the underlying layer(s) (for example the persistence layer). A more detailed test plan can be found in the [API Testing](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#api-testing) section below.  



**Acceptance Test Plan:**  For acceptance testing, we would like to test the functionality for three use cases of the PetClinic application, to ensure that it complies with expected user requirements. The features that we chose were: creating a pet owner, creating a pet, and adding a pet's visit to the pet clinic; as they seem to be the most relevant features. These features were refined into scenarios with successful and alternate outcomes. A more detailed test plan can be found in the [Acceptance Testing](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#acceptance-testing) section below.

**Non-Functional Test Plan:** No test plan was developed for non-functional as mentioned in the handout of the testing project. For more information, visit the [Non-functional section](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#non-functional-testing) of this report or the pdf file related to this assignment.

# Roles and Responsibilities
| Team Member    | Roles & Responsibilities |
| -------------- | ------------------------ |
| Thomas Alarcon | Unit testing plan, design, and report; Application of testing technique (Unit Tests); High Level Test Plan |
| Edgar Chang | Integration testing design, and report; High Level Test Plan |
| Talha Riaz | API testing plan, design, and report; High Level Test Plan |
| Allan Reuben | Acceptance testing plan, design, and report; High Level Test Plan |
| Alex Moreau | Non-functional testing design, and report; High Level Test Plan |
| Mathieu-Joseph Magri | Non-functional testing design, and report; High Level Test Plan |

# Unit Testing
## Plan
For Unit Testing, we plan to execute the tests using JUnit 5 on eclipse. Likewise, we will use the JaCoCo eclipse plugin as a code coverage tool. We would like to achieve at least 95% test coverage for the model classes as well as for the service classes. This test coverage goal will be guaranteed by the following unit test plan to be put in place:

**Function coverage:** We will cover every function from the model and service classes through testing with a couple of exceptions. We will not directly test the simple getters and setters from the model classes. Instead, those getters and setters will be called/used in setting up other more rigorous tests. Additionally, we will not be testing the CacheConfiguration service class because we feel it is not as important to test compared to other more complex functions. We also will not be using the EntityUtils.java class as it seems unnecessary.

**Statement coverage:** We will aim to test all statements in the model and service classes, however, this may prove difficult if we encounter dead or unreachable code that is untestable.  

**Branch coverage:** We will test all possible branches when it comes to if-statements, making sure to enter all if-statements. If an if-statement has multiple conditions, then we will test all possible true/false combinations.

**Condition coverage:** We will ensure that each condition constituent will be evaluated to true at least once and to false at least once.

**Line coverage:** We aim to test as many lines as possible from the model and service classes.

**Technique:** We will create a testing class file for each of the model classes and service classes that we test. Tests will be selected based on the complexity of the defined functions within the model and service classes. Functions that are longer and/or more complex will be tested more thoroughly as opposed to simple getters and setters, because more complex functions are more likely to contain more bugs and missing functionalities. Additionally, we will not be using any stubs or drivers for unit testing because we feel it is not needed seeing as the system under test is not very complex and thus will generally require more simple testing methods. Lastly, we will not be creating a file for input data because having all the tests with their code visible on one page makes for better readability and understanding.

## Report
### List of Test Cases
This section documents the list of test cases (with links to the source files of the test classes). Each test case has a short explanation and the line number at which it is found within its test class file. Input and output for non-trivial test cases are discussed in more detail.  

**Model Tests:**  

***

**OwnerTests.java**
* Source File: [OwnerTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/model/OwnerTests.java)
* The @BeforeEach at line 23 of the OwnerTests.java test class has a function setup() that sets all the Owner fields for the privately created Owner "owner", including clearing the Owner of their Pets. This is to avoid redundancy in the tests cases that follow.
1. testSerialization
    * **Line Number:** 35
    * **Explanation:** Test the serialization of Owner object.
2. testAddPetToEmptySet
    * **Line Number:** 46
    * **Explanation:** Attempt to add a Pet to an Owner that has no Pets using `addPet(Pet pet)`. 
3. testAddPetWithIdToEmptySet 
    * **Line Number:** 59
    * **Explanation:** Attempt to add a Pet to an Owner, but the Pet has an id using `addPet(Pet pet)`. 
4. testAddToExistingSet
    * **Line Number:** 73
    * **Explanation:** Attempt to add a Pet to an Owner that already has one Pet using `addPet(Pet pet)`. 
5. testAddTwoPetsWithSameName
    * **Line Number:** 95
    * **Explanation:** Attempt to add two different Pets with the same name to the same Owner using `addPet(Pet pet)`.
6. testGetPetFromEmptySet
    * **Line Number:** 117
    * **Explanation:** Attempt to retrieve a Pet from an Owner that has no Pets using `getPet(String name)`.
7. testGetPetWithDontIgnoreNewAndNewPet
    * **Line Number:** 130
    * **Explanation:** The next 5 tests (7, 8, 9, 10, 11) are testing the same function `getPet(String name, boolean ignoreNew)` withing the Owner.java model class. The purpose of this is to use multiple condition coverage by doing all true-false combinations of condition constituents to ensure we get complete branch coverage for this function. A more in-depth explanation for the use of this whitebox technique can be found within the [Application of Testing Techniques](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#application-of-testing-techniques) section below.  
For OwnerTests.java test case 7, we attempt to get a Pet by name, where IgnoreNew is false and the Pet does not have an id, using `getPet(String name, boolean ignoreNew)`.
8. testGetPetWithIgnoreNewAndNewPet
    * **Line Number:** 143
    * **Explanation:** Attempt to get a Pet by name, where IgnoreNew is true and the Pet does not have an id, using `getPet(String name, boolean ignoreNew)`.
9. testGetPetWithDontIgnoreNewAndOldPet
    * **Line Number:** 156
    * **Explanation:** Attempt to get a Pet by name, where IgnoreNew is false and the Pet has an id, using `getPet(String name, boolean ignoreNew)`.
10. testGetPetWithIgnoreNewAndOldPet
    * **Line Number:** 170
    * **Explanation:** Attempt to get a Pet by name, where IgnoreNew is true and the Pet has an id, using `getPet(String name, boolean ignoreNew)`.
11. testGetPetWithNonExistingPet
    * **Line Number:** 184
    * **Explanation:** Attempt to retrieve a non-existent Pet from an Owner using `getPet(String name)`.
12. testGetPetWhenTwoPetsHaveSameName
    * **Line Number:** 197
    * **Explanation:** Attempt to retrieve a Pet from an Owner that has two different Pets with the same name using `getPet(String name)`. This led to the discovery of Bug 3 which is described in more detail in the [Bugs/Missing Functionalities Summaries](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#bugsmissing-functionalities-summaries) section below.
13. testGetPetsWhenOneExists
    * **Line Number:** 220
    * **Explanation:** Attempt to retrieve all Pets from an Owner that has one Pet using `getPets()`.
14. testGetPetsWhenNoneExist
    * **Line Number:** 245
    * **Explanation:** Attempt to retrieve all Pets from an Owner that has no Pets using `getPets()`.
15. testToString
    * **Line Number:** 251
    * **Explanation:** Test `toString()`.
16. testAddPetWherePetBelongsToTwoOwners
    * **Line Number:** 257
    * **Explanation:** Attempt to add a Pet to an Owner and then add the same Pet to another Owner using `addPet(Pet pet)`. This led to the discovery of Bug 3 which is described in more detail in the [Bugs/Missing Functionalities Summaries](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#bugsmissing-functionalities-summaries) section below.

***
 
**PersonTests.java**  
* Source File: [PersonTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/model/PersonTests.java)
1. testSerialization
    * **Line Number:** 11
    * **Explanation:** Test the serialization of Person object.

***

**PetTests.java**  
* Source File: [PetTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/model/PetTests.java)
* The @BeforeEach at line 20 of the PetTests.java test class has a function setup() that sets all the Pet fields for the privately created Pet "pet", including clearing the Pet of their Visits. This is to avoid redundancy in the tests cases that follow.
1. testSerialization
    * **Line Number:** 34
    * **Explanation:** Test the serialization of Pet object.
2. testAddVisitToEmptySet
    * **Line Number:** 47
    * **Explanation:** Attempt to add a Visit to a Pet that has no Visits using `addVisit(Visit visit)`. 
3. testAddVisitToExistingSet
    * **Line Number:** 57
    * **Explanation:** Attempt to add a Visit to a Pet that already has one Visit using `addVisit(Visit visit)`. 
4. testVisitsInternalOnlyContainsAddedVisits
    * **Line Number:** 73
    * **Explanation:** Create two visits and add only one to a Pet using `addVisit(Visit visit)`, then attempt to retrieve both the Visits from the Pet using `getVisitsInternal()`. This led to the discovery of Bug 1 which is described in more detail in the [Bugs/Missing Functionalities Summaries](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#bugsmissing-functionalities-summaries) section below.
5. testGetVisitsWhenOneExists
    * **Line Number:** 89
    * **Explanation:** Attempt to retrieve all Visits from a Pet that has one Visit using `getVisits()`.
6. testGetVisitsWhenNoneExist
    * **Line Number:** 108
    * **Explanation:** Attempt to retrieve all Visits from a Pet that has no Visits using `getVisits()`.

***

**PetTypeTests.java**  
* Source File: [PetTypeTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/model/PetTypeTests.java)
1. testSerialization
    * **Line Number:** 11
    * **Explanation:** Test the serialization of PetType object.

***

**SpecialtyTests.java**  
* Source File: [SpecialtyTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/model/SpecialtyTests.java)
1. testSerialization
    * **Line Number:** 11
    * **Explanation:** Test the serialization of Specialty object.

***

**ValidatorTests.java**  
* Source File: [ValidatorTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/model/ValidatorTests.java)
1. shouldNotValidateWhenFirstNameEmpty
    * **Line Number:** 44
    * **Explanation:**  Use a Validator to test that "firstName" field for Person cannot be empty.
2. shouldNotValidateWhenLastNameEmpty
    * **Line Number:** 61
    * **Explanation:** Use a Validator to test that "lastName" field for Person cannot be empty.

***
 
**VetTests.java**  
* Source File: [VetsTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/model/VetTests.java)
* The @BeforeEach at line 38 of the VetTests.java test class has a function setup() that sets all the Vet fields for the privately created Vet "vet", including clearing the Vet of their Specialties. This is to avoid redundancy in the tests cases that follow.
1. testSerialization
    * **Line Number:** 47
    * **Explanation:** Test the serialization of Vet object.
2. testAddSpecialtyToEmptySet
    * **Line Number:** 55
    * **Explanation:** Attempt to add a Specialty to a Vet that has no Specialties using `addSpecialty(Specialty specialty)`. 
3. testAddSpecialtyToExistingSet
    * **Line Number:** 63
    * **Explanation:** Attempt to add a Specialty to a Vet that already has one Specialties using `addSpecialty(Specialty specialty)`. 
4. testGetNrOfSpecialties
    * **Line Number:** 77
    * **Explanation:**  Attempt to get number of Specialties a Vet has, given they have at least one Specialty, using `getNrOfSpecialties()`.
5. testGetSpecialtiesWhenOneExists
    * **Line Number:** 90
    * **Explanation:** Attempt to retrieve all Specialties from a Vet that has one Specialty using `getSpecialties()`.
6. testGetSpecialtiesWhenNoneExist
    * **Line Number:** 105
    * **Explanation:** Attempt to retrieve all Specialties from a Vet that has no Specialties using `getSpecialties()`.

***

**VetsTests.java**  
* Source File: [VetTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/model/VetsTests.java)
1. testGetVetList
    * **Line Number:** 12
    * **Explanation:** Attempt to get list of Vets using `getVetList()`.

***

**VisitTests.java**  
* Source File: [VisitsTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/model/VisitTests.java)
1. testSerialization
    * **Line Number:** 13
    * **Explanation:** Test the serialization of Visit object.

***
***

**Service Tests:**  

***

**PetTypeFormatterTests.java**
* Source File: [PetTypeFormatterTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/service/PetTypeFormatterTests.java)
* The @BeforeEach at line 50 of the PetTypeFormatterTests.java test class has a function setup() that creates a new PetTypeFormatter. This is to avoid redundancy in the tests cases that follow.
1. testPrint
    * **Line Number:** 56
    * **Explanation:** Test printing a PetType name using `print(PetType petType, Locale locale)`.
2. shouldParse
    * **Line Number:** 64
    * **Explanation:** Test whether parser parses for created PetType using `parse(String text, Locale locale)`.
3. shouldThrowParseException
    * **Line Number:** 71
    * **Explanation:** Test whether parser parses for PetType that has not been created using `parse(String text, Locale locale)`.

***

**PetValidatorTests.java**
* Source File: [PetValidatorTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/service/PetValidatorTests.java)
* The @BeforeEach at line 25 of the PetValidatorTests.java test class has a function setup() that creates a new errors object. This is to avoid redundancy in the tests cases that follow.
1. testValidate
    * **Line Number:** 31
    * **Explanation:** The next 4 tests (1, 2, 3, 4) are testing the same function `validate(Object obj, Errors errors)` within the PetValidator.java service class. The purpose of this is to use multiple condition coverage by doing all true-false combinations of condition constituents to ensure we get complete branch coverage for this function. A more in-depth explanation for the use of this whitebox technique can be found within the [Application of Testing Techniques](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#application-of-testing-techniques) section below.   
For PetValidatorTests.java test case 1, Pet with "name", "type", and "birthDate" should validate using `validate(Object obj, Errors errors)`.
2. validatesWtithNoType
    * **Line Number:** 44
    * **Explanation:** Pet with "name", id, and "birthDate", but null "type" should validate using `validate(Object obj, Errors errors)`.
3. nameAndBirthDateRejectedWithNotNewPet
    * **Line Number:** 54
    * **Explanation:** Pet with "type", but empty string "name", null id, and null "birthDate" should not validate using `validate(Object obj, Errors errors)`.
4. nameAndTypeAndBirthdateRejected
    * **Line Number:** 66
    * **Explanation:** Pet with empty string "name", null id, null "type", and null "birthDate" should not validate using `validate(Object obj, Errors errors)`.
5. supportsPetClass
    * **Line Number:** 78
    * **Explanation:** Test that this Validator only validates for a Pet instance using `supports(Class<?> clazz)`.
6. doesNotSupportOtherClasses
    * **Line Number:** 83
    * **Explanation:** Test that this Validator does not validate for an Owner instance using `supports(Class<?> clazz)`.

### Achieved Coverage 
* Code coverage tool JaCoCo is integrated as part of the build. It is set up such that it generates a coverage report for the Unit Tests. The code coverage report (i.e. index.html) is located in target/site/jacoco/index.html. 

Our initial coverage goal for unit testing was to achieve at least 95% test coverage for the model classes as well as 95% test coverage for the service classes using our [Unit Test Plan](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#plan) described above. After running JaCoCo on the completed set of unit tests for the model and service classes, we have achieved a **98.6%** test coverage for the model classes and a **81.6%** test coverage for the service classes, as seen in the picture below. We were unable to get 100% test coverage for the model classes due to the dead code found within the Pet.java model class; the dead code rendered us unable to test all the branches of the if-statement within `getVisitsInternal()`. Likewise, we were unable to get 100% test coverage for the service classes as we chose not to test the CacheConfiguration.java service class because we felt it was not as important to test, and that our coding efforts could be focussed elsewhere such as on the model classes. We also decided not to use the EntityUtils.java class as it seemed unnecessary. However, if we do not consider the coverage of the dead code in the model class or the coverage of the CacheConfiguration service class, then we would technically have 100% coverage for both the model and service classes. Therefore, we are happy to report that not only did we achieve our coverage goals, but we exceeded them. Although all of the unit tests pass, the tests led to the discovery of 4 bugs and/or missing functionalities within the system under test which are described in more detail within the [Bugs/Missing Functionalities Summaries](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#bugsmissing-functionalities-summaries) section below. Lastly, by using our Unit Test Plan in the writing of our unit tests and if we do not consider the small piece of dead code and the untested CacheConfiguration.java class, then we were successfully able to cover all the functions, all the lines, all the statements, as well as all the possible true/false combinations for branches and conditions within the code under test.

**Coverage:**  
![Screenshot (151)](https://user-images.githubusercontent.com/59708328/140452638-21de52f0-b007-4c8e-96c0-f820cabb1b5f.png)


### Bugs/Missing Functionalities Summaries
**Bug 1: Unreachable code in Pet.java model class**

**Class and test that produced the bug:**  
- This bug was discovered by the testVisitsInternalOnlyContainsAddedVisits test from the PetTests.java model test class.
- The code that has the issue is the function `getVisitsInternal()` from Pet.java model class.

**Proof:**    
![Screenshot (134)](https://user-images.githubusercontent.com/59708328/140164332-eb8eacbf-7932-498e-a652-b324242f9c3e.png)

**Explanation:**    
Please refer to the picture above for line number references. -> The if-statement in line 89 of Pet.java checks if `this.visits` is equal to null, but in line 62 we can see that `this.visits` is initialized to something that is not null. Additionally, we cannot simply call ```setVisitsInternal(null)```, because we will get `this.visits = new LinkedHashSet<>(null);` which won't be accepted. Therefore, the if-statement can never be true, resulting in line 90 being unreachable and untestable code.

**Frequency:**    
Occurs every time

**Severity:**  
This has a minor impact on productivity as it technically does not cause any issues to the rest of the system. The code just needs to be changed to either remove the dead code or to ensure the line can be reached.

***

**Bug 2: `getPet(String name)` has issues when two existing Pets have the same name**

**Class and test that produced the bug:**   
- This bug was discovered by the testGetPetWhenTwoPetsHaveSameName test from the OwnerTests.java model test class.
- The code that has the issue is the function `getPet(String name)` from Owner.java model class.

**Proof:**    
![Screenshot (139)](https://user-images.githubusercontent.com/59708328/140189927-f7532a19-5553-4d7f-8c62-5c74e0949605.png)

**Explanation:**    
Please refer to the picture above for line number references. -> This test starts by creating two Pets named "Charlie", one cat and one dog, and then adds both of them to the Owner "owner" that is created in a @BeforeEach. However, when printing `owner.getPet("Charlie").getType()` in line 214, the console returns "Cat". We can see that the assertion in line 215 tells us that there indeed are two Pets associated with the Owner, but the function `getPet(String name)` is unable to choose between two Pets with the same name.

**Frequency:**    
Occurs every time. When running unit tests, "Cat" is printed to the console, but when running coverage tests, "Dog" is printed to the console.

**Severity:**  
This is a severe issue because it is likely that two Pets will have the same name and the code should reflect that. This is therefore a missing functionality. The function `getPet(String name)` from the Owner.java model class should be edited to return a list of Pets with the input name.

***

**Bug 3: Two Owners can have the same Pet, but a Pet can only have 1 Owner**

**Class and test that produced the bug:**   
- This bug was discovered by the testAddPetWherePetBelongsToTwoOwners test from the OwnerTests.java model test class.
- The code that has the issue is the function `addPet(Pet pet)` from Owner.java model class.

**Proof:**    
![Screenshot (142)](https://user-images.githubusercontent.com/59708328/140193566-8ee1e1f8-71ae-4859-879d-4b8f359574b4.png)

**Explanation:**    
Please refer to the picture above for line number references. -> This test creates a Pet, adds it to Owner "owner" who is created in a @BeforeEach, and then checks that the Pet's Owner is indeed "owner" in line 273. The Pet is then added to another Owner "owner2". When we check the owner of the Pet again in line 275, now the Pet's Owner is "owner2". However, in lines 276 and 277, we can see that both Owners have the same Pet, but the Pet can only access the second Owner it was added to. This happens because the function `addPet(Pet pet)` in the Owner.java model class resets the Owner of the Pet every time the Pet is added to an Owner.

**Frequency:**    
Occurs every time

**Severity:**  
This is a severe issue because it is likely that a Pet will have multiple Owners, or may switch Owner in its lifetime and the code should reflect that. This is therefore a missing functionality. The code should be edited in a way so that a Pet can have multiple Owners at once, perhaps using a list.

***

**Bug 4: There are no methods for deleting created objects**

**Explanation:**   
This is less of a bug and more of a missing functionality. There are no methods in any of the model classes that allow the deletion or removal of created objects such as Owners, Pets, and so on. 

**Severity:**   
This is an issue because it is most likely the case that an Owner might want to cancel a Visit for their Pet, or maybe a Pet will pass away but the Owner will still be associated with it.

# Integration Testing
## Plan
For integration test, we are required to test the interaction between the model layer and the persistence layer of the application. Since the interactions between different model classes, like the setOwner() method in the Pet class and the addPet() method in the Owner class, are already tested by the unit tests, we are focusing on the methods inside the repository interfaces in the persistence package for our integration tests. We are also excluding the methods implemented solely by hibernate such as the save() and findAll() in the persistence interfaces, since they were not worked on by the PetClinic developers and we have to assume that they were tested by the hibernate team.

**Function coverage:** We will cover every function from the persistence interfaces, excluding the ones mentioned above.  

**Statement coverage:** We will aim to test all statements in the persistence interfaces, which are all method signatures since interface methods are not implemented within the interface.

**Branches coverage:** Branch coverage is not relevant here since the abstract interface methods do not have body.

**Condition coverage:** Condition coverage is not relevant here since the abstract interface methods do not have body.

**Line coverage:** We aim to test as many lines as possible from the persistence interfaces, excluding the methods mentioned above.

The Jacoco coverage report does not include the code inside the persistence interfaces, since abstract methods do not contain code and hence code coverage cannot be evaluated. Therefore, the code coverage remains the same as before (coverage achieved by the unit tests) on report, but the persistence interface methods are covered by the integration tests.

## Report
### Application Architecture Diagram
![429](https://user-images.githubusercontent.com/25531059/141669017-ce77f97d-190b-4a76-89b8-05a3c1cfc2e0.png)
### Entities Dependency Diagram
![Owner](https://user-images.githubusercontent.com/25531059/141669057-cf6bf0dc-4092-45c1-8836-24f08d3dbdde.png)
### Changes to Source Code
No modification was made to the original source code for the integration tests.
### List of Test Cases
This section documents the list of test cases (with links to the source files of the test classes). Each test case has a short explanation and the line number at which it is found within its test class file. Input and output for non-trivial test cases are discussed in more detail.

**OwnerRepositoryTests.java**
* Source File: [OwnerRepositoryTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/persistence/OwnerRepositoryTests.java)
* The @BeforeEach at line 25 of the OwnerRepositoryTests.java test class has a function setup() that creates 3 owner objects and saves them to the repository. This is to avoid redundancy in the tests cases that follow.

1. testFindByLastName
    * **Line Number:** 51
    * **Explanation:** Attempt to retrieve the first owner object with the last name "McGill". We verify that the content of the returned owner object is the same as the one we saved by calling the toString() method, and we call substring() to remove the object hashcode and stripLeading() to remove the leading white space.
    * **Goal:** To test if the findByLastName() method returns the correct set of owners when provided a string of owner last name as input.
    * **Expected Output:** When provided with a string of owner last name, the findByLastName() method returns the correct set of owners with that last name. The test should pass if the first owner object in the returned set has the same content as the owner object we saved to the repository.
2. testFindById
    * **Line Number:** 57
    * **Explanation:** Attempt to retrieve the owner object with the id "2". We verify that the content of the returned owner object is the same as the one we saved by calling the toString() method, and we call substring() to remove the object hashcode and stripLeading() to remove the leading white space.
    * **Goal:** To test if the findById() method returns the correct owner object when provided an integer of owner id as input.
    * **Expected Output:** When provided with an integer of owner id, the findById() method returns the correct owner object with that id. The test should pass if the returned owner object has the same content as the owner object we saved to the repository.

**PetRepositoryTests.java**
* Source File: [PetRepositoryTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/persistence/PetRepositoryTests.java)
* The @BeforeEach at line 34 of the PetRepositoryTests.java test class has a function setup() that sets the content of an Owner object, two Pet objects, and two PetType objects. The two pets are set to the two respective pet types and assigned to the same owner. Finally, the two pets are saved to the "pets" repository. This is to avoid redundancy in the tests cases that follow.

1. testFindPetTypes
    * **Line Number:** 58
    * **Explanation:** Attempt to get the type of the first pet in the pets repository and check that findPetTypes() returns a set that contains this pet type.
    * **Goal:** To test if the findPetTypes() method returns the correct set of pet types.
    * **Expected Output:** When called without a parameter, the findPetTypes() method returns the correct set of all pet types. The test should pass if the pet type of the first pet in the repository is part of the returned set. 

2. testFindById
    * **Line Number:** 66
    * **Explanation:** Attempt to retrieve the pet object with the id "1". We verify that the content of the returned pet object is the same as the one we saved by calling the toString() method.
    * **Goal:** To test if the findById() method returns the correct pet object when provided an integer of pet id as input.
    * **Expected Output:** When provided with an integer of pet id, the findById() method returns the correct pet object with that id. The test should pass if the returned pet object has the same content as the pet object we saved to the repository.

**VisitRepositoryTests.java**
* Source File: [VisitRepositoryTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/persistence/VisitRepositoryTests.java)
* The @BeforeEach at line 20 of the VisitRepositoryTests.java test class has a function setup() that sets the content of a visit object and saves it into the visits repository.

1. testFindByPetId
    * **Line Number:** 29
    * **Explanation:** Attempt to get the first visit object inside the visit set returned by the findByPetId() method when providing integer 1 as input, and verify that the visit object has the same id as that of the one we saved in the repository.
    * **Goal:** To test if the findByPetId() method returns the correct set of visits.
    * **Expected Output:** When provided with an integer of pet id, the findByPetId() method returns the set of visits associated with that pet. The test should pass if the first visit of the returned set has the same id as the visit object we saved to the repository.


# API Testing
## Plan
For API testing, we plan to use Spring's MockMVC as it is the same technology used in the API test examples provided. This technology is used to call the application's API endpoints as well as assert the responses of calling those endpoints. For writing the API tests, we plan to use JetBrains IntelliJ IDEA.    
The code coverage tool that we plan to use is the default 'Run tests with Coverage' feature provided within IntelliJ IDEA. We would like to achieve at least 95% test coverage for all the Controller classes. The coverage goal will be guaranteed by the following plan:   
**API endpoint coverage:** We aim to test all of the endpoints in all of the controller classes.    
**Method coverage:** We will ensure all the methods are tested, both the method that will be called when we call an endpoint as well as any other helper method being called by the API method.    
**Branch & Condition coverage:** We aim to ensure that all of the conditionals will be evaluated to true and false at least once as well as all the branches within the code logic are evaluated.   
**Line coverage:** We aim to test as many lines as possible from the controller classes.    
 
**Mocking Technology:** In addition to MockMVC, which we will be using to call the application's endpoints, for the mocking technology, we will be using Mockito to mock the return values from the underlying layers (such as the persistence layer) when testing the API logic. 

**Testing Approach:** We will create a testing class file for each of the controller classes that we test. We will write the tests in order of the API endpoints implemented in the controller class. As mentioned, we will be calling all of the API endpoints available in the controller classes. 

## Report

### List of Test Cases   
<img width="350" alt="Screen Shot 2021-11-13 at 5 40 04 PM" src="https://user-images.githubusercontent.com/55361640/141665459-4cdf9efd-135e-476a-aeee-a5a4afde4bff.png">   

This section documents the list of test cases (with links to the source files of the test classes). Each test case has a description for the goal the test is trying to achieve. Note that we used the following test naming convention for API tests: test[MethodName][AnySpecialConditions]

**PersonControllerTest.java**
* Source File: [PersonControllerTest.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/controller/PetControllerTest.java)   
<ol>
<li> testInitCreationForm <br>    
Goal: Test that the correct view is returned when the `GET owners/new` endpoint is called with valid status and `owner` model.
<li> testProcessCreationFormWithErrors <br>    
Goal: Test that error is exists in lastName, city and telephone when `POST owners/new` endpoint is called with firstName and address paramater and lastName, city and telephone ommitted and that the correct view is returned. 
<li> testProcessCreationFormWithNoErrors <br>  
Goal: Test that no error exists and the correct view is returned when the `POST owners/new` endpoint is called with all the required params. 
<li> testInitFindForm   <br>
Goal: Test that the correct view is returned with correct status and valid model when `GET /owners/find` is called.
<li> testProcessFindFormWithNoLastNameAndNoResults <br>   
Goal: Test that there are errors in the lastName field when the `/owners` endpoint is called with correct status and that the correct view is returned.
<li> testProcessFindFormWithNoResults <br>  
Goal: Test that the correct view is returned with correct status, valid model and errors in field of lastName when there are no results received from the persistence layer for ownerRepository.findByLastName(). 
<li> testProcessFindFormWithOneResult <br>
Goal: Test that the correct view is returned with correct status when there exists one result for the owner when passed as a parameter to find owner.
<li> testProcessFindFormWithMultipleResults <br> 
Goal: Test that the correct view is returned with correct status, when finding owner by last name when multiple owners with that lastName are returned by the repository layer. 
<li> testInitUpdateOwnerForm   <br>
Goal: Test that the correct view is returned with correct value for model attributes when the `GET /owners/{ownerId}/edit` endpoint is called with an ownerId that exists in the system which we mock using Mockito.
<li> testProcessUpdateOwnerFormWithErrors   <br>
Goal: Test that errors exist for the telephone and lastName attributes when `POST /owners/{ownerId}/edit` endpoint is called with missing telephone and lastName params, and the expected view is returned.
<li> testProcessUpdateOwnerFormWithNoErrors   <br>
Goal: Test that the correct view is returned when a valid and complete owner entity (i.e with complete attributes) is passed as params. 
<li> testShowOwner <br>
Goal: Test that the correct owner entity is returned with correct attribute values when the `GET /owners/{ownerId}` endpoint is called with an ownerId that exists in the system which we mock using Mockito.
</ol>   

**CrashControllerTest.java**
* Source File: [CrashControllerTest.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/controller/CrashControllerTest.java)   
<ol>
<li> shouldThrowRuntimeException <br>
Goal: Test that a RuntimeException is thrown when the `GET /oups` endpoint is called.
</ol>

**PetControllerTest.java**    
* Source File: [PetControllerTest.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/controller/PetControllerTest.java)  
<ol>
<li> testInitCreationForm <br>
Goal: Test that the response has Ok status and the correct model and view is returned when the `GET /owners/{ownerId}/pets/new` endpoint is called with a valid ownerId that exists in the system, which we mock using Mockito.
<li> testProcessCreationFormHasErrorWithNoPetType <br>
Goal: Test that the owner attribute has no errors but the pet attribute for type has errors since it is omitted and not being passed as param, and that as a result of this the correct view is returned when the `POST /owners/{ownerId}/pets/new` endpoint is called with a valid ownerId that exists in the system, which we mock using Mockito.
<li> testProcessCreationFormHasErrorWithNoName <br>
Goal: Test that the owner attribute has no errors but the pet attribute for name has errors since it is ommitted and not being passed as param, and that as a result of this the correct view is returned when the `POST /owners/{ownerId}/pets/new` endpoint is called with a valid ownerId that exists in the system, which we mock using Mockito.
<li> testProcessCreationFormHasNoErrors <br> 
Goal: Test that when complete params are passed then as a result the correct view is returned when the `POST /owners/{ownerId}/pets/new` endpoint is called with a valid ownerId that exists in the system, which we mock using Mockito.
<li> testProcessCreationFormHasNoErrorsWithExistingPet <br>
Goal: Test that when there is already an existing pet with the same name in the system then the value for the pet added is rejected and the correct view is returned when the `POST /owners/{ownerId}/pets/new` endpoint is called with a valid ownerId that exists in the system, which we mock using Mockito.
<li> testInitUpdateForm <br>
Goal: Test that the valid model is returned as well as the correct view is returned when the `POST /owners/{ownerId}/pets/{petId}/edit` endpoint is called with a valid ownerId and a valid petId that exists in the system, which we mock using Mockito.
<li> testProcessUpdateFormHasErrorWithNoPetType <br>
Goal: Test that the owner attribute has no errors but the pet attribute for type has errors since it is omitted and not being passed as param, and that as a result of this the correct view is returned when the `POST /owners/{ownerId}/pets/{petId}/edit` endpoint is called with a valid ownerId and a valid petId that exists in the system, which we mock using Mockito.
<li> testProcessUpdateFormHasErrorWithNoName  <br> 
Goal: Test that the owner attribute has no errors but the pet attribute for name has errors since it is ommitted and not being passed as param, and that as a result of this the correct view is returned when the `POST /owners/{ownerId}/pets/{petId}/edit` endpoint is called with a valid ownerId and a valid petId that exists in the system, which we mock using Mockito.
<li> testProcessUpdateFormHasNoErrors <br>
Goal: Test that when complete params are passed then as a result the correct view is returned when the `POST /owners/{ownerId}/pets/{petId}/edit` endpoint is called with a valid ownerId and a valid petId that exists in the system, which we mock using Mockito.
</ol>   

**VisitControllerTest.java**
* Source File: [VisitControllerTest.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/controller/VisitControllerTest.java)  
<ol>
<li> testInitNewVisitForm <br>  
Goal: Test that the response status is Ok and that the correct view is returned when the `GET /owners/*/pets/{petId}/visits/new` endpoint is called with a valid pet with petId that exists in the system, which we mock using Mockito.
<li> testProcessNewVisitFormWithError <br>  
Goal: Test that error exists in the visit attribute and that the correct view is returned when `POST /owners/{ownerId}/pets/{petId}/visits/new` endpoint is called with a valid pet with petId that exists in the system, which we mock using Mockito.
<li> testProcessNewVisitFormWithNoError <br> 
Goal: Test that when all valid params are passed then as a result the correct view is returned when the `POST /owners/{ownerId}/pets/{petId}/visits/new` endpoint is called with a valid pet with petId that exists in the system, which we mock using Mockito.
</ol>

### Integration of Mocking Technology (Mockito)   
Based on our plan, we used Mockito as the mocking technology for the API tests. Mockito is mainly used to mock the return values of the persistence layer as it is being called inside the API method logic. Mockito can be added as a dependency in `pom.xml` so that its features can be imported and called inside the tests:   
<img width="452" alt="Screen Shot 2021-11-13 at 9 52 10 PM" src="https://user-images.githubusercontent.com/55361640/141665590-4845b08c-ae93-407a-83c2-f0ab65f401c6.png">   
The classes which have methods that need to be mocked are annotated with the `@MockBean` annotation. The methods from these classes are then mocked using the `when(<method name inside mock bean whose return value is to be mocked>).thenReturn(<desired return value for the method>)` methods provided by Mockito. For example, this is how we mock the return value for the PetRepository:
<img width="555" alt="Screen Shot 2021-11-14 at 10 22 08 PM" src="https://user-images.githubusercontent.com/55361640/141717301-93b555c7-5803-4c84-8f83-8cbcf29687d6.png">   
We essentially create a desired Pet object that we want the PetRepository to return when the method findById(with the given petId) is called. This way, in the logic that is being tested, whenever PetRepository findById() method is called with the same id as we use in the mocking, the method would return our desired object. 

### Code Coverage
As per our testing plan, we aimed to achieve atleast 95% test coverage for all of the controller classes. We used IntelliJ IDEA's Run test with Coverage feature to generate the coverage percentage for all of the controller classes. The report screenshot is appended below:   
<img width="455" alt="Screen Shot 2021-11-13 at 5 40 48 PM" src="https://user-images.githubusercontent.com/55361640/141718368-5cdbde71-9dca-4cdc-bce5-9efe2ac6a8c7.png">   
We were able to achieve a very good coverage for the API tests as we made sure to stick to the testing plan designed earlier. In particular, the following items helped us to achieve a high test coverage for API tests:
* Code coverage  
* Method coverage  
* Branch / Condition coverage  


### Failed Tests
Based on multiple test runs, we are able to conclude that no tests fail.


# Acceptance Testing
## Plan
For acceptance testing, we defined three use cases of the PetClinic application, and performed tests at the API level to ensure compliance with the user stories. The technology used for acceptance testing was the Gherkin lanauge of the [Cucumber.io](cucumber.io) framework for Behavior Driven Development (BDD). The features and user stories we defined were the following, with links to the feature files:

1. [Create Owner](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/createOwner.feature): As a PetClinic user, I want to register a new client/pet owner successfully.

2. [Create Pet](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/createPet.feature): As a PetClinic user, I want to add a pet to an existing owner successfully.

3. [Add Visit](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/addVisit.feature): As a PetClinic user, I want to create a visit for an owner and a pet who are already registered in the system.

We believe these features to be the most critical in the PetClinic application. Other features such as editing an existing user, pet, or visit exist, but themselves rely on the create owner, pet, and visit features (as an owner cannot be edited if it cannot be created). We chose these features over other alternatives as, with a lens of practicality, they would test the greatest level of functionality and prove the system satisfies basic requirements to be put into operation.

Once the features were defined, we used the scenario graph testing technique to refine them into scenarios with main (success) and alternate scenarios, described further in the [Application of Testing Technique](https://github.com/McGill-ECSE429-Fall2021/project-test-13/wiki/Group-Project---13#application-of-testing-techniques) Section. These scenarios are then tested with multiple inputs, with a total of 49 acceptance tests run.

## Report

### File Locations and Code Notes

For acceptance testing, no modifications were made to the source code to make it more testable. The code for acceptance testing is in the following directories:

* [Feature Files](https://github.com/McGill-ECSE429-Fall2021/project-test-13/tree/master/src/test/resources/org/springframework/samples/petclinic/acceptance) were created in the subdirectory `src/test/resources/org/springframework/samples/petclinic/acceptance`

* [Step Definitions, Spring Context Configurations, and Acceptance Test Runners](https://github.com/McGill-ECSE429-Fall2021/project-test-13/tree/master/src/test/java/org/springframework/samples/petclinic/acceptance) were created in the subdirectory `src/test/java/org/springframework/samples/petclinic/acceptance`

### Code Coverage and Automated Build

We expected to achieve about 50% line code coverage through acceptance testing. As we had to choose only three features to test, many methods (and thus lines) would be entirely missed by the acceptance testing, for example any method that deals with editing Owners, Pets, or Visits. Using IntelliJ's Run Test With Coverage feature to test the acceptance tests' coverage in isolation, we achieved 95% class coverage and 64% line coverage though our acceptance tests. The acceptance tests helped us reach our code coverage goals by testing areas of the PetClinic application not tested as a whole in other sections.

*Acceptance testing overall code coverage*

![act-overall-coverage](https://user-images.githubusercontent.com/36373201/141733269-2eb2b206-4890-43ed-8846-eba26c376910.png)

*Code coverage of Controller classes*

![act-controller-coverage](https://user-images.githubusercontent.com/36373201/141732772-98daa323-8b58-4621-b60e-47aa89546a8b.png)

*Code coverage of Model classes*

![act-model-coverage](https://user-images.githubusercontent.com/36373201/141733099-79b46464-9036-4bcd-a6bd-d1379b0d0849.png)

*Code coverage of Service classes*

![act-service-coverage](https://user-images.githubusercontent.com/36373201/141733162-2bcee678-bd27-423c-9706-222a35522a28.png)


We were also able to get the acceptance tests running as part of the automated build. When a user runs `mvn test` locally, or a commit is pushed to GitHub, the acceptance tests will be run.
*Acceptance tests running on GitHub build job*

![accept-auto-build](https://user-images.githubusercontent.com/36373201/141733871-e9c79bd8-0f82-478a-a97f-54081c3996d2.png)

### Features, Scenarios, and Java Mappings

We defined our scenarios using the `Scenario Outline` feature included in the Gherkin Language, which allowed us to run multiple cases with new test data and expected outcomes for every scenario to fully verify its functionality. We used the API level to test functionality as a black-box, never reaching inside to get data or to mock a response. For all scenarios, the default database content when running the PetClinic application was present. The setup is provided in the [cucumberSpringConfigurationTests](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/acceptance/cucumberSpringConfigurationTests.java) file and the [stepDefinitionTests](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/acceptance/stepDefinitionsTests.java) file, while the teardown is performed automatically as tests are run in isolation.

***

**[Feature 1](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/createOwner.feature) - Scenario 1: Add new owner successfully**

These cases deal with the main success scenario of adding a new owner to the system. The scenario steps first gather the input information, and the `@When owner is added` step performs a POST request (as if a user were to submit the `/owners/new` form) that creates the Owner in the system. Submitting the form successfully should redirect the user to the owner page `/owners/{id}` that contains the information. The `@Then the owner is displayed with their information` step then performs a GET request to `/owners/{id}` to verify that the owner and their information was added.

![add-owner-steps](https://user-images.githubusercontent.com/36373201/141737325-e077ca88-8418-4b35-85ea-362f388c02d5.png)

The input test case data is as follows. To pass each test, the input data must be present in the GET request. The test cases were chosen to test the edges of possible inputs including using special characters, exact duplicate Owners, and the maximum allowed number of characters for each field.

| firstName | lastName | address | city | tel |
|---|---|---|---|---|
| George | Russell | 1600 Bee St | city | 5144444444 |
| George | Russell | 777 Pine St | Moscow | 3451236789 |
| George | Russell | 777 Pine St | Moscow | 3451236789 |
| !#$%&()*+,-./:;<=>?@[\]^_`{}~ | !#$%&()*+,-./:;<=>?@[\]^_`{}~ | !#$%&()*+,-./:;<=>?@[\]^_`{}~ | !#$%&()*+,-./:;<=>?@[\]^_`{}~ | 3451236789 |
| This First Name HasThirtyChars | Russell | 777 Pine St | Moscow | 3451236789 |
| George | This Last Name Has ThirtyChars | 777 Pine St | Moscow | 3451236789 |
| George | Russell | 777 An address that is way too long for anyone to find on a road Avenue Road Str777 An address that is way too long for anyone to find on a road Avenue Road Str777 An address that is way too long for anyone to find on a road Avenue Road Strup to 255 chars | New York | 3451236789 |
| George | Russell | 777 Pine St | ACityWithEightyCharactersACityWithEightyCharactersACityWithEightyCharactersABCDE | 3451236789 |

***

**[Feature 1](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/createOwner.feature) - Scenario 2: Add new owner with errors**

These cases deal with the alternate scenario where the input to one or more of the fields is invalid, meaning that the Owner should not have been created. The steps performed are identical to the first scenario, except for the last step, which checks to see if the form now contains an appropriate error message corresponding to the missing field(s).

![add-owner-invalid-steps](https://user-images.githubusercontent.com/36373201/141738580-066ab0d9-6b7d-42a5-8734-96f47c7a3ed9.png)

The input data is as follows. To pass the test, there must exist an error message {error} in the response to our POST request. The last input set is notable, as normally a field with too many characters would result in a `DataIntegrityViolationException`, however since the number of digits in the telephone number is also invalid, the request is denied before the exception can occur.

| firstName | lastName | address | city | tel | error |
|---|---|---|---|---|---|
|  | Lasso | 1600 Bee St | London | 5144444444 | must not be empty |
| Ted |    | 1600 Bee St | London | 5144444444 | must not be empty |
| Ted | Lasso |  | London | 5144444444 | must not be empty |
| Ted | Lasso | 1600 Bee St |  | 5144444444 | must not be empty |
| Ted | Lasso | 1600 Bee St | London |  | numeric value out of bounds |
| Ted | Lasso | 1600 Bee St | London |  | must not be empty |
| Ted | Lasso | 1600 Bee St | London | 51444414444 | numeric value out of bounds |
| Ted | Lasso | 1600 Bee St | London | chars | numeric value out of bounds |
| Ted | Lasso | 1600 Bee St | London | 5144445ad | numeric value out of bounds |
| ThisFirstNameHasThirty1CharsABC | This Last Name Has Thirty1Char | 777 An address that is way too long for anyone to find on a road Avenue Road Str777 An address that is way too long for anyone to find on a road Avenue Road Str777 An address that is way too long for anyone to find on a road Avenue Road Strup to 255 charsA | ACityWithEighty1CharactersACityWithEightyCharactersACityWithEightyCharactersABCDE | 12345678901 | numeric value out of bounds |

***

**[Feature 1](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/createOwner.feature) - Scenario 3: Add new owner with fields too long**

As the last test alluded to, inputting form data where the values are too long creates a `DataIntegrityViolationException`. This scenario was designed to find the limits of this, and we did. A first or last name cannot have more than 30 characters, an address more than 255 characters, or a city with more than 80 characters. This does not affect telephones, as anything more than 10 digits will send you back to the form. The new step in this case is `@When the owner is added expect to fail`, which is mapped to adding the owner in a try-catch block, and asserting that the above exception is present.

![add-owner-except](https://user-images.githubusercontent.com/36373201/141739761-4abb51a1-81f2-426e-aea4-20a8439eebdc.png)

The data for this case is straightforward, and the test 'passes' if the exception is present. I would classify this as a bug, or at least severe unintended behavior as the exception is not handled gracefully and provides no feedback to the user as to what happened.

| firstName | lastName | address | city | tel |
|---|---|---|---|---|
| ThisFirstNameHasThirty1CharsABC | Russell | 777 Pine St | Moscow | 3451236789 |
| George | This Last Name Has Thirty1Chars | 777 Pine St | Moscow | 3451236789 |
| George | Russell | 777 An address that is way too long for anyone to find on a road Avenue Road Str777 An address that is way too long for anyone to find on a road Avenue Road Str777 An address that is way too long for anyone to find on a road Avenue Road Strup to 255 charsA | New York | 3451236789 |
| George | Russell | 777 Pine St | ACityWithEighty1CharactersACityWithEightyCharactersACityWithEightyCharactersABCDE | 3451236789 |


***

**[Feature 2](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/createPet.feature) - Scenario 1: Add new pet successfully**

This feature contains a `Background` section above all the Scenario Outlines, which represents a set of "setup" steps to be executed before each scenario. The background section here creates an owner, for which we will be adding pets to. The main success scenario follows much the same steps are creating an owner. The input fields are collected, and the pet is created with a POST request to `/owners/{id}/pets/new`. Differently than creating an owner is how we verify that the pet was created successfully. As we cannot get the pet ID to query directly, we must perform a GET request on the owner and check the HTML response for the pet's information. 

![create-pet-verify](https://user-images.githubusercontent.com/36373201/141741334-c12f57ce-796e-42a1-b5e8-0c6e251d1c63.png)

The input data for this scenario is as follows. There is a unique mapping for pet types, as posting with just the pet type as a string was finnicky. We therefore POST with the following map: 1 == cat, 2 == dog, 3 == lizard, 4 == snake, 5 == bird, 6 == hamster. This mapping is true for all Feature 2 scenarios. Here, we are testing a general success case for each pet type, and then testing the limits of valid dates, including a leap day.

| petName | birthDate | petType | petTypeID |
|---|---|---|---|
| Ted | 2020-04-02 | hamster | 6  |
| Theodore | 2010-01-01 | bird | 5 |
| Snakey | 2005-10-10 | snake | 4 |
| Gecko Man | 2015-06-24 | lizard | 3 |
| Dogbert | 2021-10-31 | dog | 2 |
| Charles | 2000-03-31 | cat | 1 |
| Ted | 2020-02-29 | hamster | 6 |
| Ted | 1900-01-01 | hamster | 6 |
| Ted | 2099-12-31 | hamster | 6 |


***

**[Feature 2](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/createPet.feature) - Scenario 2: Add duplicate pet**

This scenario attempts to add the same pet with the same information and type twice into the system. The scenario steps specify that the pet should be added, and then added again. A test passes if the duplicate pet is not successfully added to the system. The verification method here is much like in owner, where we check the response for the error string.

The input data for this test is as follows, with a success case being that the error message is present in the response.

| petName | birthDate | petType | petTypeID| error |
|---|---|---|---|---|
| Ted | 2020-04-02 | hamster | 6 | is already in use |
| Theodore | 2010-01-01 | bird | 5 | is already in use |
| Snakey | 2005-10-10 | snake | 4 | is already in use |
| Gecko Man | 2015-06-24 | lizard | 3 | is already in use |
| Dogbert | 2021-10-31 | dog | 2 | is already in use |
| Charles | 2000-03-31 | cat | 1 | is already in use |


***

**[Feature 2](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/createPet.feature) - Scenario 3: Add pet with a taken name**

This scenario is similar to the previous one, however it tests if an owner can have two different pets (different types, birth dates) with the same name. It uses much of the same step definitions as above, but checks the POST response for a different error string `form-group-has-error`. The presence of these tests would be defined as a bug as well, as one person have two pets with the same name.

The inputs for this scenario are as follows, with two pets created for each test case. 

| petName | birthDate | petType | petTypeID | petName2 | birthDate2 | petType2 | petTypeID2 |
|---|---|---|---|---|---|---|---|
| CatDog  | 2000-04-10 | cat | 1 | CatDog  | 2000-01-23 | dog | 2 |
| CatDog  | 1900-04-10 | cat | 1 | CatDog  | 2000-01-23 | dog | 2 |

***

**[Feature 2](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/createPet.feature) - Scenario 4: Add pet with field errors**

This scenario defines the case where the pet creation form `/owners/{id}/pets/new` is submitted with errors, such as a blank name field or invalid date. The pet type or pet type ID fields cannot be empty, as the form initializes them to `bird`.

The input data for these tests are as follows, and they describe expected behavior.
| petName | birthDate | petType | petTypeID | error |
|---|---|---|---|---|
| Ted | 2019-02-29 | hamster | 6 | invalid date |
| Ted | 2019-02-30 | hamster | 6 | invalid date |
|  | 2020-04-02 | hamster | 6  | is required |
| Ted |  | hamster | 6  | is required |

***

**[Feature 3](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/addVisit.feature) - Scenario 1: Add visit successfully**

This feature covers the cases where the user wants to create a visit for an existing owner and existing pet. Here the `Background` section steps create an owner `George Harrison` with a pet dog `Bubbles`, which will be used in every scenario test. This scenario covers the main success case for this feature, where a visit is successfully added to the system and is viewable on the owner's page. This scenario presented more challenges than creating a pet or owner, as the pet's ID created by the system is not easily accessible without reaching in to the black box to retrieve. To keep the acceptance tests as pure as possible, we did not add any getters to simplify this, so we used the known patterns of pet ID creation to specify them in our test inputs. As there exists 13 pets in the persistence data, the first pet we create will have ID 14 and so on.

The POST request endpoint is `/owners/{ownerID}/pets/{petID}/visit/new` and is handled much the same way as the in the other features. The step definitions are designed to be reused, which improves code readability and promotes further reusability.

![add-check-visit](https://user-images.githubusercontent.com/36373201/141748218-b33e6673-dc97-4f0b-b57c-4dc1a915e5b5.png)

The input data for this scenario's test cases is as follows. To pass these tests, a visit must be created and its information found on the owner's information page associated with the correct pet. Here, we noticed some unexpected behavior that can be classified as a minor bug. For example, a pet's visit can be created with a visit date anytime in the acceptable date range, no matter if the visit was 100 years before the pet's birth date or 100 years after.

| petIDinput | date | visitDescription |
|---|---|---|
| 14         | 2020-01-03 | checkup    |
| 15         | 2020-02-29 | check leap year |
| 16         | 1900-06-23 | should be an error as pet is not yet born |
| 17         |  | should be an error as pet is not yet born |


***

**[Feature 3](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/addVisit.feature) - Scenario 2: Add visit with field errors**

Similar to this scenario in the last two features, we are verifying that this feature is tolerant to invalid inputs. Here we attempt to create a visit with a given pet and owner, and verify that we are returned to the form with an appropriate error message.

The inputs to this scenario's test cases are as follows. To pass the test, the expected error message must be present.

| petIDinput | date | visitDescription | error |
|---|---|---|---|
| 14         | 2021-02-29 | checkup | invalid date |
| 15         | 2020-02-29 |  | must not be empty |


***







# Non-functional Testing
## Plan
Given this section is for non-functional testing, no testing plan was necessary here as all the given information for what the plan of our tests should be are in the testing project handout.
## Report
In the first section of our non-functional testing report, we will be analyzing the transaction times for two operations, post and put, of a given amount of created entities of this application. The testing suit/program we have created will answer and give information about the two following questions : 

1. As the number of Owners increases, measure the time to {add | modify} one Owner.

2. As the number of Pets increases, measure the time to {add | modify} one Pet.

In the second section of our non-functional testing report, we will be using two operating system tools (Mac Activity Monitor and Windows Perfmon) to track the CPU percent usage and Available Free Memory while the tests are ran. This information is logged with respect to the real time of the sample.

It is important to note that no durability non-functional testing was done: all tests were done in adequate environments, and not in extreme operating conditions.

### Runtime Analysis - Transaction times of a given API call

To start, we implemented a total of 4 tests. Two tests are found both in the [OwnerNonFunctionalTest.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/nonfunctional/OwnerNonFunctionalTest.java), and [PetNonFunctionalTest.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/nonfunctional/PetNonFunctionalTest.java). In the OwnerNonFunctionalTest.java file, testCreateOwner() forces the calls the post command which creates a certain amount of owners while also sending output to the command line which allows us to analyze the data. The second test in the OwnerNonFunctionalTest.java file, testUpdateOwner(), works in a very similar manner. However, in this test, instead of creating an owner, we are simply editing thus emulating a put requesting. In the second testing file we created, PetNonFunctionalTest.java, there are also two tests present: testCreatePet() and testUpdatePet(). They work in an homologous manner, meaning that testCreatePet() functions in the exact same way as testCreateOwner(), but instead creates pets, while testUpdatePet() functions in the exact same way as testUpdateOwner(), but instead edits pets.

In all tests, we utilize start and stop values with the System.nanoTime() function which allow us to calculate the time it takes for a certain transaction to be done by calculating a simple difference between the stop time and the start time. This transaction time is then printed out to the command line in a csv format. We then copied and pasted the data into a .txt file, and imported that file to Microsoft Excel which allowed us to create the necessary graphs that were needed to fully analyze the data.

In a theoretical point of view, as mentioned previously, no durability testing was done. Nevertheless, as we can clearly see, load stress testing was done. Load testing was especially useful in our case given that we wanted to analyze the system at its overloading conditions. This means that we wanted to observe the system under various loads, big and small. The system handled all tests very well, whether we tested it with a small load (500 creations or edits) or a big load (5000 creations or edits). As we will see later, the response times were kept reasonable and the size of the loads seem to have virtually no effect on the systems performance. The main reason as to why we chose to test both load 500 and 5000 entities is due to the fact that, on average, most veterinarian clinics in Canada have around 1200 pets to take care off, and therefore deemed 500 entities to be a very comfortable size while 5000 entities would be 5x bigger than the expected size the system should be able to handle. Furthermore, having the 500 entity testing case will also be used as a reference/baseline when analyzing the 5000 entity testing case because if the 5000 entity testing case maintains the same sort of transactional times for both post and put operations as the 500 entity case, then we know that the system can handle large loads of data rather well.

Link to both test files used: 

* Source File: [OwnerNonFunctionalTest.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/nonfunctional/OwnerNonFunctionalTest.java)

* Source File: [PetNonFunctionalTest.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/nonfunctional/PetNonFunctionalTest.java)

#### Owners
*Representation of Transaction Time of the Creation of an Owner with a sample size of 500 Owners*
![500-Creation-Owners](https://user-images.githubusercontent.com/35382390/141660753-3db51009-dece-4de2-8b0c-dbdc518ec03f.png)
To start off the analysis of the transaction time needed to create an owner, let's first analyze the 500 entity situation. As we can see from the graph, besides a low percentage of outliers, most creations seem to take around 3 500 000 nanoseconds (3.5 milliseconds). Furthermore, as more and more owners are created, the transaction time to create an owner seems to decrease.

*Representation of Transaction Time of the Creation of an Owner with a sample size of 5000 Owners*
![5000-Creation-Owners](https://user-images.githubusercontent.com/35382390/141660887-dfb745b2-4ec3-4725-a5a8-be01d2be42f9.png)
When increasing the data size to 5000 creations, we can notice that the datapoints seem to distribute themselves much like the datapoints from the 500 creations graph. As a matter of fact, the average transaction time actually seems to decrease to about 2 500 000 nanoseconds (2.5 milliseconds), and as seen in the 500 creations graph, as more and more creations are made, the transaction time to actually create an owner seems to decrease.

*Representation of Transaction Time and Update to an Owner with a sample size of 500 Owners*
![500-Update-Owners](https://user-images.githubusercontent.com/35382390/141660893-3e7d7a0e-9b8e-4a47-84ac-507f6794764a.png)
When looking at update owner for a total of 500 updates, we notice similar patterns as before. Updates seem to take less and less time as more and more are made, and they seem to take about 3 000 000 nanoseconds (3,0 milliseconds). 

*Representation of Transaction Time and Update to an Owner with a sample size of 5000 Owners*
![5000-Update-Owners](https://user-images.githubusercontent.com/35382390/141660899-6035cdc4-60c2-42f7-a042-5c3d8700626a.png)
When analyzing the 5000 updates, we can notice that the data seem to distribute themselves much like the data from the 500 updates graph. As a matter of fact, the average transaction time actually seems to decrease to about 2 000 000 nanoseconds (2.0 milliseconds), and as seen in the 500 updates graph, as more and more updates are made, the transaction time to actually update an owner seems to decrease.

When comparing the CRUD operations post and put used on the owner class, we can notice that the put operation (edit) takes less time than the post operation (creation). Indeed, updating an owner seems to take about 0.5 milliseconds less than creating an owner. This, in our opinion, is rather normal, as when we are creating something, we are initializing all of its fields and are creating a new instance of something that did not exist previously. That can take a bit of time. On the contrary, when using put or editing something, we don't always modify or update every single field that the entity or object possesses nor are we creating something from scratch. Therefore, editing an object or entity naturally takes less time.

#### Pets

*Representation of Transaction Time of the Creation of an Pet with a sample size of 500 Pets*
![500-Creation-Pets](https://user-images.githubusercontent.com/35382390/141660901-b3006511-d629-4b36-890e-49635d6d5ae6.png)
To continue, let's look at the transactional time to create 500 pets. The average transactional time seems to take about 2 500 000 nanoseconds (2.5 milliseconds) and as we continue on creating more and more pets, the time to actually create a pet seems to decrease. 

*Representation of Transaction Time of the Creation of an Pet with a sample size of 5000 Pets*
![5000-Creation-Pets](https://user-images.githubusercontent.com/35382390/141660903-a4ef8101-f68d-4989-bb5a-95c6e8d899f0.png)
When creating 5000 pets, we notice that the graph behaves very similarly to the 500 creations graph, except that the creation of a pet in the 5000 creations graph seems to take even less time, that is about 1 500 000 nanoseconds (1.5 milliseconds).

*Representation of Transaction Time and Update to an Pet with a sample size of 500 Pets*
![500-Update-Pets](https://user-images.githubusercontent.com/35382390/141660905-2cda88f4-7c44-45d5-bcb9-d20e8c7cd1e8.png)
When looking at the transactional time it takes to edit 500 pets, it seems that, on average, it takes 1 500 000 nanoseconds (1.5 milliseconds). Furthermore, as with all the other graphs, as more and more edits are done, they seem to take less and less time.

*Representation of Transaction Time and Update to an Pet with a sample size of 5000 Pets*
![5000-Update-Pets](https://user-images.githubusercontent.com/35382390/141660910-8de6ae49-5f20-44e2-8eb0-01a6a49293f4.png)
For the transactional time it takes for 5000 pets, we notice much of the same as in previous graphs. The average update time seems to take about 2 000 000 nanoseconds (2.0 milliseconds), a slight increase from the 500 updates data, but not noticeably different. Moreover, as more and more updates are made, the lesser time they seem to take.

When comparing the CRUD operations post and put used on the pet class, we can notice that the put operation (edit) takes more time than the post operation (creation). Indeed, updating a pet seems to take about 0.5 milliseconds more than creating a pet. This, in our opinion, is rather abnormal, as when we are creating something, we are initializing all of its fields and are creating a new instance of something that was inexistent. On the contrary, when using put or editing something, we don't always modify or update every single field that the entity or object contains nor are we creating something out of nowhere. Therefore, editing an object or entity should take less time than creating one, but as we can see here that is not the case. The difference in time, however isn't great and both operations are done quickly, therefore besides the abnormality of put being slowly than post, nothing is cause for concern here.

When comparing the results between owner and pet for both the post and put operations, it seems that creating or editing a pet takes a little less time than creating or editing an owner, if not the same amount of time. As a matter of fact, we can see that, on average, the difference in time between creating a pet or owner is 0 (same amount of time) and the difference in time between editing a pet or owner is about 1 millisecond. This is surprising to us, as the creation of an owner requires less fields and data, while to create a pet, we actually need to create an owner object and assign it to a pet as well as creating a pet type that must also be assigned to a pet object. Nevertheless, this surprising result shouldn't be an issue as the transaction times are still accomplished very quickly and without any apparent issues.

All in all, the system seems to respond well to loads of all sizes and to both the post and put CRUD operations, whether they are applied to an owner or a pet. Whether we ask the system to perform to 5x its required amount or to half of its required amount, transactional times remain consistent, and quick. 

Note: For all tests, whether a post or put for either an owner or a pet, every first datapoint seemed to take a great amount more time than the rest of the collected datapoints. Therefore, we took the decision to not show that particular first datapoint as it seemed to be misleading. Furthermore, in the graphs, there still is the presence of many outliers, however we deem the occurrence of these outlying points  as non-threatening to the system because, for a the great majority of the time, the application handles the load testing quite well.

### System Analysis - CPU Usage and Available Free Memory

In this section, we want to make sure the application does not use an incredible amount of resources related to CPU usage or memory usage, even under heavy stress. This is important, as an application that faults easily under pressure isn't very useful, and can cause many problems. We want to make sure that this application is resistant and usable even under stress.

Note about all test graphs related to CPU usage: The initial spike in each of the tests is when the terminal starts running, while the second, more notable spike is when the non-functional tests really start.

Note about Memory Usage: The memory tests were done on a Mac with 8GB of available memory.

*CPU Percent Usage When Creating 500 Owners*
![500-Creation-Owner](https://user-images.githubusercontent.com/59708610/141697065-425cbcdf-e86e-458a-946a-9e48156a6137.PNG)

*CPU Percent Usage When Updating 500 Owners*
![500-Update-Owner](https://user-images.githubusercontent.com/59708610/141697067-691dd9ea-cd98-41a1-918f-e3df570cca48.PNG)

*CPU Percent Usage When Creating 500 Pets*
![500-Creation-Pet](https://user-images.githubusercontent.com/59708610/141697066-e11f4088-ec63-4d7a-8421-b461ca01f140.PNG)

*CPU Percent Usage When Updating 500 Pets*
![500-Update-Pet](https://user-images.githubusercontent.com/59708610/141697068-9359a00e-23a1-4d58-a48d-e4f104e956db.PNG)

To start off, although we did not need to, we included 4 more graphs which show us the CPU usage (y axis) related to start time (x axis) of the creation and updating of 500 entities, for both a pet and an owner. We included these results to use them as a reference. Indeed, when analyzing the same graphs but for 5000 entities instead of 500, we'll be able to really understand the difference in CPU usage from a low-effort case compared to a more in high-effort case. All four 500 entity graphs have a very similar shape. They all have two major spikes, one related to the command line (check note above), the other related to the actual test. Creating an owner seems to hit its highest point at about 70 on the y scale, much like updating a pet, while creating a pet and updating an owner hit their highest points at 45 and 60 on the y scale, respectively.

*CPU Percent Usage When Creating 5000 Owners*
![5000-Creation-Owner](https://user-images.githubusercontent.com/59708610/141697071-98867a9c-feb3-4761-985f-2356ab65a85c.PNG)

*CPU Percent Usage When Updating 5000 Owners*
![5000-Update-Owner](https://user-images.githubusercontent.com/59708610/141697073-8ced9ff7-0f53-48b9-b0ca-e039e797ae6b.PNG)

*CPU Percent Usage When Creating 5000 Pets*
![5000-Creation-Pet](https://user-images.githubusercontent.com/59708610/141697072-805b8c5a-9411-4687-aa08-bfd40963b987.PNG)

*CPU Percent Usage When Updating 5000 Pets*
![5000-Update-Pet](https://user-images.githubusercontent.com/59708610/141697074-dfae14e5-aa16-4726-80ed-5f86c315fcae.PNG)

When analyzing the 5000 entity cases graphs, we can notice that the graph shapes are very similar to the one's seen and viewed for the 500 entity cases. However, as expected, the 5000 entity graphs hit their highest points on the y axis much higher. As a matter of fact, there seems to be a recurring theme for all four 5000 entity graphs: whether we update or create a pet or an owner, as we increase the number of requests, there is about a 2-times increase in CPU usage. Creating 5000 owners takes about 90%, updating 5000 owners 85%, creating 5000 pets 95%, and updating 5000 pets 85%. We can also notice that updating a pet or owner is less CPU intense as creating a pet or owner by about 5% to 10%. It seems normal that updating an entity takes less resources, as nothing is being created from scratch when we want to update something, contrary to when we are creating something. Furthermore, the object that we are creating seems to have very little impact on CPU usage. Whether we create or update an owner or pet does not really affect the graphs. Creating an owner and pet have a difference of 5%, while updating an owner or pet both use 85%.

*Available Free Memory When Creating 500 Owners*
<img width="855" alt="Create500Owners" src="https://user-images.githubusercontent.com/59708610/141714620-5189e2e7-f47f-48be-b8b0-5903cc83bc8c.png">

*Available Free Memory When Updating 500 Owners*
<img width="779" alt="Update500Owners" src="https://user-images.githubusercontent.com/59708610/141714622-b7a1ec0f-39eb-47c6-93dc-431e66c57251.png">

*Available Free Memory When Creating 500 Pets*
<img width="736" alt="Creating500Pets" src="https://user-images.githubusercontent.com/59708610/141717385-626cfdc4-24d1-441c-9775-aad468352330.png">

*Available Free Memory When Updating 500 Pets*
<img width="739" alt="Update500Pets" src="https://user-images.githubusercontent.com/59708610/141717397-66fbc7f4-deca-4a96-affb-0a30c39dc2a3.png">

As with CPU usage, we also decided to add baseline graphs for memory usage. These baseline graphs were created while running our tests by creating only 500 entities (pet or owner). This low load situation will help us examine how the memory usage behaves and if it is behaving properly. 

All 500 entity graphs, for pet and owner and for either a post or put, seem to have the same shape and use about the same amount of memory. The only outlier is the Create 500 owner graph, which seems to be using way too much memory. We believe this graph should not be considered a cause for concern or used as a tool for comparison, as when using a laptop (Mac in this case), the machine may react oddly in some situations and this graph is clearly using way more memory then the other 3 graphs for the same amount of entities. In fact, the other three graphs seem to increase memory usage by about 0.250 GB, while the create 500 owners seems to increase memory usage by 1.5 GB.

*Available Free Memory When Creating 5000 Owners*
<img width="673" alt="Creating5000Owners" src="https://user-images.githubusercontent.com/59708610/141715756-79117508-8b7a-4391-9d65-0d3eb68a2d8a.png">

*Available Free Memory When Updating 5000 Owners*
<img width="676" alt="Updating5000owners" src="https://user-images.githubusercontent.com/59708610/141723895-c1d41341-fe4e-4da4-8cf6-8b125c464fae.png">

*Available Free Memory When Creating 5000 Pets*
<img width="737" alt="Creating5000Pets" src="https://user-images.githubusercontent.com/59708610/141717392-59963906-839a-4eff-933b-4ad5d275a6d2.png">

*Available Free Memory When Updating 5000 Pets*
<img width="802" alt="Updating5000Pets" src="https://user-images.githubusercontent.com/59708610/141717399-28c8c6f8-e21b-404b-b5ab-0bb131658174.png">

When looking at the 5000 entity graphs, we notice that whether we are creating a pet or owner or editing a pet or owner, all graphs seem to be behaving in the same way. As a matter of fact, all 4 test runs seem to have taken about 4 to 7 seconds to complete, and all tests seem to induce an increase of memory usage of around 0.250 GB. Therefore, there isn't really a comparison to be made between post and put or owner and pet entity types, as they seem to be behaving in identical fashion. Furthermore, we can also notice that all 7 useful graphs (Create 500 owner graph not included) seem to be behaving in the exact same way. This is good news, as the application doesn't seem to be taking up an incredible amount of memory when faced with a demanding situation such as creating or updating 5000 entities.

### Performance Risks Related to Runtime, CPU Usage and Memory.

In terms of risks present for runtime operations, there does not seem to be any. As discussed in the runtime section, the transaction times for both post and put to either an owner object or a pet object all take very minimal time, whether we need to create and update 500 entities or create and update 5000 entities. Transactional times remain in the order of very few milliseconds. As said previously, there are, at times, spikes in transactional time for both entity types and for both CRUD operations, however, they do not happen too often nor do they make runtime operations problematic. Therefore, there does not seem to be a problem in terms of runtime operations.

In terms of CPU usage, as we've analyzed, when we increased the entity output by 10 times, the CPU usage increase by around twice as much. This can be quite problematic as the system doesn't seem to handle a large scale of entities quite well. This can be considered a problem in a veterinarian clinic that must keep track of thousands of animals. However, as stated earlier, most veterinarian clinics must service around 1200 pets (Figures for Canada). Therefore, the application should be able to handle such a load, and handle it well. 

In terms of memory usage, there seems to be no issues present. As we have previously discussed above, the 5000 entity graphs don't increase memory usage a tremendous amount, and that amount is comparable if not identical to the 500 entity cases. Therefore, we can conclude that there seems to be no risks or bottlenecks in terms of memory usage by the application.  

# Test Automation
Automation of the execution of our tests has been integrated as part of the build for Unit, Integration, API, and Acceptance test levels (Non-Functional also is automated, but that was not necessary). We also integrated our automated build on GitHub action so each push will trigger an automatic build on GitHub server. Code coverage tool JaCoCo is integrated as part of the build. It is set up such that it generates a coverage report for the Unit, Integration, API, and Acceptance Tests. The code coverage reports are located in target/site/jacoco directory. The following block of code was added to the pom.xml file to achieve automation: 
```
			<plugin>
				<groupId>org.jacoco</groupId>
				<artifactId>jacoco-maven-plugin</artifactId>
				<version>0.8.6</version>

				<executions>
					<execution>
						<id>prepare-agent</id>
						<goals>
							<goal>prepare-agent</goal>
						</goals>
					</execution>
					<execution>
						<id>report</id>
						<phase>test</phase>
						<goals>
							<goal>report</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
```
***A screengrab of the continuous integration build running on GitHub***![github-building](https://user-images.githubusercontent.com/36373201/141744076-3c4223b4-0b5d-4333-ae14-500d3aa2f542.png))


# Application of Testing Techniques
## Unit Testing
For Unit Testing, there were only two functions that were less trivial to test which included multiple if-statements and required the use of a whitebox technique that was shown in class. These functions were `getPet(String name, boolean ignoreNew)` from Owner.java model class and `validate(Object obj, Errors errors)` from PetValidator.java service class. To test these two functions, we decided to use the multiple condition coverage whitebox technique from class. We feel this technique was the best choice as multiple condition coverage is guaranteed to also cover many other techniques, which include but are not limited to, modified condition/decision coverage and branch/edge coverage. With this fact, the benefit of multiple condition coverage is that it allows for more thorough testing of these non-trivial functions and would be more likely to catch bugs that are present within the code. The control flow graphs and test cases for the two non-trivial functions are shown in detail below.

***

**getPet(String name, boolean ignoreNew)**
![blah](https://user-images.githubusercontent.com/59708328/141654061-a9d710be-a293-4b2d-aa60-beb61407952e.jpg)

* Source File: [OwnerTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/model/OwnerTests.java)

|Test|Name|Line|Path|ignoreNew|pet.isNew()|Condition1|Condition2|
|---|---|---|---|---|---|---|---|
|1|testGetPetWithDontIgnoreNewAndNewPet|130|1-2-3-4-6|False|True|TF->T|F|
|2|testGetPetWithIgnoreNewAndNewPet|143|1-6|True|True|FF->F|F|
|3|testGetPetWithDontIgnoreNewAndOldPet|156|1-2-3-4-6|False|False|TT->T|F|
|4|testGetPetWithIgnoreNewAndOldPet|170|1-2-3-4-6|True|False|FT->T|F|
|5|testGetPetWithNonExistingPet|184|1-2-3-4-5|False|False|TT->T|T|

***

**validate(Object obj, Errors errors)**
![bah](https://user-images.githubusercontent.com/59708328/141657704-b325a285-67ff-45c7-a926-a2a7bc67c2ea.jpg)

* Source File: [PetValidatorTests.java](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/java/org/springframework/samples/petclinic/service/PetValidatorTests.java)

|Test|Name|Line|Path|StringUtils.hasLength(name)|pet.isNew()|pet.getType()|pet.getBirthDate()|Condition1|Condition2|Condition3|
|---|---|---|---|---|---|---|---|---|---|---|
|1|testValidate|29|1-2-4-6-8|True|False|"Cat"|LocalDate.of(2000, 1, 1)|F|FF->F|F|
|2|validatesWtithNoType|42|1-2-4-6-8|True|False|"Cat"|LocalDate.of(2000, 1, 1)|F|FT->F|F|
|3|nameAndBirthDateRejectedWithNotNewPet|52|1-2-3-4-6-7-8|False|True|null|null|T|TF->F|T|
|4|nameAndTypeAndBirthdateRejected|64|1-2-3-4-5-6-7-8|False|True|null|null|T|TT->T|T|


***
## Acceptance Testing
For acceptance testing, we chose to use scenario graphs to describe the features and define the scenarios as well as their outcomes. The three features that we used scenario graphs on were for Creating an Owner, Creating a Pet, and Adding a Visit. The process we followed for deriving the test cases was as follows. First, we made the scenario graphs, which helped us determine all possible outcomes, loops, and exceptions. Second, We ranked each scenario in terms of importance, and then created the Gherkin scenarios accordingly. As there were not many scenarios per feature, we chose to implement all of them.

### [Feature 1: Create Owner](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/createOwner.feature)

The following scenario graph was created for feature 1, creating an owner. The test cases derived for this feature from this testing technique were as follows:
* Main scenario 8 corresponds to the first scenario example in the feature file (linked above)
* Alternate scenario 8a and 8b correspond to the second scenario example, creating an owner with errors
* Alternate scenario 8c corresponds to the third scenario example, adding an owner with fields too long

![acceptance-feature-1-sg](https://user-images.githubusercontent.com/36373201/141753676-df0f3b31-38fc-42ec-98cc-4dd8986bcdb1.png)

### [Feature 2: Create Pet](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/createPet.feature)

The following scenario graph was created for feature 2, creating a pet. The test cases derived for this feature from this testing technique were as follows:
* Main scenario 6 corresponds to the first scenario example in the feature file (linked above)
* Alternate scenario 6a corresponds to the second scenario example, creating a duplicate pet
* Alternate scenario 6b corresponds to the third scenario example, adding a pet with a taken name
* Alternate scenario 6c corresponds to the fourth scenario example, adding a pet with field errors

![acceptance-feature-2-sg](https://user-images.githubusercontent.com/36373201/141755296-a35da146-72e0-4513-a6cf-3f47c3423f2e.png)

### [Feature 3: Add visit](https://github.com/McGill-ECSE429-Fall2021/project-test-13/blob/master/src/test/resources/org/springframework/samples/petclinic/acceptance/addVisit.feature)

The following scenario graph was created for feature 2, creating a pet. The test cases derived for this feature from this testing technique were as follows:
* Main scenario 5 corresponds to the first scenario example in the feature file (linked above)
* Alternate scenario 6a corresponds to the second scenario example, adding a visit with field errors

![acceptance-feature-3-sg](https://user-images.githubusercontent.com/36373201/141755858-5bab038d-b482-48df-bb2d-d166f1160d7f.png)
