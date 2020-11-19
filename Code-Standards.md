This section contains a short description of the code standards used in this project.
The group has tried to combine the best practices from typescript and react.

## Comment Conventions
The team tries not to write comments and focus on self-explanatory code. For complicated functions or deviations from a best-practice, comments or similar documentation should be provided to give context.

## Filename conventions
All files will be named using [camelCase](https://en.wikipedia.org/wiki/Camel_case), where all letters are lowercase, and the first letter of each word is uppercase, except for the first letter, which is always lowercase. 
The filenames should self-explanatory.

## React conventions
The project is written using functional components, arrow syntax, and hooks. 
All components should be default exported at the bottom of the component.

### Component name conventions
Components should be named using [PascalCase](https://techterms.com/definition/pascalcase), where each character is lowercase, except for the first letter in each word. The names should be self-explanatory and yet as short as possible.

## Typescript
Use arrow syntax for functions.
Interfaces and constants are defined in the file where they belong unless shared between several components/methods, which are stored in interfaces.ts or constants.ts.

## React-bootstrap:
The project tries to use react-bootstrap components to speed up development.

## Redux:
All redux-files are stored in the "store"-folder. Each page that uses redux has its own folder inside the "store"-folder containing all redux files for that page.  
"pageName"Actions.ts contains all actions, action creators, action types, etc.
"pageName"Reducer.ts contains the reducer, its interface, and initialState.

## Tests:
All tests are placed inside the folder "\_\_tests\_\_". The test files should have the same name as the file it tests + .test.ts (Example: interfaces.test.ts).
All tests should be wrapped in a "describe".
All functions should be unit tested, and all components should be snapshot tested. ."


