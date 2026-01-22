Now that you have your project cloned and your SSH keys sorted, let's look at how to properly push your work and initialize Gitflow.

Gitflow is a branching model that provides a robust framework for managing larger projects. It moves away from just using a main branch and introduces a develop branch for everyday work.

1. Initialize Gitflow Locally
==========================
Since you just cloned the repo, you need to set up the Gitflow structure. Most modern Git installations (including Git Bash on Windows) have Gitflow built-in.

In your project folder, run:

Bash
git flow init
Settings: You will be asked several questions about naming conventions. It is standard to just press Enter for every prompt to accept the defaults (main, develop, feature/, release/, etc.).

Result: You will automatically be switched to the develop branch.

2. The Standard Gitflow Workflow
=================================
Step A: Starting a New Task
Never work directly on main or develop. Instead, start a "feature" branch:

Bash
=====
git flow feature example-git-flow

This creates a branch called feature/add-login-system based on develop.


To start a new feature, run:
===============================

Bash
=====
git flow feature start example-git-flow

What this does:
================
It creates a new branch named feature/example-git-flow.

It automatically switches (checkouts) to that branch for you.

It bases this new branch off of your develop branch.

Once you make changes
========================

1) git push --set-upstream origin development

Common Next Steps
===================
Once you have run that command and finished making your code changes in that branch, here is the flow you will follow:

1. Commit your changes:
=========================

Bash
git add .
git commit -m "Describe what you did"