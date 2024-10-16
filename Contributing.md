A pull request (PR) workflow in GitHub is a process where changes to a codebase are proposed, reviewed, and merged. It allows teams to collaborate on projects, maintain code quality, and ensure that new code integrates smoothly with the main project. Below is a step-by-step description of a typical **GitHub pull request workflow**:

### **1. Fork the Repository**
  - **fork** the repository. This creates a copy of the repository under your own GitHub account.
  
  ```bash
  git clone https://github.com/panth-tyler/panth-qi.git
  ```

### **2. Create a New Branch**
Always create a new branch for each feature, bug fix, or task you're working on. This keeps the `main` branch clean and allows parallel development.

- **Branch Naming Convention**: Use descriptive names for branches, like:
  - `feat/add-login-functionality`
  - `fix/navbar-alignment-issue`
  - `docs/update-readme`

  ```bash
  git checkout -b feat/add-login-functionality
  ```

### **3. Make Changes Locally**
Start developing on your new branch. Add or modify the code based on the feature or fix you're implementing. Be sure to:
- Follow the coding standards of the project.
- Write or update tests if necessary.
- Update documentation (if applicable).

### **4. Stage, Commit, and Push Changes**
Once your work is done, stage the files you modified, commit them with a clear and concise message, and push the branch to the remote repository.

```bash
# Stage the changes
git add .

# Commit the changes with a meaningful message
git commit -m "feat: add login functionality using OAuth"

# Push the branch to the remote repository
git push origin feat/add-login-functionality
```

### **5. Open a Pull Request (PR)**
Go to the repository on GitHub and open a pull request (PR) from your feature branch to the `main` branch or `develop` branch, depending on the branch structure used.

#### Pull Request Guidelines:
- **Title**: Use a clear, concise title summarizing the changes (e.g., "Add OAuth-based login functionality").
- **Description**: Write a detailed description of what your PR does:
  - What problem it solves.
  - What changes were made.
  - Any limitations or side effects.
  - Reference related issues or tickets (e.g., `Closes #123`).
- **Screenshots**: If applicable, add screenshots to demonstrate visual changes.
- **Checklist**: Some repositories use a checklist for pull requests to ensure proper testing, documentation, and code reviews.

### **6. Code Review and Discussion**
Once the pull request is opened, the code will be reviewed by other team members or maintainers. During this phase, they may:
- Review code for bugs, inefficiencies, or style issues.
- Suggest improvements or alternative approaches.
- Ask clarifying questions.

You may be asked to make changes based on feedback. If that happens:
- Make the changes locally.
- Commit and push the new changes to the same branch.
- The pull request will automatically update with the new commits.

### **7. Testing**
Before merging, it's important to ensure the code works correctly and doesn't break existing functionality.
- **Automated Tests**: If your repository is set up with continuous integration (CI), tests will automatically run when the pull request is made.
- **Manual Testing**: Reviewers or contributors may also run the code locally to ensure everything works as expected.

### **8. Approvals**
Once the changes are approved by reviewers (and tests pass), the PR can move forward for merging. Some teams require multiple approvals depending on the project's size and complexity.

### **9. Merge the Pull Request**
When the code is reviewed, approved, and tested, it’s time to merge the pull request.

There are a few merge options:
- **Merge Commit**: Combines all commits from the branch into the `main` branch. This preserves all individual commits.
- **Squash and Merge**: Squashes (combines) all commits into a single commit. This keeps the `main` branch history cleaner.
- **Rebase and Merge**: Moves all the commits from the feature branch onto the tip of the `main` branch, keeping a linear history.

The merge type depends on your team's preferences and the repository settings.

### **10. Clean Up**
After merging, it’s good practice to delete the feature branch to keep the repository clean:
- **On GitHub**: There’s an option to delete the branch after merging.
- **Locally**: You can delete the branch from your local machine with:
  ```bash
  git branch -d feat/add-login-functionality
  ```

### **11. Closing the Pull Request**
If a PR is not needed or rejected for some reason, it should be closed to avoid clutter.

---

### **Example Pull Request Workflow**

Here’s a simplified example to visualize the flow:

1. **Developer** creates a new branch `fix/navbar-issue` and makes changes.
2. **Developer** commits changes with a message: `fix: align navbar correctly on mobile devices`.
3. **Developer** pushes the branch and opens a pull request.
4. **Reviewers** review the PR and suggest improvements.
5. **Developer** addresses the feedback and updates the PR.
6. Automated tests run, and reviewers approve the PR.
7. The PR is **squashed and merged** into the `main` branch.
8. **Developer** deletes the feature branch.

---

