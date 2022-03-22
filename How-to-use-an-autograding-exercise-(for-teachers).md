[[https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/DCI_Logo.png]]

1. <a href="#what">What Is Autograding For?</a>
1. <a href="#how">How To Use An Autograding Exercise(For Teachers)</a>
1. <a href="#howT">How Are The Tests Triggered</a>
1. <a href="#track">Tracking Student&#8217;s Progress</a>
1. <a href="#viewing">Viewing Test Results</a>

<a name="what" />

## What Is Autograding For?

Autograding is setup to help teacher&#8217;s automatically check a student&#8217;s work for an assignment on GitHub Classroom.<br>
We have configured tests for each exercise repository from DCI&#8217;s exercise pool, and the tests run immediately every time a student pushes to an assignment repository on GitHub The student can view the test results, make changes, and push to see new results.

<a name="how" />

## How To Use An Autograding Exercise?

> [![intro video](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/video.jpg)](https://youtu.be/RACqJt5YJJQ)

- Assigning an exercise with autograding to students requires no additinal steps nor a different setup.

### 1. Use Template
- Use a template from the [DCI exercises collection](https://github.com/DigitalCareerInstitute/web-dev-v3-curriculum)

![Use template](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/template.jpg)


### 2. create a new Repository in the class organization
- Set the repository name
![Class organization repo](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/org-repo.png)

### 3. Make the new repo a template
- Navigate to settings and mark the new repository as a template
![Class repo template](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/class-template.jpg)

### 4. Create GitHub Classroom exercise
- In the [GitHub Classroom](https://classroom.github.com/) of your class create a new assignment

![Create new exercise](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/assignment.jpg)
- Set a title for the assignment

![Set title](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/assignment-title.JPG)
- Select the template repository you created in step 1 and 2. by pasting the path of the repository

![Set template](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/assignment-template.JPG)
- Don't set up any tests, the setup is already included in the template repository 
- Enable github's classroom feedback for Pull requests
- Click 'Create assignment' to finish the setup

![No tests](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/assignment-grading.JPG)

<a name="howT" />

## How Are The Tests Triggered?

After pushing, automated tests included in the exercise repo will run on the GitHub CI.
For each passed test file, points are given to the student.
Points are visible on the dashboard of the exercise on GitHub classroom and
in the README of the students exercise repo.

<a name="what" />

## Tracking students progress
- An Overview of the Autograding results can be found on the dashboard of the exercise on GitHub&#8217;s classroom
- Click on the 'View test' button for further details to examine where the student might have made mistakes

![Exercise dashboard](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/assignment-dashboard.jpg) 

<a name="viewing" />

## Viewing Test Results

- The README file contains an Overview of the autograding results

![View in the README file](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/assignment-readme.jpg)
- Further details on the test results can be found by clicking on 'Results Details' in the README file or by Navigating to the 'Actions tab'
![test button](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/test-log.jpg)

- By Clicking on 'Autograding' Exact details of the What passed/failed the check can be seen(as seen on the image below)
- (If Needed) Autograding Script can be Re-run by clicking on 'Re-run jobs' button
- See [reading test outputs](https://github.com/DCI-EdTech/autograding-setup/wiki/Reading-test-outputs) for more details!
![test log](https://github.com/DCI-EdTech/autograding-setup/raw/wiki-update/assets/test-log2.jpeg)