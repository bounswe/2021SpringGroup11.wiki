# What is a Version Control System?

Version control systems are a category of software tools that helps in recording changes made to files by keeping a track of modifications done to the code.

Using a version control system has various benefits to any team of software developers, including generate backups, test and experiment, keep history and track changes, collaborate and contribute.

<img src="https://user-images.githubusercontent.com/56367024/116875608-e32ad500-ac23-11eb-960c-515c5e4655db.png" width="800">

Resources:   
- https://www.geeksforgeeks.org/version-control-systems/
- https://towardsdatascience.com/version-control-101-definition-and-benefits-6fd7ad49e5f1

# What is Git?

By far, the most widely used modern version control system in the world today is Git. Git is a mature, actively maintained open source project originally developed in 2005 by Linus Torvalds, the famous creator of the Linux kernel.

<img src="https://user-images.githubusercontent.com/56367024/116877760-0acf6c80-ac27-11eb-8414-85adf20b6d6b.png" width="400">

Git is an example of a DVCS(Distributed Version Control System). Unlike CVS or Subversion which are Centralized VCS meaning that they have only one single place for the full version history of the software, in Git, every developer's working copy of the code is also a repository that can contain the full history of all changes.

In addition to being distributed, Git has been designed with performance, security and flexibility in mind.

<img src="https://user-images.githubusercontent.com/56367024/116876760-a52eb080-ac25-11eb-9990-3c8ebe55cf25.png" width="400">
<img src="https://user-images.githubusercontent.com/56367024/116876861-cd1e1400-ac25-11eb-9de3-21a341793b01.png" width="400">


Resources:
- https://git-scm.com/
- https://www.atlassian.com/git/tutorials/what-is-git
- https://www.geeksforgeeks.org/version-control-systems/
- https://www.datasciencearth.com/git-101/


# Some Fundamental Git Terms & Commands

* **Commit:**

* **Branch:**

* **Master:**

* **Repository:**

* **Fetch:**

<img src="https://user-images.githubusercontent.com/56367024/116878021-67cb2280-ac27-11eb-98f8-b80cf761e1bc.png" width="400">

`git clone <name-of-the-repository-link>`: basically makes an identical copy of the latest version of a project in a repository and saves it to your computer

`git branch <branch-name>`: creating a new branch

`git checkout <name-of-your-branch>`: switching from one branch to another

`git status`: giving information of the current branch

`git add <file>`: including the changes of the file to the next commit

`git commit -m "commit message"`: setting a checkpoint

`git push <remote> <branch-name>`: uploading your commits to the remote repo

`git pull <remote>`: getting updates from the remote repo

Resources:
- https://en.wikipedia.org/wiki/Git
- https://www.freecodecamp.org/news

# Some Git&Github Tutorials We Find Helpful


## [Understanding the Github Flow](https://guides.github.com/introduction/flow/)
This is part of the official [Github guides](https://guides.github.com/). All the Github guides are very efficient resources, though I personally found this the most helpful and the most elegant. I prefer reading organized official guides and documentations over some quick tutorial sites because they tend to overlook the main ideas and just focus on what commands to enter, for example. Actually I really like the explanations on underlying architecture of git on [this site](https://git-scm.com/book/en/v2) too, but I think this page suits here more.

### Things That I Like

- Point of view not specific to Github, applicable to git in general
- Extreme elegance, interactive infographics 
- Well-organized within other guides with each of them having an estimated study time

_[Selman Özkurt](https://github.com/SelmanB)_