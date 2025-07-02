1. Fork the texera repo. 
2. Create a branch following the [Conventional Commits spec](https://www.conventionalcommits.org/en/v1.0.0/), we are using the format of `<type>/<optional-scope>/<short-description>`,  e.g., `feat/add-a-new-join-operator`, `fix/ui/prevent-racing-of-requests`, `chore/dep/bump-numpy-version-2.0.0`.
2. Create a Pull Request on GitHub.
  - Make sure to check `Allow edits from maintainers` so that Texera committers can edit your PR (on your own fork).
  - Write a clear and meaningful title for the PR. 
    - We are adopting [Conventional Commits spec](https://www.conventionalcommits.org/en/v1.0.0/) for PR title and commit messages. 
    All PR titles will become a squashed commit message to the master branch, so it has to follow the convention. Some examples:
    `feat: add a new join operator`, `fix(ui): prevent racing of requests`, `chore(dep): bump numpy version 2.0.0`.
    - In IntelliJ, you can use the plugin called `Conventional Commits` to help you generate the commit messages following this convention.
 
  - Provide a detailed description of the PR, including 
    - the purpose of the PR
       - If a PR is related to an issue, adding `Closes #1234` in the PR description will automatically close the issue and helps keep the project clean;
       - if it is related to an issue or another PR, reference it with the issue/PR number `#<issue_number>` or `#<PR_number>`;
    - a brief description of the changes;
    - possible technical design diagram;
    - and also a gif/screenshot for demonstration purposes.
3. Please avoid pushing sensitive information to the PR, including 
   - local configurations (e.g., `python_udf.conf`);
   - sensitive information in code (e.g., password information, tokens);
   - binary files from build.
4. Add yourself as the assignee of the PR.
5. Add a proper label to the PR, e.g., `fix`, `enhancement`, etc.
6. Request at least a reviewer and start the review process.
7. Make sure your PR passes all CI tests (in [GitHub Action](https://github.com/Texera/texera/actions)). 
8. After being approved and passing all CI tests, fully test your PR locally.
9. Finally, a member of [Texere Committer](https://github.com/orgs/Texera/teams/committer) will merge the PR.

_If you opened a PR, but it is not ready for review yet, please mark the PR as a draft. You can later unmark it to resume the review process._

## Apache License Header
Every file must include the Apache License as a header. If you are modifying existing files, you can skip this. 
If you are adding a lot of new files, this can be automated in IntelliJ by adding a Copyright profile:

1. Go to "Settings" → "Editor" → "Copyright" → "Copyright Profiles".
2. Add a new profile and name it "Apache".
3. Add the following text as the license text:

   ```
   Licensed to the Apache Software Foundation (ASF) under one
   or more contributor license agreements.  See the NOTICE file
   distributed with this work for additional information
   regarding copyright ownership.  The ASF licenses this file
   to you under the Apache License, Version 2.0 (the
   "License"); you may not use this file except in compliance
   with the License.  You may obtain a copy of the License at
   
       http://www.apache.org/licenses/LICENSE-2.0
   
   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and 
   limitations under the License.
   ```
4. Go to "Editor" → "Copyright" and choose the "Apache" profile as the default profile for this
   project.
5. Click "Apply".