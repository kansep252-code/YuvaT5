FINAL PROJECT REPORT
CODE REVIEW AND ENHANCEMENT OF WINDOWS FORMS CALCULATOR USING C#
_

1. INTRODUCTION

The purpose of this final project is to improve and enhance the existing Windows Forms Calculator application developed during the previous assignment.

The project focuses on reviewing existing code, identifying areas for improvement, implementing advanced functionalities, and following proper software development practices.

The original calculator supported basic arithmetic operations. In this enhanced version, additional functionalities such as percentage calculation, positive and negative number conversion, keyboard input, and calculation history have been introduced.

The project also focuses on improving code organization, error handling, maintainability, and software testing.

2. PROJECT OBJECTIVES

The main objectives are:

Review and improve the existing C# calculator application.
Apply proper naming conventions and coding standards.
Separate business logic from user interface code.
Implement additional calculator functionalities.
Improve error handling and input validation.
Implement keyboard support.
Add calculation history.
Create unit tests to verify application functionality.
Improve code readability and maintainability.
Document the changes made during the development process.
3. TECHNOLOGIES USED
Technology	Purpose
C#	Programming language
Microsoft Visual Studio	Development environment
Windows Forms	Graphical user interface
.NET	Application framework
MSTest	Unit testing
Windows OS	Application platform
4. EXISTING PROJECT REVIEW

The previous project was a basic Windows Forms calculator.

It included:

Number buttons from 0 to 9.
Addition functionality.
Subtraction functionality.
Multiplication functionality.
Division functionality.
Decimal input.
Clear functionality.
Delete functionality.
Division-by-zero error handling.

During the code review, several opportunities for improvement were identified.

4.1 Identified Problems
Calculation logic and user interface code were combined.
The application had limited functionality.
Keyboard input was not supported.
Calculation history was unavailable.
Code reusability could be improved.
Unit testing was not implemented.
Input validation required improvement.
5. IMPROVEMENTS IMPLEMENTED

The following improvements were implemented in the enhanced application.

5.1 Code Refactoring

The calculation logic was moved into a separate class named CalculatorEngine.

This separates the calculation functionality from the Windows Forms interface.

Benefits:

Improved code organization.
Easier debugging.
Better maintainability.
Improved testability.
Reduced code duplication.
5.2 Improved Error Handling

Division-by-zero validation was implemented.

The application checks whether the second number is zero before performing division.

If the user attempts to divide by zero, the application displays an appropriate error message.

Numeric input validation was also implemented using the TryParse method.

5.3 Percentage Functionality

A percentage feature was introduced.

For example:

50% = 0.5

This feature allows users to calculate percentage values easily.

5.4 Positive and Negative Conversion

A positive/negative button was added.

It allows users to change the sign of the displayed number.

For example:

5 becomes -5.

5.5 Keyboard Support

Keyboard support was introduced to improve user experience.

Users can enter numbers and operators through the keyboard.

Supported actions include:

Number keys.
Addition.
Subtraction.
Multiplication.
Division.
Enter for calculation.
Backspace for deletion.
Escape for clearing.
5.6 Calculation History

A calculation history section was added to the interface.

It displays previous calculation results so users can refer to earlier calculations.

6. CODE QUALITY AND BEST PRACTICES

Several coding best practices were applied.

6.1 Meaningful Naming Conventions

Meaningful names such as CalculatorEngine, InputDigit, ApplyPercentage, and ToggleSign were used.

This improves code readability and understanding.

6.2 Separation of Responsibilities

The project uses separate classes for different responsibilities.

CalculatorEngine handles mathematical calculations.
Form1 handles the graphical interface and user interactions.
CalculatorEngineTests handles unit testing.
6.3 Input Validation

The application validates numeric input before performing calculations.

This helps prevent invalid calculations and unexpected errors.

6.4 Reusable Methods

Reusable methods were introduced to avoid repeating code.

Examples include:

GetButtonColor()
UpdateDisplay()
InputDigit()
IsValidOperation()
6.5 Maintainability

The application uses structured methods and separate classes.

This makes future modifications easier.

7. UNIT TESTING

MSTest was used to verify the calculator's functionality.

The following unit tests were created:

Test Case	Expected Result
Addition	Correct sum
Subtraction	Correct difference
Multiplication	Correct product
Division	Correct quotient
Division by zero	Error message
Percentage	Correct decimal result
Clear	Display resets to zero
Backspace	Last digit removed
Sign conversion	Number sign changes

Unit testing helps identify errors and ensures that the calculation engine works as expected.

8. TESTING STRATEGIES

The following testing strategies were considered:

1. Functional Testing

Each calculator operation was checked using different numeric values.

2. Boundary Testing

The application was checked with zero, decimal values, and negative numbers.

3. Error Testing

Division by zero and invalid numeric input were considered.

4. Unit Testing

Individual calculation methods were tested using MSTest.

5. User Interface Testing

Buttons, keyboard input, display updates, and calculation history were checked.

6. Regression Testing

Previously available calculator features were checked again after implementing new functionalities.

9. PERFORMANCE AND MAINTAINABILITY

The application uses a lightweight calculation engine and simple Windows Forms controls.

The following practices improve maintainability and performance:

Reusable methods.
Separation of calculation and interface logic.
Limited numeric input length.
Validation before calculations.
Avoiding unnecessary repeated code.
Independent unit testing.

The calculator does not require a database or external services, keeping the application simple.

10. CHALLENGES ENCOUNTERED

During the enhancement process, the following challenges were identified:

Separating the calculation logic from the user interface.
Managing calculator states during continuous calculations.
Implementing keyboard input.
Handling invalid mathematical operations.
Maintaining calculation history.
Creating separate unit tests.
Ensuring that previous functionality continued working after refactoring.

These challenges were addressed through code restructuring, validation, and testing.

11. FUTURE ENHANCEMENTS

The application can be further improved by adding:

Scientific calculator functionality.
Square root and power operations.
Memory storage functions.
Improved calculation history with saved expressions.
Dark and light themes.
Improved decimal precision controls.
Automated UI testing.
Installer and application publishing support.
12. CONCLUSION

The final project successfully demonstrates the enhancement and refactoring of an existing C# Windows Forms Calculator application.

Additional features such as percentage calculation, sign conversion, keyboard support, and calculation history improve the application's usability.

The calculation logic has been separated into an independent class, making the application easier to maintain and test.

Unit testing using MSTest provides a structured way to verify the mathematical operations and error-handling functionality.

Overall, this project demonstrates practical knowledge of C# programming, Windows Forms development, code review, refactoring, error handling, unit testing, and software quality improvement.

13. REFERENCES
Microsoft Learn – C# Documentation: https://learn.microsoft.com/en-us/dotnet/csharp/
Microsoft Learn – Windows Forms: https://learn.microsoft.com/en-us/dotnet/desktop/winforms/
Microsoft Learn – Unit Testing: https://learn.microsoft.com/en-us/dotnet/core/testing/
Microsoft Visual Studio Documentation: https://learn.microsoft.com/en-us/visualstudio/

END OF FINAL PROJECT REPORT
