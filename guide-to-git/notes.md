### Git and GitHub: Fundamental Notes for Hackathons and Collaborative Development

### 1\. Introduction to Git

Git is a Distributed Version Control System (DVCS) used to track changes in source code and manage different versions of a software project.

It allows developers to:

* Track modifications made to files.

* Maintain different versions of a project.

* Collaborate with multiple developers.

* Restore previous versions of code.

* Work on different features independently.

* Combine contributions from multiple team members.

Example: In a hackathon, multiple developers may work on the frontend, backend, database and AI integration simultaneously. Git helps manage these contributions and combine them into a single project.

### 2\. Git vs GitHub

Git and GitHub are related but serve different purposes.

| Git                                   | GitHub                                      |
| ------------------------------------- | ------------------------------------------- |
| A version control system.             | A cloud-based development platform.         |
| Installed and used locally.           | Primarily accessed online.                  |
| Tracks changes in source code.        | Hosts Git repositories.                     |
| Manages commits and branches.         | Facilitates collaboration and code reviews. |
| Works without an internet connection. | Requires internet for remote collaboration. |

Other platforms that provide similar repository hosting and collaboration facilities include GitLab and Bitbucket.

### 3\. Important Git Terminologies

| Terminology       | Description                                                          |
| ----------------- | -------------------------------------------------------------------- |
| Repository (Repo) | A project directory tracked by Git.                                  |
| Commit            | A saved snapshot of changes in a repository.                         |
| Branch            | An independent development path within a repository.                 |
| Main              | The primary branch of a repository.                                  |
| Clone             | Creating a local copy of an existing remote repository.              |
| Fork              | Creating an independent copy of another user's repository on GitHub. |
| Push              | Uploading local commits to a remote repository.                      |
| Pull              | Fetching and integrating changes from a remote repository.           |
| Fetch             | Downloading remote changes without integrating them.                 |
| Merge             | Combining changes from different branches.                           |
| Staging           | Selecting changes to be included in the next commit.                 |
| Remote            | A reference to a repository hosted elsewhere.                        |
| HEAD              | A reference indicating the currently checked-out commit.             |
| Merge Conflict    | A situation where Git cannot automatically combine changes.          |
| Pull Request (PR) | A request to review and merge changes into another branch.           |

### 4\. Understanding the Git Workflow

Git primarily works through three stages:

* Working Directory: The location where developers create and modify project files.

* Staging Area: The intermediate area where changes are selected before committing.

* Local Repository: The location where committed versions of the project are stored.

### Basic Git Workflow

```text
       Working Directory
               |
               | git add
               v
          Staging Area
               |
               | git commit
               v
        Local Repository
               |
               | git push
               v
       Remote Repository
            (GitHub)
```

Each command performs a specific operation in the version control process.

### 5\. Essential Git Commands

### 5.1 Initial Configuration

After installing Git, configure the developer identity.

```bash
git config --global user.name "Your Name"

git config --global user.email "your@email.com"
```

To view the current configuration:

```bash
git config --list
```

### 5.2 Repository Management

Initialize a new repository:

```bash
git init
```

Initialises Git tracking in the current directory.

Clone an existing repository:

```bash
git clone https://github.com/username/repository.git
```

Downloads an existing remote repository to the local system.

Check repository status:

```bash
git status
```

Displays modified, staged and untracked files.

View remote repositories:

```bash
git remote -v
```

Displays the remote repository URLs associated with the local project.

### 5.3 Tracking and Saving Changes

Add all changes to the staging area:

```bash
git add .
```

Add a specific file:

```bash
git add filename.cpp
```

Commit staged changes:

```bash
git commit -m "Implemented login functionality"
```

Creates a snapshot of the staged changes with a descriptive message.

View commit history:

```bash
git log
```

View compact commit history:

```bash
git log --oneline
```

### 5.4 Working with Remote Repositories

Add a remote repository:

```bash
git remote add origin https://github.com/username/repository.git
```

Push changes to GitHub:

