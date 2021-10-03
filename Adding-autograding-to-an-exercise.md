### 1. package.json
- In case it doesn't exist, create a package.json
- Add the following scripts:
```
{
  "scripts": {
    "preinstall": "npx github:DCI-EdTech/autograding-setup --dev",
    "test": "jest"
  }
}
```
Notice that at this point the `--dev` option is used to help with the development process.

### 2. npm install
- Run `npm install`
It will install packages for testing so you can evaluate the tests that you create

### 3. Write tests
- Create a '__tests__' folder
- Create test files. Create one file per exercise task. Name the files following the pattern 'tasks.*.js' (eg. tasks.1.js)
- Write tests for the tasks using jest and any additional packages needed

### 4. Evaluate tests
- Make sure all tests pass when running in the solution branch

### 5. Adapt the README
- Modify the exercise instructions for students to include the requirements for the tests to run.
- Consider adding a file for students to work in
