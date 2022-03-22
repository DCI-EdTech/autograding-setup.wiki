[[https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/DCI_Logo.png]]

1. <a href="#how">How Points are assigned</a>
1. <a href="#test">Writing Tests</a>
1. <a href="#adjust">Adjust Assignment Instructions (README.md)</a>
1. <a href="#jest">Assertion Libraries, i.e Jest</a>
1. <a href="#module-1">Instructions By Module
    - <a href="#module-1">UIB: User Interface Basics</a>
    - <a href="#module-2">PB: Programming Basics</a>
    - <a href="#module-3">SPA: Single Page Application</a>
    - <a href="#module-4">BE: Backend</a>
</a>
1. <a href="#ci">Controlling the CI</a>


<a name="how" />

## How Points are assigned
- Fully solving the exercise always yields 100 points.
- Points are assigned per passed test.
- Available points per task are calculated 100 / [total number of tests].

<a name="test" />

## Writing Tests

-Tests need to be written for required tasks only, not for bonus tasks. If you find a bonus task is needed to determine the students understanding of the topic, turn that task into a required one (remove the 'Bonus' designation from it).
-Write tests using Jest.
-Add other packages to devDependencies as needed.

<a name="adjust" />

## Adjusting Assignment Instructions (README.md)

-Exercise instructions for students in the README.md need to make clear which conditions have to be met for the tests to pass.
-Check if above is the case and if needed make the instructions more specific.

#### Example:
            Original README.md:
            ``` Create a variable and assign your name ```
            Adjusted README.md:
            ```Create a variable named fullName and assign it a string with your name as a value. ```

<a name="jest" />

## Assertion Libraries, i.e Jest
#### Structure of a test anatomy:
```
describe([Task Title], () => {                  // 1. Test Suite
  test([Description of expectation], () => {    // 2. Individual Test
    expect()                                    // 3. Assertion
  })
})
```
* Any code that is not guaranteed to work every time needs to be inside the individual Test (2.) as otherwise students don't see the intended output. This needs to be done even if the same thing (e.g variable) is tested in multiple tests and it would be convenient to reuse it.
* Individual tests should incrementally evaluate the expectation and can use multiple assertions (3.) to do so. This is to gauge students understanding of different aspects of a concept.

<a name="module-1" />

## Instructions By Module

### UI Basics

### Example
> **UIB-box-model-navigation-and-footer** [tests](https://github.com/DigitalCareerInstitute/UIB-box-model-navigation-and-footer/tree/autograding/__tests__)
>
> Additional dependecies: jest-puppeteer, puppeteer

When using **puppeteer** add the following to `package.json`:
```
"autograding": {
  "setup": "cd ./node_modules/puppeteer && npm run install"
}
```


<a name="module-2" />

### Programming Basics

### Example
> **PB-console** [tests](https://github.com/DigitalCareerInstitute/PB-console/tree/autograding/__tests__)
>
> Additional dependencies: rewire

<a name="module-3" />

## Single Page Application (SPA)

### React
- `__tests__` folder needs to be in `src`
- The Autograding script will detect react exercises (if created with create-react-app) and adjust the dependencies and settings
- See the [Documentation on React Testing](https://create-react-app.dev/docs/running-tests/#testing-components)
### Example
> **SPA-component-real-component** [tests](https://github.com/DigitalCareerInstitute/SPA-component-real-component/tree/autograding/src/__tests__)

<a name="module-4" />

## Backend (BE)

### Express
- Run the server
- test endpoints using supertest
### Example
> **BE-Express-Almost-Simple-Server** [tests](https://github.com/DigitalCareerInstitute/BE-Express-Almost-Simple-Server/tree/autograding/__tests__)
>
> Additional dependencies: supertest

<a name="ci" />

## Controlling the CI
- per default on the CI `npm install` will be executed to set up the project.

### Additional Commands
- In case additional commands need to run during setup, these can be specified in the `package.json` under
```
"autograding": {
  "setup": ""
}
```
### Test Options
- To pass options to jest, they can be added in the `package.json` under
```
"autograding": {
  "testOpts": ""
}
```
