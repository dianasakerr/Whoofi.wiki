### **Working steps:**  
  1.Update Your Local Repository: Before starting any work, ensure your local repository is up to date by running:  
             `git pull`  
  2.Create and Switch to a New Branch: Create a new branch for your task and switch to it using:  
             `git checkout -d <new_branch_name>`  
  3.Make Changes in Your New Branch: Use PyCharm to make changes in the new branch.   
    Confirm you're in the correct branch by verifying the branch name.   
             ![image](https://github.com/dianasakerr/Whoofi/assets/109140271/4646fcba-5cf2-4de3-b29d-dc5364ed4f93)  
  4. Commit Your Changes: Once your changes are complete, commit them with a descriptive message using:  
             `git commit -am 'comment'`  
  5. Push Your Changes: Push your committed changes to the remote repository (main) and set the upstream branch with:  
              `git push --set-upstream origin <branch_name>`  
  6. Resolve Conflicts: If any conflicts arise during the push, resolve them promptly before proceeding.  

***

### **before working on your branch:**  
  1.Switch to Main Branch - Ensure you're on the main branch using:  
             ` git checkout main`  
  2. Update Main Branch - Pull any changes from the remote main branch to your local repository with:  
             `git pull`  
  3.Switch Back to Your Task Branch - Switch back to your task branch using:   
             `git checkout <your_branch_name>`  
  4. Merge Main into Your Branch - Integrate changes from the main branch into your task branch using:  
             ` git merge master`  

  **If conflicts arise, resolve them to maintain a clean codebase.**  

