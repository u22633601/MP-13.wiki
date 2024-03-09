# Here we shall guide you with writing a test for code

# End-to-end Testing

## o	Test Planning 
## o	Test Design
## o	Test Execution Results Analysis
## o	Types of End-to-end Testing
###	Horizontal E2E test: what the end user thinks. 
###	Vertical E2E test: what the tester thinks.
###     Cypress(UI-testing and E2E testing)
#	Unit Tests
Unit testing is a software development process in which the smallest testable parts of an application, called units, are individually scrutinized for proper operation. It will involve systematically evaluating the correctness and robustness of individual units of code through scrutinization of the logic in the code, handling boundary cases, dectecting errors and recovery mechanisms, while adhering to object-orientated design principes. Unit Tests will help identify deflects early in the development stage, improve the quality of our code and enhance the reliabilty before the integration process.
## o	Logic Checks
Logic checks will involve verifying the correctness of the logical operations and algorithms within the indivdual units of code. This will include everthing from evaluating the output of code against the expected results to checking if conditional statements, loops and mathematical caluclations produce the expected outcomes. 
Unit Test for these logic checks involve providing input values and analysing whether or not the results given match the results expected. Assertions need to be used to validate that the logic behaves as intended under different scenarios and edge cases.
## o	Boundary Checks
Boundary checks focus on testing the behavior of units of code at the boundaries of acceptable input values or conditions. This ensures that the code handles boundary cases correctly and does not exhibit unexpected behavior or vulnerabilities.
Unit tests for boundary checks assess how the code behaves when input values approach the limits of valid ranges, such as maximum or minimum values for numeric data types, upper and lower bounds of arrays or collections, or edge cases for conditional statements.
## o	Error Handling
Error handling tests evaluate the effectiveness of error detection and recovery mechanisms within units of code. This includes testing how the code responds to exceptional conditions, such as invalid input, resource shortages, or unexpected failures.
Unit tests for error handling assess whether the code correctly identifies and reports errors, handles exceptions gracefully without crashing or causing data corruption, and implements appropriate fallback strategies to maintain system integrity
## o	Object-orientated checks
Object-oriented checks focus on verifying the behavior of classes, methods, and objects within an object-oriented software system. This includes testing inheritance, encapsulation, polymorphism, and other principles of object-oriented design.
Unit tests for object-oriented checks assess how classes interact with each other, whether inheritance hierarchies are correctly implemented, whether methods override or extend superclass behavior as intended, and whether objects maintain their state and behavior in accordance with the object-oriented paradigm.
## o    Vitest(functional, unit and integration testing)

please reference <a href="https://vitest.dev/guide/features.html">vitest</a> for a more in depth deep dive

