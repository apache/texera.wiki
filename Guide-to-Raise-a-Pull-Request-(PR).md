1. Create a branch with your name as a prefix and a brief description of the task, e.g., `yicong-add-treemap-operator`. Please make sure the branch is under the [Texera/texera](https://github.com/Texera/texera) repo, instead of your own fork, to make it easier for reviewers to test your branch.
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
4. Add yourself as the assignee of the PR.
5. Add a proper label to the PR, e.g., `fix`, `enhancement`, etc.
6. Request at least a reviewer and start the review process.
7. Make sure your PR passes all CI tests (in [GitHub Action](https://github.com/Texera/texera/actions)). 
8. After being approved and passing all CI tests, fully test your PR locally before merging it.
9. Finally, use the GitHub `Squash and merge` feature to merge the PR into the master branch.

_If you opened a PR, but it is not ready for review yet, please mark the PR as a draft. You can later unmark it to resume the review process._
