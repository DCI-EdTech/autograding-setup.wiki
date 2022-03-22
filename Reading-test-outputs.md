[[https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/DCI_Logo.png]]

1. <a href="#what">What Does The Test Expect?</a>
1. <a href="#expect">Where To See What The Test Expects</a>


<a name="what" />

## What Does The Test Expect?

There can be multiple tests for a single task in the exercise.
For example, the task in a UIB exercise
> Create an orange header

Would be evaluated in the tests:
> - Does the header exist?
> - Is the header on top?
> - Does the header span the width of the page?
- Each individual test can fail and
- All tests for a task need to pass for the solution to be accepted

<a name="expect" />

### Where to see what the test expects

#### In the README.md file after Pushing a New Commit

![View in the README file](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/assignment-readme.jpg)

#### In the output of a local test run

you will see the test definitions

![test expects](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/test-log2.jpeg)
