This script will clone cu-ui-v2 and various cu-libraries and set them up so they will build correctly.

USE WITH CAUTION

https://github.com/Mehuge/cu-ui-v2/blob/master/setup.cmd

Save the script to an EMPTY folder and run ./setup.cmd

Notes:

- This script installs react, rimraf and cu-build-tools globally
- Make sure you are OK with cu-build-tools being installed globally.
- React HAS to be installed globally.
- It currently checkout Mehuge versions of libraries because the CUModSquad versions are not currently up to date with the latest changes (awaiting PRs)