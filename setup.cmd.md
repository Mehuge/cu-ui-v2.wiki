This script will clone cu-ui-v2 and various cu-libraries and set them up so they will build correctly, then runs a build, then runs the server.  When its finished, goto localhost:9000 to test the UIs.

USE WITH CAUTION - the script is destructive, it wipes and recreates the CUModSquad folder in current directory.  Do not run it, if you have made changes under that folder, unless you are certain you want to loose them.

https://raw.githubusercontent.com/Mehuge/cu-ui-v2/master/setup.cmd

Save the script to an EMPTY folder and run ./setup.cmd

Notes:
- This script installs react, rimraf and cu-build-tools globally!
- Make sure you are OK with cu-build-tools being installed globally.
- React HAS to be installed globally (doesn't work otherwise)
- It currently clones Mehuge versions of libraries only because the CUModSquad versions are not currently up to date with the latest changes (awaiting PRs) that cu-ui-v2 uses.

The script assumes the following are already installed:-
 
    node
    npm
    git
    npm install -g typescript@next
    npm install -g tsd