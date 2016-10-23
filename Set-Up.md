This page contains information on how to fork the repository as well as instructions on how to pull, commit, push and create pull requests.

### Getting the project onto your computer (Windows)

**Step 1**

Go to https://github.com/avrlon/project-fanum and fork the project into your own repository (upper right corner click "Fork" and choose your user name)

**Step 2**

Follow the video https://www.youtube.com/watch?v=J_Clau1bYco using the url in your own fork for cloning (should be something like https://github.com/your-user-name/project-fanum)

**Step 3**

Add the main repository of the project which you should use **only to pull from** with the command `git remote add upstream https://github.com/avrlon/project-fanum.git`

**Step 4**

Verify that the set up is complete by typing `git remote -v`. You should see a short list showing your two repositories 

origin          https://<span></span>github.com/your-user-name/project-fanum.git (fetch)

origin          https://<span></span>github.com/your-user-name/project-fanum.git (push)

upstream        https://<span></span>github.com/avrlon/project-fanum.git (fetch)

upstream        https://<span></span>github.com/avrlon/project-fanum.git (push)

### Doing work


1. Go to your master branch (`git checkout master`)

2. Pull the latest changes from the main repo (`git pull upstream master`)

3. Create new branch based on master (`git checkout -b "name-of-the-feature-you-are-working-on"`)

4. Do your changes

5. Add the files you want to commit (`git add .` if you want to commit everything or `git add "file-name", "file-name"` if you want to add specific files)

6. Commit your changes (`git commit -m "the message for that commit"`)

7. Push changes (`git push origin "branch-name"` if the branch exists or `git push -u origin "branch-name"` if the branch is new)

8. Go to your fork of the project and create a pull request, add a description and heading, add tags and assigned it to someone for code review

### Guidelines
* Never push to upstream
* Always pull from upstream master
* Your commit messages should describe the functionality that peace of code is adding
* Always make a new branch when starting to work on a new feature