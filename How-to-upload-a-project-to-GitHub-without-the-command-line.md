![](https://cdn.pixabay.com/photo/2020/06/08/19/48/corona-5275916_1280.jpg)
GitHub is a cloud service where developers store files and collaborate on projects. GitHub interacts with the Git version control system. Today you will find out how it works. We will create a repository, add project files to it, synchronize the repository with a PC, learn how to update files, add new branches and merge them into one.

To work, you need GitHub Desktop - an application from GitHub that allows you to perform the necessary actions without the command line. This article assumes that you know about Git version control. If not, we recommend reading about it and then returning to exploring GitHub.

_Git is a local repository of code, while GitHub is a remote repository. Git and GitHub are different services that can interact or work autonomously._

## Create an account

Go to [Github](Github.com), register and verify your email address. Select the type of account: public or private. In a public account, repositories are visible to everyone, and in a private account, only to those participants to whom you yourself have opened access. By default, you switch to a free plan, which can be changed in the Pricing section. Paid plans feature enhanced security, storage size, and some special options for professional development.

Next, we recommend setting the security settings and filling out the profile - there are many IT recruiters on GitHub who, according to the information in their profile, recruit candidates for projects. Post photos and links on social networks, open access to e-mail and write about yourself: tell us about your experience, specialization, courses are taken, technology work stack and completed projects. A completed profile increases the likelihood of employment.

_When the mail is verified, you can create a repository and use all the features of GitHub_

A repository is file storage for projects. At the free plan, you can download up to 500 MB of data and create an unlimited number of repositories.

To create a repository, click on the New repository button, name the project and click Create repository. You can add a project description, make it public or private, and attach technical files:

* The README file contains a detailed description of the project so other developers can find out which repository they are looking at and why they need it.
* Gitignore allows you to save space and not upload unnecessary files to GitHub. For example, you can exclude hidden files from Mac OS.
* License adds a link to the source to the code and protects the developer's rights. The license allows you to understand how to use someone else's code correctly and whether it can be freely introduced into commercial projects.

Let's create a test repository, so we will do without a license - we will select only two additional files: README file and gitignore. If you do not yet know what to write in the README file and what to add to gitignore, leave these files empty or see the instructions in the Read the guide section.


The README file displays a short description of the project - this file is not important now, so we will not change its description. Let's change the gitignore file and make it so that it does not take into account the service folders of the operating system:

* Go to the gitignore.io website .
* We add macOS or another operating system with which you work.
* Click Create and get the required service file.
* Copy the data and transfer it to the gitignore file on GitHub.

After editing gitignore, we make a commit - we write down the fact that we have set a limit for Mac OS files in the project history.

## Transfer the remote repository to the PC

Go to desktop.github.com and download GitHub Desktop, an application that will allow you to sync a remote GitHub repository and files on your computer without a command line terminal:

* Download the application for your operating system.
* We open the application and go through authorization - you need to specify your email address and data for your GitHub account.
* The application synchronizes with the remote repository and prompts you to do one of the following: create a new repository, add a local folder from your computer to GitHub Desktop, or clone an existing repository to a folder on your computer.

We have created a test remote repository, so we will choose the third option - clone the existing repository to a computer folder.

_Once installed, GitHub Desktop will ask you to sync with your GitHub account. If there is no account, the application will offer to create one_

After cloning the repository, three tabs will appear in the workspace: Current Repository, Current Branch, and  Fetch origin.

* Current Repository  - the section allows you to switch between several repositories, track uncommitted changes ( Changes tab ) and view the history of commits ( History tab ).
* Current Branch  - this section allows you to switch between several branches of the project.
* Fetch origin  - the section updates the changes made and synchronizes the files of the local and remote repositories.

Take a look at the Current Repository section and the Changes tab. There is a window for adding commits and comments in the bottom left corner - this means that you can record every step without visiting the GitHub site.

In the screenshot, the first commit is technical, it indicates that we have created a repository. The second commit is ours - with it we edited the gitignore file. History stores all commit, and we can go back to any of them. This is insurance against unforeseen events.


## Add new files to the PC and transfer them to the remote repository

The folder with the files of our repository is stored on the desktop. To continue working, let's open the project in a code editor: you can choose any program, and GitHub Desktop suggests using Atom.

Choosing a code editor is a matter of taste. We will be working with the repository in  Visual Studio Code, a free editor from Microsoft.

Then create an HTML file, add a basic structure and look at the side menu - the HTML file is highlighted in green. This means that changes have appeared in the project and they have not yet been added to the repository on GitHub.

Let's create an HTML file, add a basic structure and look at the side menu - the HTML file is highlighted in green. This means that changes have appeared in the project and they have not yet been added to the repository on GitHub.

## Create a new branch and add the changes made to the project

Let's add an empty CSS file to the project and connect it to HTML. After that, two colours will appear in the editor menu: the HTML file will be highlighted in orange, and the CSS file will be highlighted in green. Orange means that the file is already in the remote repository and needs to be updated. Green - the file is not in the repository. Go to GitHub Desktop and add a commit for this change.

_The highlighting of files in the menu changes after adding or editing files - this is a hint so that we do not forget to update the repository_

If we open the created page in a browser, it will be several lines of text on a white background. Let's imagine this situation: we cannot change the project code, but we need to see how the page will look on a red background. To do this, add a new branch to the repository:

* Go to GitHub Desktop.
* Open the Current Branch section, click the New Branch button, write the name of the new branch and click Create New Branch.
* We return to the code editor and test the idea.

After creating a new branch, do not forget to click on  Push origin so that the changes go to the remote repository on the GitHub site.

Let's say our idea with a red background turns out to be successful and the code needs to be uploaded to the main branch. To do this, go to the GitHub site, click the Compare & pull request button and confirm the changes with the Merge pull request button . The last step is to go to GitHub Desktop, click Fetch origin and sync with the remote repository. Now the code from the additional branch got into the main branch, and the changes are on the PC and in the cloud.

