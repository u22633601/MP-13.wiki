# Here we shall provide coding guidelines

## Frontend
### Naming Conventions
Utilize appropriate naming conventions such that they are readable and promote clean code
Names of functions should describe the purpose of said function
When naming Components ensure that they are in Pascal case like “SelectButton”, “Dashboard”. This ensures that components differ from default JSX element tags
Functions that have been defined inside components should be in Camel case, for example ‘getApplicationData()’, ‘hideText’.
Constant fields that are set globally should be in capital letters only. For example const PI = “3.14”
### Comments
During the development of the software application, utilize comments to explain the functionality of methods/functions. This will ensure that when collaborating with other team members, each member working will understand.
After testing is completed and functions(with comments) have passed all tests, comments are to be removed. Ensure that all console.log and any debugging code has been removed as well.
### Utilize Destructing to Get Props
This feature in JavaScript functionality allows one to easily extract the form data and assign your variables from the object or array.  Thus, promoting better writability 
This ensures that code is cleaner and promotes better readability. 
Example: const {firstName, lastName, city } = employee;
### Make use of propTypes for Type Checking and to Prevent Errors
Utilization of propTypes will help with type checking for the props that are passed to a component which helps preventing bugs.
They ensure that correct datatype is passed for each prop. Ensures that a value is passed, set default values and acts ad a validator to make sure that components receives valid data.

## Backend