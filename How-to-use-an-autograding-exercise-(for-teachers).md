Assigning an exercise with autograding to students requires no additinal steps nor a different setup.

> [Intro video](https://youtu.be/RACqJt5YJJQ)
>
> [![intro video](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/video.jpg)](https://youtu.be/RACqJt5YJJQ)

### 1. Use Template
- Use a template from the [DCI exercises collection](https://github.com/DigitalCareerInstitute/web-dev-v3-curriculum)

![Use template](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/template.jpg)
- create a repo in the class organization

![Class organization repo](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/org-repo.png)

### 2. Make the new repo a template
![Class repo template](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/class-template.jpg)

### 3. Create GitHub Classroom exercise
- In the [GitHub Classroom](https://classroom.github.com/) of your class create a new assignment

![Create new exercise](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/assignment.jpg)
- Set a title

![Set title](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/assignment-title.JPG)
- Select the template repository you created in steps 1. and 2. by pasting the path of the repo

![Set template](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/assignment-template.JPG)
- Don't set up any tests, the setup is already included in the template repository

![No tests](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/assignment-grading.JPG)

### 4. Instruct students
- Students need to run 'npm install' after cloning in order for autograding to work

## Tracking students progress
Overview of autograding results on the dashboard of the exercise

![Exercise dashboard](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/assignment-dashboard.jpg)

## Viewing test results
- Open test result of a student

![test button](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/assignment-test.jpg)
- Navigate to test log

![test log](https://github.com/DCI-EdTech/autograding-setup/raw/main/assets/test-log.jpg)

See [reading test outputs](https://github.com/DCI-EdTech/autograding-setup/wiki/Reading-test-outputs)

## What is checked?
### Linting
- When students commit, their code will be linted. When linting doesn't pass, the commit will be canceled.
- The linting strictness is set in the package.json of an exercise, by the `--lintingStringency` option in the `preinstall` script
- The settings for each linting level can be found [here](https://github.com/DCI-EdTech/autograding-setup/blob/main/settings/linting-levels.js)
- Feel free to adjust the linting level to the needs of your class

### Tests
- After pushing, automated tests included in the exercise repo will run on the GitHub CI
- For each passed test file, points are given to the student.
- Points are visible
  - on the dashboard of the exercise on GitHub classroom
  - in the README of the students exercise repo

## Improve performance
To shorten the installation time of exercises on student machines, most required packages are included in the setup script(install.sh) for DCI student laptops, so they should be present on student machines.

- In case those packages are not preinstalled on a students machine, it's recommended to run `npm i -g eslint eslint-config-airbnb-base eslint-plugin-import eslint-plugin-node eslint-plugin-promise husky jest  lint-staged`