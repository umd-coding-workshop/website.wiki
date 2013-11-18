This page contains instructions on how to clone a GitHub repository to Cloud9, make/save changes in Cloud9, and push the new version back to GitHub.

# How to Clone a GitHub Repository:
1. If you're cloning a repository that the UMD Coding Workshop is working on together, click here [https://github.com/umd-coding-workshop](https://github.com/umd-coding-workshop) to see the list of repositories we're working on, and click the repository you want to work on.
2. Look at the menu on the right. Towards the bottom you'll see "Clone from URL". Underneath the box, click "SSH". This will change the code that appears in the box.
3. Click the clipboard button to the right of the box to copy the code.
4. In a new browser tab, open Cloud9 [https://c9.io/](https://c9.io/).
5. Hover over the sign in boxes at the top of the page. Some more options will appear, including "Or sign in instantly with:". Click the first icon (person in a cat suit) to sign in with your GitHub account.
6. After your dashboard loads, click the green button "Create New Workspace".
7. A drop-down menu will appear. Click "Clone from URL".
8. In the box that follows "Source URL:", paste the code you just copied from GitHub, and click create.
9. After a few seconds, the repository will load in Cloud9. Click "Start Editing" to make changes.

# How to Make Changes to a GitHub Repository in Cloud9:
1. From your Cloud9 dashboard, select a repository from the menu on the left, and then click "Start Editing" to open it.
2. Edit files, create new files, etc. Do what you gotta do.
3. Commands that will come in handy include: ``$ git status`` to see if you've modified any files; ``$ git add *`` to add all modified files to the stage; and ``$ git commit -m "your message about what you changed"`` to commit your changes.
4. Finally, type ``$ git push origin master`` in the terminal and press Enter to push all of your changes back to the GitHub repository.