[[https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/DCI-watermark.png]]

1. <a href="#setup">Setup (Setting Up The Exercise)</a>
1. <a href="#check">Automatic Checking</a>
1. <a href="#debug">Debugging</a>


<a name="setup" />

## Setup (Setting Up The Exercise)

- Clone the repository to your local machine
- open a terminal in VS Code
- If necessary, cd into the project's directory
- run `npm install` in the project directory to install all required dependencies
- run `npm test` to run the Autograding checks on the project

<a name="check" />

## Automatic Checking

Automatic checking of your code happens during two steps:

- Commit
- Push

### On Push

After pushing to GitHub, your solution will be checked there automatically. <br> After about one minute, on the GitHub page of your repo you will see how many points the auto check assigned you for your solution.

![View in the README file](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/assignment-readme.jpg)

<a name="debug" />

## Debugging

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

