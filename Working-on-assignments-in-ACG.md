This tutorial will take you through the main steps required to work through the CS-440 homeworks. We are using [GitHub Classroom](https://classroom.github.com) along with Github Actions to provide Continuous Integration builds within a modern development workflow.

At any point, please feel free to reach out to the TAs through the course mailing list if anything is unclear.

## Prerequisites

- A GitHub account
- On your computer, working versions of `git`, `cmake`, and a C++ compiler (Clang, GCC or MSVC)

## 📖 Accepting the assignment

This will give you access to the base code and create a private repository where your code and reports will live.

1. [Log in](https://github.com/login) to your GitHub account.
2. Open the link starting with `https://classroom.github.com/a/...` that was provided to you on Moodle (Moodle CS440 -> Week1 -> Get Your Repository).
3. Accept the permissions required by GitHub Classroom, then click "Accept this assignment".
4. You now have a **private** repository that you will use throughout the semester to implement your coding assignments, as well as to write each homework's report. Note that this directory is empty. The following steps explain how to get the base code for the assignements.

<img src="https://user-images.githubusercontent.com/5443860/36486896-f3288a66-171f-11e8-8237-0a9a9dc2e29d.png" width="75%">
<img src="https://user-images.githubusercontent.com/5443860/36486897-f34841b2-171f-11e8-81cc-7b9efcefcd28.png" width="75%">

## ⬇️ Cloning the repository to your local machine

1. Visit your personal homework repository (not the public base one) on GitHub and click "Clone or download". Copy the provided URL.
2. On your local machine, clone your private repository with: `git clone <your repo URL>`

This will clone an empty repository. To get the base code for the assignments, you will need to
1. **Only once**: add the base repository as a new "remote":  
`git remote add upstream https://github.com/cs440-epfl/nori-base-2026.git`  (or using the SSH variant).
2. **Pull the code from the base repository**: `git pull upstream main`

The second command will also have to be run to pull changes to the base repository (e.g. code related to new homeworks). 
The base code contains several dependencies as so called "git submodules". In order to initialize them, you need to run 
`git submodule update --init --recursive` 

In case you don't want to use git on the command line, there are several visual front-ends available, such as [GitHub Desktop](https://desktop.github.com/) and [Source Tree](https://www.sourcetreeapp.com/). In any case, make sure to use _recursive cloning_ which ensures that all required dependencies are cloned as well.

Note: 
```diff
- Your repository contains your own solutions, so you should NOT make them available online in any form.
```
In particular, do NOT publicly fork the <tt>nori</tt> base project!

## 💻 Working on the assignments

Your repository is now setup, and you can start working on the homeworks. Note that **all homeworks** will use the same private repository that you just cloned.

While implementing your solutions, don't forget to commit, push, and check the build status periodically.

Every assignment requires writing a small **report**. The assignment grade depends on both your code and your report. A template file is provided in `results/homework-#/report.hml`. Please answer any text questions in the report and commit them along with the rest of your code.

## ⬆️ Submitting on Moodle

Before submitting, please double check that:

- All your changes have been committed and pushed to GitHub,
- The continuous integration build passes,
- Your report is written in `results/homework-#/report.hml`, including all renders that you want to show.

The Moodle submission simply consists of a link to a specific state of your repository. With git, each state is uniquely identified by an identifier (SHA). You can view this identifier for each commit using the `git log` command.  
For convenience, we ask you to submit a direct link to the state of your report **at a specific commit**. To do so,

1. Open your repository on the GitHub web interface. 
2. Navigate to your report: `results` > `homework-<assignment number>` > `report.html`
3. Press the `y` key on your keyboard. Note that the URL now has the form:  
`https://github.com/cs440-epfl/cs440-2026-<username>/blob/<the commit identifier>/results/homework-<assignment-number>/report.html`
4. Copy this URL and submit it on the Moodle homework page.

Note that the following cannot be accepted, as they do not uniquely identify a specific state:

- ❌   A link to a branch or tag: `https://github.com/cs440-epfl/cs440-2026-<username>/blob/master/results/homework-1/report.html`
- ❌   A link to the base repository: `https://github.com/cs440-epfl/nori-base-2026/blob/17f31bff65f3476ec3f94685b68ddafeca92b431/results/homework-1/report.html`
- ❌   A link to a specific state, but that is later overwritten and so results in a 404. You need to be extra-careful to **never rewrite the repository's history** after a submission, at the risk of loosing your submission and getting zero points.

![Screencap of the submission link process](https://user-images.githubusercontent.com/5563370/36505684-90ce70f8-1754-11e8-926e-c24e9f510302.gif)


---

👏 You're all set! 
