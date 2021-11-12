## Setting up the exercise
- clone the repository to your machine
- open a terminal in VS Code
- If necessary, cd into the project directory
- run `npm install` in the project directory

## Automatic checking
Automatic checking of your code happens during two steps:
- commit
- push

### Coding style (commit)
When you commit, your coding style will be automatically checked and you will receive warnings in the terminal if it doesn't match the [rules](https://github.com/airbnb/javascript)

### Solution evaluation (push)
After pushing to GitHub, your solution will be checked there automatically. After about one minute, on the GitHub page of your repo you will see how many points the auto check assigned you for your solution.

### Debugging
When you don't receive all available points, there are two ways to find out, what part of your solution didn't satisfy the automatic check:

See [reading test outputs](https://github.com/DCI-EdTech/autograding-setup/wiki/Reading-test-outputs)

- **run the tests locally**
  - Run `npm test` and check the output in the terminal
- **check the output on your GitHub repo**
  - Go to the GitHub page of your repo
  - Go to 'Actions'
  - Click on the name of your last commit
  - Click on 'Autograding'
  - Expand the item 'Run education/autograding', it contains all logs from the automatic check.