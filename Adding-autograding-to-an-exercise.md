### 1. Branch
- Create a branch called 'autograding'

### 2. package.json
- In case it doesn't exist, create a package.json
- Add the following scripts:
```
{
  "scripts": {
    "preinstall": "npm_config_yes=true npx github:DCI-EdTech/autograding-setup --no",
    "test": "jest"
  }
}
```

### 3. npm install
- Run `npm install`
It will install packages for testing so you can evaluate the tests that you create

**DEV mode:** The script automatically detects when you are setting up the exercise (as opposed to a student running `npm install`) by checking what org the repo was cloned from. You can force **dev mode** by adding the `--dev` option to the npx script in `preinstall`.

### 4. Write tests
- Create a `__tests__` folder
- Create test files. Create one file per exercise task. Name the files following the pattern 'tasks.*.js' (eg. tasks.1.js)
- [Write tests](https://github.com/DCI-EdTech/autograding-setup/wiki/Writing-Tests) for the tasks using jest and any additional packages needed

### 5. Evaluate tests
- Make sure all tests pass when running in the solution branch

### 6. Adapt the README
- Modify the exercise instructions for students to include the requirements for the tests to pass.
- Consider creating starter files for students to work in (eg. index.js)

### 7. Set linting stricness
- To adjust the stricness level of linting to the level of the exercise add the `--lintingStringency` option. Options are 'low', 'medium' and 'high'. Default is 'high'. See [linting levels](https://github.com/DCI-EdTech/autograding-setup/blob/main/settings/linting-levels.js) for what rules are set for each level
```
"preinstall": "npm_config_yes=true npx github:DCI-EdTech/autograding-setup --no --lintingStringency=low"
```

### 8. Submitting
- make sure that no solution code is present
- commit and push to 'autograding' branch
- Create a pull request to main and assign Maxim Werkhowski(@galymax) as reviewer