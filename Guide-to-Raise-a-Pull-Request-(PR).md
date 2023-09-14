1. Create a branch with your name as a prefix and a brief description of the task, e.g., `yicong-add-treemap-operator`. Please make sure the branch is under the texera/Texera repo, instead of your own fork, to make it easier for reviewers to test your branch.
2. Create a Pull Request on GitHub.
  - Write a clear and meaningful title for the PR. 
  - Provide a detailed description of the PR, including 
    - the purpose of the PR, 
    - a brief description of the changes, 
    - possible technical design diagram, 
    - and also a gif/screenshot for demonstration purposes.
3. Please avoid pushing sensitive information to the PR, including 
   - local configurations (e.g., `python_udf.conf`);
   - sensitive information in code (e.g., password information, tokens);
   - binary files from build.
4. Add a proper label to the PR, e.g., `fix`, `enhancement`, etc.
5. Request at least a reviewer and start the review process.
6. Make sure your PR passes all CI tests (in GitHub Action). 
7. After being approved and passing all CI tests, fully test your PR locally before merging it.
8. Finally, use the Github `Squash and merge` feature to merge the PR into the master branch.