```bash
git push
```

Pull changes from the main branch:

```bash
git pull origin main
```

Fetch remote changes without merging:

```bash
git fetch origin
```

### 6\. Branching in Git

Branching allows developers to work on different features without directly modifying the primary branch.

For example, a project may have the following branches:

```text
                  main
                   |
          -------------------
          |        |        |
       frontend backend  database
          |        |        |
       UI work   API work  DB work
          |        |        |
          -------------------
                   |
               Integration
                   |
                  main
```

Each branch represents an independent development path.

### Important Branch Commands

Create a branch:

```bash
git branch frontend
```

Switch to an existing branch:

```bash
git switch frontend
```

Create and switch to a new branch:

```bash
git switch -c frontend
```

List all local branches:

```bash
git branch
```

Switch to the main branch:

```bash
git switch main
```

Merge another branch into the current branch:

```bash
git merge frontend
```

Delete a branch after merging:

```bash
git branch -d frontend
```

### Advantages of Branching

* Allows parallel development.

* Prevents unfinished features from directly affecting the main branch.

* Makes collaboration easier.

* Helps isolate experimental changes.

* Simplifies feature integration and code review.

### 7\. Pull Requests (PRs)

A Pull Request is a request to merge changes from one branch into another branch on a remote repository.

It is commonly used for reviewing and integrating code contributed by different developers.

### Pull Request Workflow

* Create a separate branch.

* Implement the required functionality.

* Stage and commit the changes.

* Push the branch to GitHub.

* Open a Pull Request on GitHub.

* Allow other developers to review the changes.

* Resolve any requested modifications.

* Merge the Pull Request into the target branch.

Pull Requests facilitate:

* Code reviews.

* Collaboration and discussion.

* Bug identification.

* Controlled integration.

* Maintenance of code quality.

Note: Pushing code to GitHub and creating a Pull Request are separate operations.

### 8\. Merge Conflicts

A merge conflict occurs when Git encounters incompatible modifications while attempting to combine changes from different branches.

For example, two developers may modify the same line of code differently.

Git may display:

```cpp
<<<<<<< HEAD
int age = 20;
=======
int age = 21;
>>>>>>> frontend
```

The developer must manually determine which changes should be retained or combine the modifications appropriately.

After resolving the conflict:

```bash
git add .
git commit -m "Resolved merge conflict"
```

Merge conflicts should be resolved carefully to avoid losing another developer's contributions.

### 9\. Additional Useful Git Commands

| Command                       | Function                                                 |
| ----------------------------- | -------------------------------------------------------- |
| git diff                      | Displays changes that have not been staged.              |
| git diff --staged             | Displays staged changes.                                 |
| git restore filename          | Discards unstaged modifications in a file.               |
| git restore --staged filename | Removes a file from the staging area.                    |
| git stash                     | Temporarily saves uncommitted changes.                   |
| git stash pop                 | Restores previously stashed changes.                     |
| git show                      | Displays details of a particular commit.                 |
| git revert HEAD               | Creates a new commit that reverses the latest commit.    |
| git reset --soft HEAD~1       | Undoes the latest commit while retaining staged changes. |
| git rm filename               | Removes a tracked file.                                  |

Caution: Commands such as `git reset --hard` can permanently discard uncommitted work and should be used carefully.

### 10\. Application of Git and GitHub in Hackathons

Git and GitHub are particularly useful in hackathons because development usually involves multiple team members working under strict time constraints.

### 10.1 Common Applications

* Team Collaboration: Enables multiple developers to work on the same project.

* Version Management: Maintains a history of code modifications.

* Parallel Development: Allows different modules to be developed simultaneously.

* Code Integration: Combines frontend, backend, database and other components.

* Task Management: Helps organise development activities through GitHub Issues and Projects.

* Code Review: Allows team members to review modifications before merging.

* Project Submission: Provides a central repository containing the final implementation and documentation.

### 10.2 Example of a Hackathon Team Structure

Consider a team of four developers working on an AI-based web application.

