# The azclimate2 wiki

Development guidelines for the azclimate2
simulation module within the truck climate
development environment.

![truck.svg](truck.svg)

The information is provided as a guide **for
developers** in the environment.

## What it is

**azclimate2** is a module simulating a
climate registration hub in the environment

![deployment-chain.drawio.svg](deployment-chain.drawio.svg)

## Development

Develop and test the program: the prevailing
theory of the development cycle is that when
a functionality is added, it is time for
staging, commit and push.

## Git staging, commit and push

Use the normal procedure:

1. stage updates that pertain to **one**
   functionality update using `git status`
   and `git add` on the files – note that it
   isn't required to add all files in one
   commit, if the message becomes too long
2. `git commit` with a **proper** commit
   message, that makes it easy to search in
   the repo history,
3. `git push`  after one or more commits

Note: if you only make minor updates and
don't want the entire deployment process to
run after each push, you can disable a
workflow temporarily according to the
instructions in the page [Disabling and
enabling a workflow](
https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows
). Don't forget to enable it when development
resumes!

The push sends over the commits to github.

## Github build action

