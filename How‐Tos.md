If you are new to our lab or to any of the tools referenced in this document, this page is intended for you. It provides a concise introduction to each section and serves as a starting point for learning many of the tools commonly used within the lab.

# GitHub

## GitHub access
Please ensure that you have a GitHub account registered with your UNIGE email address (alternatively, you may add your UNIGE email address to an existing GitHub account). Once your GitHub account is properly configured, share your GitHub username and request access to the lab’s GitHub organization by contacting rupal.saxena@unige.ch or indrit.begue@unige.ch. Once you have the access, you should see all the lab repositories on [link](https://github.com/orgs/unige-begue-lab/repositories).

## Why we use GitHub?
Our lab use GitHub as it provides a centralized, version-controlled platform for managing code and collaborative projects. It enables seamless teamwork, transparency, and reproducibility across research activities. GitHub also ensures secure backup, easier sharing, and long-term maintenance of codebases and documentation.

## New to GitHub?
If you are not familiar with GitHub, please refer to the following tutorial to ensure that you become comfortable using the platform: [click here](https://www.w3schools.com/git/default.asp?remote=github). Following are most important todos of GitHub:

### Creating a new repository
To create a new repository, click on _New repository_ [here](https://github.com/orgs/unige-begue-lab/repositories). Shown below is an example:
<img width="598" height="609" alt="Screenshot 2025-11-18 at 12 13 57" src="https://github.com/user-attachments/assets/20fc799e-db71-4344-8a5d-4fab58e29be1" />

Then click on _Create repository_. 

### Become collaborator in already existing repository
If you are part of unige-begue-lab organization on GitHub, you should already see all the repositories of all lab members. If you don't, please send an email on rupal.saxena@unige.ch or indrit.begue@unige.ch.

### Clone a repository
When you create a repository on GitHub or wanna use the pre-existing repository, it exists as a remote repository. You can clone your repository to create a local copy on your computer and sync between the two locations.

<img width="558" height="778" alt="Screenshot 2025-11-18 at 11 34 39" src="https://github.com/user-attachments/assets/3e6b75b8-9c5a-4d81-bae0-d652599c5860" />

<img width="735" height="406" alt="Screenshot 2025-11-18 at 11 34 53" src="https://github.com/user-attachments/assets/68158150-ecdf-46a9-9de6-42847729acc9" />

### Git status
_git status_ is the most important command in entire GitHub. This command is friend. It helps you track down what's going on in your local GitHub repository. It outputs the current state of your local GitHub repository. 

### Branches of Github
Branches allow you to develop features, fix bugs, or safely experiment with new ideas in a contained area of your repository.

You always create a branch from an existing branch. Typically, you might create a new branch from the default branch of your repository. You can then work on this new branch in isolation from changes that other people are making to the repository. A branch you create to build a feature is commonly referred to as a feature branch or topic branch. For more information, see [Creating and deleting branches within your repository](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-and-deleting-branches-within-your-repository).

You can also use a branch to publish a GitHub Pages site. For more information, see [What is GitHub Pages?](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages).

You must have write access to a repository to create a branch, open a pull request, or delete and restore branches in a pull request. For more information, see [Access permissions on GitHub](https://docs.github.com/en/get-started/learning-about-github/access-permissions-on-github).

**To create a new branch from your terminal:**
```
git checkout -b feature/NEW_FEATURE_NAME_YOU_ARE_WORKING_ON 
```

**To switch between two branches from your terminal:**

First check which branches are available in your local machine:
```
git branch  
```
The branch name which has * on it, is your current branch. Checkout to new branch using following command:
```
git checkout NAME_OF_BRANCH_YOU_WANNA_CHECKOUT_TO
```
Use following command to verify if you have successfully checked out to desired branch:
```
git status
```
If this command mentions the name of the branch you wanna checkout, bravo, you have successfully changed a git branch in your local machine. If you are facing any issue, please pay close attention to git status! Maybe you have some uncommitted changes which is stopping you from changing the branch.

### Git add, commit, push
Let's assume you have new file of code which you wanna add to remote GitHub repository. Follow the following procedure:

First check the status of your repository:
```
git status
```
Github tracks every file, which means, if you have this new file in your local github setup, you should see it in the output of _git status_ command.
```
git add FILEPATH_AS_SHOWN_IN_GIT_STATUS
```
Just adding is not enough for you to push to remote repository. GitHub require you to commit to your changes. When you commit, you also leave a message such that you can see your message on remote github repository. Use the following command:

```
git commit -m "YOUR COMMIT MESSAGE"
```
Once you committed your changes, it's finally time to push those changes in remote repository. Use the following command:
```
git push
```
Make sure to check the pushed changes in your remote repository for verification.

_Side Note: You can add multiple files at the same time, then commit all of them together, and push them together._ 

### Git pull
There might be situations when your remote repository is ahead of your local repository. Always make sure, that your local repository is up to date with remote repository. To do so, please use the following command:
```
git pull
```

### Dos and Don'ts

**Dos:**

* Use clear naming conventions. Branches: feature/<short-description>, bugfix/<short-description>. Commits: start with a verb, e.g. Add data loader for MRI scans. Repos: lowercase-with-hyphens (data-preprocessing, model-training).
* Work with branches and Pull Requests instead of pushing directly to main.
* Write useful commit messages (what + why, not just “update”).
* Use Issues & Discussions for tracking tasks and sharing ideas.
* Document your code (README, comments, usage examples).
* Use .gitignore for temporary files, data files, build outputs, and credentials.
* Ask for code reviews from teammates before merging.

**Don'ts**

* Never push large datasets, binaries, or raw experiment outputs directly into repos. Store them in approved data storage (e.g., lab server, shared drive, Zenodo).
* Don’t commit API keys, passwords, or secrets — use environment variables and .env files (never committed).
* Don’t rewrite main history (no git push --force on protected branches).
* Don’t leave long-lived feature branches unmerged without updates.
* Don’t ignore open Issues/PRs — keep the backlog tidy.

### Author's note
- 💡 _If you prefer using SSH instead of HTTPS when cloning a repository, just be extra careful — please don’t ever upload your private SSH key to GitHub!_
- 💡 _Our GitHub space is shared by everyone in the lab, so let’s keep it tidy, collaborative, and welcoming for all._
- 💡 _Please make sure others in the lab can easily reproduce your work. If you use a specific environment or Docker setup, it really helps to include those files in the repository._
- 💡 _Try to keep a clear README in every project you work on! Future you will be very grateful!_
- 💡 _GitHub can feel overwhelming at first, but once you get comfortable with it, it really becomes an amazing tool. You’ve got this :)_

# Data Labeling Tool
Data labeling is the process of identifying raw data—such as images, text files, videos, or audio—and adding informative, meaningful tags or annotations to provide context, allowing a machine learning (ML) model to learn from it. In essence, it is the method of "teaching" an AI system by telling it what the input data represents, which allows the model to map inputs to desired outputs in supervised learning.
This process is a critical preprocessing step in machine learning, often called "ground truth," as it acts as the benchmark for accuracy in AI systems. Labelled data is also useful incase of evaluating a model performance. In our lab, we utilize Label Studio tool to label data.

Shown Below are some options Label Studio provides for different types of data:

<img width="650" alt="image" src="https://github.com/user-attachments/assets/2e4e07b0-b24e-44ea-8330-b2ba55f5e748" />

Label Studio is an open-source data labeling tool that can be installed locally, so you do not need to rely on online platforms that require uploading sensitive data to external websites. It supports a wide range of data types, includes advanced labeling features, and allows the creation of custom labeling interfaces. It is well documented, user-friendly, and free to use.

## How to Setup Label Studio in you computer?

Please follow the steps shown below:

<img width="650" alt="image" src="https://github.com/user-attachments/assets/05080954-9368-4c8d-a4ba-0a8f717981ca" />

Full documentation of Label Studio: [click here](https://labelstud.io/guide/quick_start)

## How to create a new project and add custom features in Label Studio?

After installing Label Studio (as shown above), follow these steps to create a new project and add custom features.

1. Create New Project

<img width="650" alt="image" src="https://github.com/user-attachments/assets/c341ca8c-eb50-4ac3-b5e2-87537c269392" />


2. Enter the project name and description.

<img width="650" alt="image" src="https://github.com/user-attachments/assets/81e84a1e-acdc-4ab0-9f0d-12048c3c1ef2" />

3. Navigate to Labeling Setup and click Custom Template 

<img width="650" alt="image" src="https://github.com/user-attachments/assets/dd67b5a3-c4f2-4e08-881a-bbc4333b95f9" />

<img width="650" alt="image" src="https://github.com/user-attachments/assets/d9430772-56b5-47e9-826a-2bae194fe79f" />

4. Update the custom template (an example for eye blink labeling is shown below)

<img width="650" alt="image" src="https://github.com/user-attachments/assets/63e12aef-f203-446f-b4be-1973b9ba8285" />

5. Project is now ready to upload data

<img width="650" alt="image" src="https://github.com/user-attachments/assets/a1e11778-23b8-4283-bece-2dc0f39c2127" />

6. UI once data is uploaded to label

<img width="650" alt="image" src="https://github.com/user-attachments/assets/53b4dd49-c97c-44c4-90cd-9edf0ae37d7d" />

7. Label the data using the tool

<img width="650" alt="image" src="https://github.com/user-attachments/assets/f5981bd5-4cd4-4a9c-abb4-238311aa37de" />

8. Export the labels 

<img width="650" alt="image" src="https://github.com/user-attachments/assets/182d2828-a14a-43b6-85d8-34e17d3c8bb6" />

# Lab Server
A dedicated lab server like begue-ai-server is designed to handle computationally intensive tasks, such as training, testing, and running (inference) AI models. It is also useful for running large-scale data processing and heavy analytical workloads that would be slow or impractical on personal machines. To get IP, username, and password of Lab Server, contact Rupal Saxena or Indrit Bègue.

## Connect to Lab Server
Once you have username, IP, and password, you can connect to Lab Server in 2 ways:

- Directly from Desktop: Use your password to connect to Lab Server directly from Desktop in Lab.

- SSH for your daily usecases: For your daily usecases, connect using SSH:
```
ssh username@IP_OR_SERVER_NAME
```

When logging in from a new device for the first time, you will need the IP of the server. After your first login, you can avoid using the IP every time by setting up an SSH alias:

Edit your SSH config file:
```
vim ~/.ssh/config
```

Add the following:
```
Host begue-ai-server
    HostName IP_ADDRESS
    User username
```
exit vim.

Now you can simply connect to server using:
```
ssh begue-ai-server
```

## Install Conda in Server

Download and install Miniconda:
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
```
Follow the installation steps and allow initialization when prompted. Then reload your shell:
```
source ~/.bashrc
```
Verify installation:
```
conda --version
```
Create and activate a new environment:
```
conda create -n name_of_ur_new_conda_env python=3.11
conda activate name_of_ur_new_conda_env
```

## How can I work with pre-existing code from GitHub in Server?

Git is already installed on the server, so you do not need to install it yourself. Use the following command to clone a repository from GitHub:
```
git clone https://github.com/username/repository.git
```

Make your changes locally in the server and push them back to GitHub when ready:
```
git add .
git commit -m "your message"
git push
```

## How to write codes directly in Server?
One of the most efficient ways to work is to write and edit code directly on the server instead of copying files from your local machine.
For example, if you are using Visual Studio Code: 
- Install the Remote - SSH extension
- Connect to the server directly from VS Code.

This allows you to:
- Write new code
- Edit existing files
- Manage directories
all directly on the server with a full development interface.

## Mount NASAC
Mount NASAC database to the server when working with databases in NASAC:
```
gio mount smb://nasac-m2.isis.unige.ch/m-BegueLab
```
This command will ask for credentials as shown below, please enter your UNIGE credentials for authentication:
```
Authentication Required
Enter user and password for share “m-beguelab” on “nasac-m2.isis.unige.ch”:
User [saxena]: ENTER_UNIGE_USERNAME
Domain [WORKGROUP]: ISIs
Password: ENTER_UNIGE_PASSWORD
```
Verify if it's successfully mounted using the following command:
```
gio mount -l
```
The mounted data will be available at the following path: "/run/user/$(id -u)/gvfs/smb-share:server=nasac-m2.isis.unige.ch,share=m-beguelab". Navigate to the data path using:
```
cd /run/user/$(id -u)/gvfs/smb-share:server=nasac-m2.isis.unige.ch,share=m-beguelab
```

## How can I monitor CPU and GPU usage in server?
Monitoring running processes is very useful, especially in a shared environment.

To monitor CPU usage and active processes:
htop
To monitor GPU usage:
nvidia-smi -l 1
These tools help you:


Track your jobs


Check server load


See what other users are running



I am running a code but I don't wanna stay connected to server the whole time, what should I do??
When running long processes or transferring data, you don’t need to stay connected to the server continuously.
Use tmux, a terminal multiplexer that allows you to run sessions in the background:
tmux
Run your code inside tmux, then detach:
Ctrl + B, then D
You can safely disconnect from the server, and your process will keep running.
To return later:
tmux attach














# Lab Server
A dedicated lab server like begue-ai-server is designed to handle computationally intensive tasks, such as training, testing, and running (inference) AI models. It is also useful to run computationally heavy analysis. To get IP, username, and password of Lab Server, contact Rupal Saxena or Indrit Bègue. 

## Connect to Lab Server
Once you have username, IP, and password, you can connect to Lab Server in 2 ways:
1. Directly from Desktop: Use your password to connect to Lab Server directly from Desktop in Lab.
2. Ssh for your daily usecases: For your daily usecases ssh to begue-ai-server. 
```
ssh username@IP_OR_SERVER_NAME
```
When logging from a new device for the first time, you will need IP of server. After your first login, you can avoid using IP everytime by setting up 

## Install Conda in Server

## How can I work with pre-existing code from GitHub in Server?
Git is already installed in server. You don't need to install it yourself. Use git clone command to clone GitHub repository you wanna work on. Push to GitHub any changes you made in the code. 

## How to write codes directly in Server?
One of the most useful thing to do it to write codes directly on Server instead of copying everything from local machine. For example if you are using Visual Studio Code, you can download remote ssh in Visual Studio Code and connect the server directly from VS Code. Then you can easily write new code, update previous code, delete files, etc directly from Visual Studio Code. 

## Mount NASAC
Mount NASAC database to the server when working with databases in NASAC:
```
gio mount smb://nasac-m2.isis.unige.ch/m-BegueLab
```
This command will ask for credentials as shown below, please enter your unige credentials for authentication:
```
Authentication Required
Enter user and password for share “m-beguelab” on “nasac-m2.isis.unige.ch”:
User [saxena]: ENTER_UNIGE_USERNAME
Domain [WORKGROUP]: ISIs
Password: ENTER_UNIGE_PASSWORD
```
Verify if it's succesfully mounted using the following command:
```
gio mount -l
```
The mounted data will be available at the following path: "/run/user/$(id -u)/gvfs/smb-share:server=nasac-m2.isis.unige.ch,share=m-beguelab"

Navigate to the data path using the command:
```
cd /run/user/$(id -u)/gvfs/smb-share:server=nasac-m2.isis.unige.ch,share=m-beguelab
```

## How can I monitor CPU and GPU usage in server?
When running codes, monitory runs could be very useful. Monitoring is also very useful when you wanna know who else is running code in server. This can be used for user management. Use the command: ```htop``` on server from terminal to monitor commands which are running. It will also describe you CPU usage of the server. To monitor GPU usage, you can use the command ```nvidia-smi -l 1```.

## I am running a code but I don't wanna stay connected to server the whole time, what should I do??
When you are running a code or copying a data from server and you don't wanna stay connected to server anymore, you can use tmux.  

## Shared Data space for collaborative data

## MATLAB



