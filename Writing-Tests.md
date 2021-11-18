## How points are assigned
- Fully solving the exercise always yields 100 points.
- Points are assigned **per passed test file**. That means if you created:

> 4 test files for evaluating the tasks of the exercise:
>
> = the student can achieve 25 points for passing all tests in one test file and
>
> = 100 points for the 4 test files in total.

- By implication this means that no points are assigned for a task if a single test of the relevant test file fails
- The 100 total points are automatically divided equally between the test files

### Example test file structure
```
|
|...__tests__
|   |    tasks.1.js -> 25 points
|   |    tasks.2.js -> 25 points
|   |    tasks.3.js -> 25 points
|   |    tasks.4.js -> 25 points

                     = 100 points total
```

## Writing Tests
- Create one file per exercise task

![test files](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/tasks.png)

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

# Instructions by module
## UIB
### Example
> **UIB-box-model-navigation-and-footer** [tests](https://github.com/DigitalCareerInstitute/UIB-box-model-navigation-and-footer/tree/autograding/__tests__)
>
> Additional dependecies: jest-puppeteer, puppeteer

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
