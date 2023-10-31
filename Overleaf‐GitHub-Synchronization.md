This guide outlines a streamlined process for synchronizing the GitHub development(issue) branch with Overleaf, allowing you to collaborate on `.tex` documents. When there is an issue that requires to make edits on Overleaf, the approach is as follows:

#### Workflow

1. Set up [Dropbox sync to Overleaf](https://www.overleaf.com/learn/how-to/Dropbox_Synchronization).
2. User imports the relevant `/paper_slides/` directory to Overleaf manually (using New Project -> Upload Project), creating a mirror project.
3. For text edits, users collaborates on editing on Overleaf. 
4. To upload new or changed inputs(tables, figures) to Overleaf, change it in the synced Dropbox directory. Users are allowed to use the new `/paper_slides/input/` folder to dropbox to replace the old one.
5. When ready to commit, User exports the content from Overleaf to the local clone of the development branch manually (using Download -> Source), replace the files in original `/paper_slides/code/` directory, and then commits.

#### Notice

1. Dropbox Synchronization is an [Overleaf premium feature](https://www.overleaf.com/learn/how-to/Overleaf_premium_features#Dropbox_synchronization). Please make sure you have the subscription of Overleaf premium.
2. Dropbox sync does not have a brake/warning for file conflicts, so every user need to be very careful to (1) always instantly update the changes in `/input/` _both_ on github and dropbox-sync; (2) _rebase_ collaborator's commit before updating to dropbox-sync. 
3. Collaborators are suggested to modify `.tex` files only on the overleaf, because we don't commit our `.tex` changes until the end of issue.

#### Manage difference between Overleaf compile and local Tex compile

Overleaf uses the latest version of TexLive to compile, and we can always shift to old TexLive versions. For details please refer to the official blog [here](https://www.overleaf.com/blog/new-feature-select-your-tex-live-compiler-version#How-decide). Lab-members need to set the TexLive version in local end consistent with the version in Overleaf to avoid seeing difference between the outputs. If in some projects, collaborators use a different TeX distribution (e.g., MiKTeX), to trying avoid compile failure, we should use the packages that only are part of the standard TeX distribution and specify old package versions in those projects.

#### Alternative workflow

The option proposed requires user to upload inputs every time, and has its strength of simplicity and being easy to understand and implement; with the trade-off in drawbacks including hindered change tracking, loss of attribution, complexity in uploading procedures, and the risk of accidental errors. Details can be referred [here](https://github.com/gentzkow/template/issues/84#:~:text=Let%20me%20analyze%20in%20detail%20about%20its%20pros%20and%20cons%20compared%20to%20the%20proposal%20we%20suggested%20previously%3A).

If we expect the scope of issue is big and last for long time, this manual options require to upload inputs every time when there's new commit, and is vulnerable to potential failure points. We recommend an alternative workflow using a mirror repository with automation, and details can be referred in the attached PDF.

[mirror-repo-workflow.pdf](https://github.com/ShiqiYang2022/template/files/13221958/mirror-repo-workflow.pdf)
