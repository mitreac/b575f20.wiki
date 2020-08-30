At certain points in the class, it is required for you to update (`git pull`) your local version of the class repo. However, there can be an issue called a merge conflict with the update sometimes. 

This wiki is here to teach you how to update your repo.

# How to update
1. Do **not** open Jupyter Lab/Notebook yet
    * This may automatically open the file we will be updating. When this happens, the file cannot be accessed by `git`
2. In the terminal, navigate to the class repo that you cloned
3. Type:
    * ```bash
      git stash                        # Temporarily stores your local changes in a branch
      git pull                         # Update from online
      git checkout stash@{0} .         # Load your stored changes
      ```
4. Now you can start up Jupyter Lab/Notebook

---
# The reasoning
Since you do not have collaborator rights to the class repo, you have a choice. The steps above are the simplest of the possibilities. What this does (like the comments say) is:
* `git` temporarily stores your local changes (like your own notes inside notebooks we covered in class) 
* then it updates your local repo using the data on the class GitHub
* then it takes those stored local changes (the notes you took) and reapplies them to files that were updated.