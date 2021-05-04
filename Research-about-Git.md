# What is a Version Control System?

Version control systems are a category of software tools that helps in recording changes made to files by keeping a track of modifications done to the code.

Using a version control system has various benefits to any team of software developers, including generate backups, test and experiment, keep history and track changes, collaborate and contribute.

<img src="https://user-images.githubusercontent.com/56367024/116875608-e32ad500-ac23-11eb-960c-515c5e4655db.png" width="800">

Resources:   
- https://www.geeksforgeeks.org/version-control-systems/
- https://towardsdatascience.com/version-control-101-definition-and-benefits-6fd7ad49e5f1

# What is Git?

Git is a great example of a version control system as it's an open source project that is actively maintained by many people and it's always maturing in a way. It's first developed by Linus Torvalds, the Linux kernel's creator, in 2005.   

<img src="https://user-images.githubusercontent.com/56367024/116877760-0acf6c80-ac27-11eb-8414-85adf20b6d6b.png" width="400">

Git is an example of a DVCS(Distributed Version Control System). Unlike CVS or Subversion which are Centralized VCS meaning that they have only one single place for the full version history of the software, in Git, every developer's working copy of the code is also a repository that can contain the full history of all changes. This structure allows storing your codes in multiple computer, that way you have ability to work offline, or synchronous with other people. 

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

 

## A Git&Github Tutorial We Find Helpful: [Github guides](https://guides.github.com/)
This is part of the official Github documentation. All the official Git and Github documentations are very efficient resources, though we found this the most helpful and the most elegant. One may prefer reading organized official guides and documentations over some quick tutorial sites because they tend to overlook the main ideas and just focus on what commands to enter, for example. Actually, you may also really like the explanations on underlying architecture of git on [this book](https://git-scm.com/book/en/v2) too, but ww think this page suits our purpose more. Some nice points:

- Point of view not specific to Github, applicable to git in general
- Extreme elegance, interactive infographics 
- Well-organized within other guides with each of them having an estimated study time

## Another Tutorials that Canberk suggests
[Learn Git in 15 Minutes](https://www.youtube.com/watch?v=USjZcfj8yxE)  
[Learn Github in 20 Minutes](https://youtu.be/nhNq2kIvi9s)