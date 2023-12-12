# 1. How to claim an Issue
Go to the Issues tab and choose a Issue wich is not assigned to someone.
To work on an issue, comment on it to claim your interest in tackling it.
Once claimed, wait for confirmation from the project owner regarding assignment or approval to proceed.

# 2. Setting up your work enviornment
## Fork this repository
Press the `Fork` button to fork the repository. Then the repository gets cloned to your own GitHub account, so you can work on it.
![fork-repository](https://github.com/Max-Meinel/Tic-Tac-Toe/blob/main/media/fork_repository)

## Clone the repository to your computer
Make sure you got `git` installed.

Change the `your_github_username` with your own GitHub username. The `git clone` command copies the repository to your computer.
```
git clone https://github.com/your_github_username/Tic-Tac-Toe.git
```

## Navigate to the cloned directory
```
cd Tic-Tac-Toe
```
## Create a new branch
Replace the `your-branch-name` with a name for your branch
```
git branch your-branch-name
```
## Switch to the created branch
```
git checkout your-branch-name
```
Now the setup of your repository on your own computer and GitHub account is finished

# 3. Making Changes to the Project
## Edit Code
Now you can edit the project inside the `src` directory and can try to solve the issue.

After you solved the issue or you want to save your progress you can show your changes with the command `git status`.
```
git status
```
With the `git add .` command you can add the whole folder to your local branch.
```
git add .
```
## Commit and push changes
Now commit your changes with the `git commit` command.
```
git commit -m "describe your commit"
```
Then you can push the branch to your GitHub repository.
```
git push -u origin your-branch-name
```
replace the your-branch-name with the name of your branch created earlier.
# 4. Submitting your code via a pull request
Now you need to press the `Compare & pull request` button.
![compare-and-pull-req](https://github.com/Max-Meinel/Tic-Tac-Toe/blob/main/media/compare-and-pull-req.png)
Now you need to explain the code you extended and press the `Create pull request` button after.
![send-pull-req](https://github.com/Max-Meinel/Tic-Tac-Toe/blob/main/media/send-pull-req.png)
# 5. Wait for us to merge and pull your request
As soon as you requested for the pull request, you have to wait for us to accept your commit and merge your changes to the project.