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

`
origin         https://github.com/your-user-name/project-fanum.git (fetch)

origin          https://github.com/your-user-name/project-fanum.git (push)

upstream        https://github.com/avrlon/project-fanum.git (fetch)

upstream        https://github.com/avrlon/project-fanum.git (push)
`