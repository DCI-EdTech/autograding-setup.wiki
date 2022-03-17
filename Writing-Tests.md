## How points are assigned
- Fully solving the exercise always yields 100 points.
- Points are assigned per passed test.
- Available points per task are calculated `100 / [total number of tests]`.

## Writing Tests
- Tests need to be written for required tasks only, not for bonus tasks. If you find a bonus task is needed to determine the students understanding of the topic, turn that task into a required one (remove the 'Bonus' designation from it)
- Write tests using [Jest](https://jestjs.io/)
- Add other packages to devDependencies as needed

## Adjust assignment instructions (README.md)
- Exercise instructions for students in the `README.md` need to make clear which conditions have to be met for the tests to pass.
- Check if above is the case and if needed make the instructions more specific.
### Example
**Original Readme:**

> 1. Create a variable and assign your name

Problem: This can't be tested since we don't know the name of the variable that the student will create

**Adjusted Readme:**

> 1. Create a variable named `fullName` and assign a string with your name.

# Jest
## Structure of a test
```
describe([Task Title], () => {                  // 1. Test Suite
  test([Description of expectation], () => {    // 2. Individual Test
    expect()                                    // 3. Assertion
  })
})
```
* Any code that is not guaranteed to work every time needs to be inside the individual Test (2.) as otherwise students don't see the intended output. This needs to be done even if the same thing (e.g variable) is tested in multiple tests and it would be convenient to reuse it.
* Individual tests should incrementally evaluate the expectation and can use multiple assertions (3.) to do so. This is to gauge students understanding of different aspects of a concept.

# Instructions by module
## UIB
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

## PB
### Example
> **PB-console** [tests](https://github.com/DigitalCareerInstitute/PB-console/tree/autograding/__tests__)
>
> Additional dependencies: rewire

## SPA
### React
- `__tests__` folder needs to be in `src`
- The Autograding script will detect react exercises (if created with create-react-app) and adjust the dependencies and settings
- See the [Documentation on React Testing](https://create-react-app.dev/docs/running-tests/#testing-components)
### Example
> **SPA-component-real-component** [tests](https://github.com/DigitalCareerInstitute/SPA-component-real-component/tree/autograding/src/__tests__)

## BE
### Express
- Run the server
- test endpoints using supertest
### Example
> **BE-Express-Almost-Simple-Server** [tests](https://github.com/DigitalCareerInstitute/BE-Express-Almost-Simple-Server/tree/autograding/__tests__)
>
> Additional dependencies: supertest

## Controlling the CI
- per default on the CI `npm install` will be executed to set up the project.
### Additional commands
- In case additional commands need to run during setup, these can be specified in the `package.json` under
```
"autograding": {
  "setup": ""
}
```
### test options
- To pass options to jest, they can be added in the `package.json` under
```
"autograding": {
  "testOpts": ""
}
```