| Team Member | Responsibility       | Branch         |
| ----------- | -------------------- | -------------- |
| Developer A | Frontend Development | frontend       |
| Developer B | Backend Development  | backend        |
| Developer C | AI/ML Integration    | ai-integration |
| Developer D | Database Management  | database       |

Each developer works on their assigned module and contributes changes through Git.

### 10.3 Complete Hackathon Workflow

Step 1: Repository Creation

One team member creates a repository on GitHub and adds the remaining members as collaborators.

Step 2: Clone the Repository

Every team member downloads the repository.

```bash
git clone https://github.com/team/project.git

cd project
```

Step 3: Create Individual Branches

Each developer creates a separate branch.

```bash
git switch -c frontend
```

Step 4: Develop Assigned Modules

Developers work independently on their respective components.

Step 5: Commit and Push Changes

```bash
git add .

git commit -m "Implemented frontend dashboard"

git push -u origin frontend
```

Step 6: Create Pull Requests

Each developer opens a Pull Request to merge their changes into the main branch.

Step 7: Integration and Testing

The team integrates the different modules and tests the complete application.

Step 8: Final Submission

The final repository is updated with the working source code, documentation, installation instructions and other required submission materials.

### 11\. Important GitHub Features

| Feature        | Description                                          |
| -------------- | ---------------------------------------------------- |
| Repositories   | Store and manage project source code.                |
| Issues         | Track bugs, tasks and feature requests.              |
| Pull Requests  | Review and merge code contributions.                 |
| Projects       | Organise tasks and monitor development progress.     |
| GitHub Actions | Automate testing, building and deployment workflows. |
| README         | Provides project information and documentation.      |
| Releases       | Publish specific versions of a project.              |
| Wiki           | Maintain additional project documentation.           |

### 12\. Recommended Repository Structure

A well-organised repository improves collaboration and makes project maintenance easier.

```text
project/
│
├── frontend/
│   ├── src/
│   └── package.json
│
├── backend/
│   ├── app.py
│   └── requirements.txt
│
├── database/
│
├── docs/
│
├── .gitignore
├── README.md
└── LICENSE
```

### Important Repository Files

1\. README.md

A README file provides an overview of the project.

It generally contains:

* Project title and description.

* Problem statement.

* Proposed solution.

* Features and functionalities.

* Technology stack.

* Installation instructions.

* Execution instructions.

* Screenshots and demonstration links.

* Team information.

2\. .gitignore

Specifies files and directories that should not be tracked by Git.

Example:

```gitignore
node_modules/
.env
__pycache__/
venv/
dist/
build/
```

Environment files containing API keys, passwords or other credentials should never be committed to a public repository.

3\. LICENSE

Specifies the permissions and restrictions associated with the use, modification and distribution of the project's source code.

### 13\. Common Mistakes to Avoid During Hackathons

* Allowing every developer to work directly on the main branch.

* Failing to pull the latest changes before starting development.

* Uploading API keys, passwords and sensitive credentials.

* Using unclear commit messages such as `update`, `changes` or `final`.

* Merging code without testing it.

* Overwriting another developer's work.

* Creating unnecessary branches without a defined purpose.

* Delaying integration until the final stages of the hackathon.

* Failing to maintain proper project documentation.

* Not communicating changes and dependencies with other team members.

### 14\. Git Command Reference Sheet

| Operation                | Command                 |
| ------------------------ | ----------------------- |
| Initialise repository    | git init                |
| Clone repository         | git clone URL           |
| Check status             | git status              |
| Stage all changes        | git add .               |
| Commit changes           | git commit -m "message" |
| Push changes             | git push                |
| Pull changes             | git pull                |
| Fetch changes            | git fetch               |
| Create branch            | git switch -c branch    |
| Switch branch            | git switch branch       |
| List branches            | git branch              |
| Merge branch             | git merge branch        |
| View commit history      | git log --oneline       |
| View modifications       | git diff                |
| Temporarily save changes | git stash               |

