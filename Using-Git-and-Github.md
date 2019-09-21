## What is git?
Git is how we don't lose our code and how we can all work on the same things without getting in each others' way. Git is a version control system (VCS).
Here's a good article about how git works:https://git-scm.com/book/en/v1/Getting-Started-Git-Basics

## What is Github?
Github is a remote for git, it's a convenient way for us to use git and manage all of our projects in one place. It also has tools for code review, keeping track of issues, and managing our team. 

## Getting started
1. in terminal type `git config --global user.email "youremail@uottawa.ca"`
2. type `git config --global user.name "Firstname Lastname"`
3. type `cat ~/.ssh/id_rsa.pub`
  - if the output is `cat: /Users/buzulio/.ssh/id_rsa: No such file or directory`
    - type `ssh-keygen -t rsa -b 4096 -C "your_email@uottawa.ca"`
    - type `cat ~/.ssh/id_rsa.pub` again after it's done and copy the output
4. go to https://github.com/settings/keys and click on New SSH Key in the top right
5. call the key whatever you want and copy the output from `3.` there

## Your First Contribution
1. go to the folder where you're going to keep all of the rocket things (if you set up that alias you can just type `rocket` in your terminal 
2. go to the [code](https://github.com/uorocketry/onboarding) for this repo 
3. click on `clone or download` and select `clone with ssh`
4. copy the link from your browser
5. in your terminal in the rocket folder type `git clone <link>`. you should see the code downloading to the folder 
6. type `cd onboarding` to navigate into the folder
7. open a new branch with `git checkout -b <your-branch-name>`
7. open the folder in your text editor and make a copy of the file `code/buzuloiu.c` and rename it to your name
8. edit the file to say `my name is <your name>`
9. in the terminal type `git status`. You should see your file in red
10. add your file with `git add .` 
11. commit your file with `git commit -m "some message about your changes"`
12. push your changes with `git push origin branch-name`

## Getting your change reviewed 
1. go to https://github.com/uorocketry/onboarding/pulls
2. create a new pull request for your branch 
3. add the `software-reviewers` team to the reviewers for your changes 
4. after it's approved by 2 people click `merge`
