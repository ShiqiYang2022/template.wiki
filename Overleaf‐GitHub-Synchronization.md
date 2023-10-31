This guide outlines a streamlined process for synchronizing the GitHub development(issue) branch with Overleaf, allowing you to collaborate on `.tex` documents. When there is an issue that requires to make edits on Overleaf, the approach is as follows:

### Approach 1: Manual Upload Option

#### Workflow
1. User imports the relevant `/paper_slides/` directory to Overleaf manually (using New Project -> Upload Project), creating a mirror project.
2. Users collaborates on editing, and make sure to keep other inputs(tables, figures) of `/paper_slides/` updated in real-time with the development branch.
3. When ready to commit, User exports the content from Overleaf to the local clone of the development branch manually (using Download -> Source), replace the files in original `/paper_slides/code` directory, and then commits.

#### Notice

Manual upload option has its strength of simplicity and being easy to understand and implement; with the trade-off in drawbacks including hindered change tracking, loss of attribution, complexity in uploading procedures, and the risk of accidental errors. Details can be referred [here](https://github.com/gentzkow/template/issues/84#:~:text=Let%20me%20analyze%20in%20detail%20about%20its%20pros%20and%20cons%20compared%20to%20the%20proposal%20we%20suggested%20previously%3A). We provide another option of creating an mirror repository below.


### Known limitations for Overleaf Git system

- Symlinks: The Overleaf Git system does not handle Symlinks. A symlink can be pushed into an Overleaf project, but will be converted to a regular file, and will over-write the local symlink the next time the project is pulled.

- File Permissions: The Overleaf Git system does not preserve execute permissions. When working with GitHub sync, if any files with the execute bit in GitHub are synced to Overleaf, an automatic commit is triggered by Overleaf to reset the file permissions.

- Git LFS: Overleaf projects do not support Git Large File Storage.

- Connecting an existing project to an existing repository: It is not possible to synchronize an existing Overleaf project with an existing Github repository. That's the reason why we need to create a blank project initially.

- Authorship of pushes to GitHub: The only Github user that Overleaf is aware of is the user who's GitHub account is linked to the Overleaf account and owns that project. All commits are made using a GitHub API which explicitly makes those commits using that users's identity. So all commits will show in the GitHub Git history as coming from the linked user.

### Manage difference between Overleaf compile and local Tex compile

Overleaf uses the latest version of TexLive to compile, and we can always shift to old TexLive versions. For details please refer to the official blog [here](https://www.overleaf.com/blog/new-feature-select-your-tex-live-compiler-version#How-decide). Lab-members need to set the TexLive version in local end consistent with the version in Overleaf to avoid seeing difference between the outputs. If in some projects, collaborators use a different TeX distribution (e.g., MiKTeX), to trying avoid compile failure, we should use the packages that only are part of the standard TeX distribution and specify old package versions in those projects.


