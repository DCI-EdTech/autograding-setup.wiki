[[https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/DCI_Logo.png]]

1. <a href="#check">Automatic Checking</a>
1. <a href="#debug">Debugging</a>


<a name="check" />

## Automatic Checking

Automatic checking of your code happens when you push to GitHub.

### On Push

After pushing to GitHub, your solution will be checked there automatically. <br> After about one minute, on the GitHub page of your repo you will see how many tasks you solved.

![View in the README file](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/assignment-readme.jpg)

<a name="debug" />

## Debugging

When not all tasks are solved, there are two ways to find out, what part of your solution didn't satisfy the automatic check:

See [reading test outputs](https://github.com/DCI-EdTech/autograding-setup/wiki/Reading-test-outputs)

- **check the Details on GitHub**
  - Go to the GitHub page of your repo
  - Go to 'Actions'
  - Click on the name of your last commit
  - Click on 'Autograding'
  - Expand the item 'Run DCI-EdTech/autograding-action', it contains all logs from the automatic check.
- **run the tests locally**
  - Run `npm install` if you haven't already
  - Run `npm test` and check the output in the terminal
