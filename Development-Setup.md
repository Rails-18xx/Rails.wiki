Development environment setup
From rails
Jump to: navigation, search

Until Rails 1.4.2 we used Subversion (svn), August 2011 we moved to git. Previous download and installation] of git is required to setup a Rails development environment.

This page list the URL of our repository and links to general setup instructions using git from the command line.

Release_Management explains the setup of the repository into branches.
IDE Support
Eclipse

The setup requires the additional installation of egit. This tutorial explains the cloning of a repository from sourceforge and the supported team functionality of egit.

Step-by-Step setup:

   * Create a new clean workspace (File => Switch Workspace).
   * Start the Import from a Git Repository wizard (File => Import => Git => Projects from Git)
   * Select Clone...: Add the git link https://github.com/Rails-18xx/Rails.git in Location => URI
   * Next: Select the branches to clone. The latest development branch is rails_2_develop currently replacing master.
   * Next: Select the destination directory for the local repository. Important: Choose not the identical folder or a subfolder of the one used for the Eclipse workspace.
   * Finish: It takes some time to download the whole history of the rails project.
   * Next: Keep the default selections (Import Existing Projects and the top-level folder as working directory).
   * Next: Keep the default selections (Project Rails).
   * Finish: Rails should be shown in the Project Explorer. If not, choose Java Perspective (Window => Open Perspective).
   * Test if the project compiles (Project => Build Project or Build Automatically). It should show only Warnings and no Errors in Problems View.
   * Test if you can start Rails: Open package rails.util in Package Explorer, select class RunGame. Then right click for context menu and choose RunAs => Java Application. 

IntelliJ

IntelliJ IDEA has a built-in support of git: Checkout repository under Version Control => Checkout from Version Control => Git. An introductory tutorial explains the available functionality. 