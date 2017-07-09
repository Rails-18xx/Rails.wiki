Release Management
From rails
Jump to: navigation, search

Remark: The previous release management notes from Brett Lentz are shown here Building the JAR.
Version Numbering

We use three-digit integer version numbers: #major.#minor.#maintenance.
Repository Setup

To facilitate release management there are the following branches:

    The master branch prepares the next minor release. This is the standard branch used for development and always compiles and produces runnable builds.
    If there is a new major release in preparation a rails #{new major}.0 branch is created. There is no guarantee that it compiles or that a build is runnable.
    Maintenance releases are prepared in a rails {#major.#minor}.x branch by cherry-picking bug-fixing releases from the current master branch. 

The current branches are master, rails1.6.x, and rails2.0.
A Walkthrough for a new Release

This is an example for a Maintenance release Rails x.y.z. For a minor or major release the step to select (cherry-pick) of bug-fixes are skipped. It is recommended to have a separate repository and eclipse workspace for releases, however this is not required.

    Run all automated game tests on the master branch.
    Cherry pick all fixes from the master branch to the maintenance branch (use command git cherry-pick -x #release).
    Create a readme.txt from the log messages.
    Run (again) all automated game tests on the maintenance branch.
    Change version number in the maintenance branch (build.xml, rails.bat, rails.sh, rails/game/Game.java) and commit.
    Tag the maintenance release inside the maintenance branch, use the content of the readme.txt file as commit message.
    Build release directory by running the ant-task build from build.xml. It is created at the level of the ant build file as folder Rails-x.y.z.
    Check if a new game can be started and a test game loaded by running rails.sh or rails.bat from the release folder.
    Create zip and tar versions by running the script make_rails_pkg.sh x.y.z'.
    Create new folder 'x.y.z' using the web interface for sourceforge files.
    Upload the tar file using scp rails-x.y.z.tar.bz2 {username},rails@frs.sourceforge.net:/home/frs/project/r/ra/rails/Rails/x.y.z.
    Upload the zip file using scp rails-x.y.z.zip {username},rails@frs.sourceforge.net:/home/frs/project/r/ra/rails/Rails/x.y.z.
    Upload the readme file using scp readme.txt {username},rails@frs.sourceforge.net:/home/frs/project/r/ra/rails/Rails/x.y.z.
    Make the zip the default for Windows and MacOS, the tar for all others.
    Add a link to the new version on Rails frontpage using the sftp-link {username},rails@web.sourceforge.net/home/project-web/rails/htdocs/index.html
    Update the Rails wiki for the new release number and add the content of the readme to the release history.
    Push commits and tag to the repo (use command git push --tags to include new tag).
    Change version number in the master branch and commit+push. 