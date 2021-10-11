### 1. Branch
- Create a branch called 'autograding'

### 2. package.json
- In case it doesn't exist, create a package.json
- Add the following scripts:
```
{
  "scripts": {
    "preinstall": "npm_config_yes=true npx github:DCI-EdTech/autograding-setup --no --dev",
    "test": "jest"
  }
}
```
Notice that at this point the `--dev` option is used to help with the development process.

### 3. npm install
- Run `npm install`
It will install packages for testing so you can evaluate the tests that you create

### 4. Write tests
- Create a `__tests__` folder
- Create test files. Create one file per exercise task. Name the files following the pattern 'tasks.*.js' (eg. tasks.1.js)
- Write tests for the tasks using jest and any additional packages needed

### 5. Evaluate tests
- Make sure all tests pass when running in the solution branch

### 6. Adapt the README
- Modify the exercise instructions for students to include the requirements for the tests to run.
- Consider creating a file for students to work in

### 7. Set linting stricness
- To adjust the stricness level of linting to the level of the exercise add the `--lintingStringency` option. Options are 'low', 'medium' and 'high'. Default is 'high'. See [linting levels](https://github.com/DCI-EdTech/autograding-setup/blob/main/settings/linting-levels.js) for what rules are set for each level
```
"preinstall": "npm_config_yes=true npx github:DCI-EdTech/autograding-setup --no --lintingStringency=low"
```

### 8. Submitting
- Remove the `--dev option` from the 'preinstall' script
```
"preinstall": "npm_config_yes=true npx github:DCI-EdTech/autograding-setup --no --lintingStringency=low"
```
- make sure that no solution code is present
- commit and push to 'autograding' branch
- Create a pull request to main and assign Maxim Werkhowski(@galymax) as reviewer