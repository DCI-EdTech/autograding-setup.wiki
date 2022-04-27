[[https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/DCI_Logo.png]]

1. <a href="#branch">Branching out || Creating a Branch</a>
1. <a href="#track">Tracking Exercise Pool</a>
1. <a href="#howT">Dependencies & Script&#8217;s</a>
1. <a href="#linting">Linting</a>
1. <a href="#test">Writing Tests</a>
1. <a href="#submit">Submitting For Code Review</a>

<a name="branch" />

## Creating Branche&#8217;s

- Create two branches called 'autograding' and 'autograding-solution'
- 'autograding' will later be merged into 'main/master'
- 'autograding-solution' will be merged into 'solution'

<a name="track" />

## Tracking Exercise Pool

[Project board](https://github.com/orgs/DigitalCareerInstitute/projects/4)

- If Autograding is not present in an Exercise, open a new issue named 'Add autograding' 
- assign yourself
- Add it to the Project&#8217;s Board by going to the `issue` and  under `Projects` selecting `Autograding Tests`

<a name="track" />

## Dependencies & Script&#8217;s

### i. package.json
- In case it doesn't exist, create a package.json
- Add the following scripts:
```
{
  "scripts": {
    "preinstall": "npm_config_yes=true npx github:DCI-EdTech/autograding-setup --no",
    "test": "jest"
  },
  "devDependencies": {
    "jest": "^26.6.3"
  }
}
```
### ii. npm install
- Run `npm install`
> It will install packages for testing so you can evaluate the tests that you create
>
> After installation is complete, the `preinstall` script is removed from the package.json
> - To run the preinstall script again, run `npm_config_yes=true npx github:DCI-EdTech/autograding-setup --no` followed by `npm install` in the terminal.

**DEV mode:** The script automatically detects when you are setting up the exercise (as opposed to a student running `npm install`) by checking what org the repo was cloned from. You can force **dev mode** by adding the `--dev` option to the npx script in `preinstall`.

<a name="linting" />

## Setting Linting Strictness

- To adjust the stricness level of linting to the level of the exercise add the `--lintingStringency` option. <br> Options are 'low', 'medium' and 'high'. Default is 'high'. See [linting levels](https://github.com/DCI-EdTech/autograding-setup/blob/main/settings/linting-levels.js) for what rules are set for each level
```
"preinstall": "npm_config_yes=true npx github:DCI-EdTech/autograding-setup --no --lintingStringency=low"
```

<a name="test" />

## Writing Tests

- Create a `__tests__` folder
- Should the Project contain an `src` directory, create the `__tests__` folder inside the `src` directory
- Create test files. Name the files following the pattern 'tasks.*.js' (eg. tasks.1.js)
- [Write tests](https://github.com/DCI-EdTech/autograding-setup/wiki/Writing-Tests) for the tasks using jest and any additional packages needed

<a name="submit" />


### 8. Submitting For Code Review

- make sure that no solution code is present in the 'autograding' branch
- commit and push to 'autograding' branch
- Create a pull request from 'autograding' to main and assign Maxim Werkhowski(@galymax) as reviewer
- Merge the changes you made into the 'autograding-solution' branch
- Create a pull request from 'autograding-solution' to 'solution'