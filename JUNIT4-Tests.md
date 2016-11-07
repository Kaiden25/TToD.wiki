#JUNIT4 Tests
##How to Create a Test Directory
1. Create new Directory (Call it JUnitTests)
2. Select the new Directory in File -> Project Structures -> Modules 
   3. Mark it as: Tests
   4. Press OK

##How to Create a Test Class
1. Click on Class definition (public class ...)
2. Press Alt + Enter or [Ctrl]+[Shift]+[T]
3. Click on "Create Test"
4. Select Testing Library "JUnit 4"
   5. Click on "Fix" IF button is shown
6. Insert Classname "Test..." (TestTrader, etc.)
7. Leave Superclass blank
8. Leave Destination Package blank
9. Select all methods with checkboxes
10. Click on OK

##How to write a Test Method
In a JUnit Test you can use Asserts to return a sucess or fail value

###Example Test
    `@Test`
    `public void getTraderName_canSetName() {`
        `Trader t = new Trader();`
        `t.setName("Mike");`
        `Assert.assertTrue(t.getName() == "Mike");`
    `}`

###Naming
method_test (Example: getTraderName_canSetName)
