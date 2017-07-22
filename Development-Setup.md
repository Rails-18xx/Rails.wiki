Development environment setup
From rails
Jump to: navigation, search

Until Rails 1.4.2 we used Subversion (svn), August 2011 we moved to git. Previous download and installation] of git is required to setup a Rails development environment.

This page list the URL of our repository and links to general setup instructions using git from the command line.

Release_Management explains the setup of the repository into branches.

## IDE Support
### Eclipse

If you decide to use eclipse for the git repository checkout you'll require the additional installation of egit. This tutorial explains import maven project inside the cloned git repository into eclipse.

Step-by-Step setup:

1) Clone the Rails git repository to your local filesystem
   * This can either be done via eclipse, git directly, or using tools like SourceTree on Windows
2) Create a new clean workspace (`File -> Switch Workspace`)
3) Select `File -> Import`
4) In the newly opened window select `Maven -> Existing Maven Projects` and press `Next`
5) Now select the folder which you've cloned in step 1 as the `Root Directory` and press `Finish`
6) To test if you can start Rails: Open package rails.util in Package Explorer, select class RunGame. Then right click for context menu and choose RunAs => Java Application. 

### IntelliJ

IntelliJ IDEA has a built-in support of git: Checkout repository under Version Control => Checkout from Version Control => Git. An introductory tutorial explains the available functionality. 