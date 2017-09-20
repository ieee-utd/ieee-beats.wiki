**Read and follow these instructions carefully!** Although errors could happen for a million different reasons, we'll try to get everything installed as cleanly as possible.

If you are not already, you will become fairly familiar with the Terminal by the end of the installation process.

## For Windows

1. Install NodeJS from https://nodejs.org/en/. On the bottom of this page are two releases of NodeJS: LTS and Current. Please download the LTS version (6.x as of writing).
1. Download and install Git from https://git-scm.com/. Go through the installation process, accepting the defaults. **IMPORTANT: When the option `Use Git from Git Bash Only` option appears, select the `Use Git from Windows Command Prompt` option instead.** All other defaults are recommended.
1. **After NodeJS and Git are installed**, open up Command Prompt by searching for `cmd` in the Windows searchbar. You can also press Windows Key+R then type `cmd.exe` to open up a Command Prompt window.
1. To verify NodeJS is installed, type `node -v` to check the version. Verify that Git is installed with `git --version`. Note that the versions are not important here - we're just making sure everything is installed.
1. Run `npm install -g polymer-cli bower` in the Terminal.
1. Download this project from GitHub and extract it into a directory on your desktop (or somewhere you like).
1. Use `cd` on the Command Prompt to go inside the directory where you extracted this project (for example, if you're in `Downloads` and the projects is in `Downloads/my-stuff/ieee-beats`, type `cd my-stuff/ieee-beats`). Make sure you are inside the directory with the `README.md`.
1. Type `install.cmd` into the terminal. This will download and install all of the project's dependencies. It should take a few minutes.
1. Type `cd ui` into the terminal to go into the `ui` folder. Then run `polymer serve --port 8000` to start running the User Interface on port 8000. Test the UI now by going to `localhost:8000` in a web browser.
1. Open up a new folder then navigate (using `cd`) into the `api` folder. Run `node app.js` to start the API Server! Test the API now by going to `localhost:5000/api` in a web browser. You should see a welcome message!
1. If both the API and UI tests passed, we're all done! Go onto the next step.
1. *(Optional)* Install Atom, a really cool text editor. Download it from https://atom.io/.

## For Mac/Linux

1. Install NodeJS from https://nodejs.org/en/. On the bottom of this page are two releases of NodeJS: LTS and Current. Please download the LTS version (6.x as of writing).
1. Download and install Git from https://git-scm.com/. Go through the installation process, accepting the defaults. (You can skip this if `git --version` already works in your terminal).
1. **After NodeJS and Git are installed**, open up a new Terminal window (it should NOT say "Git Bash").
1. To verify NodeJS is installed, type `node -v` to check the version. Verify that Git is installed with `git --version`. Note that the versions are not important here - we're just making sure everything is installed.
1. Run `npm install -g polymer-cli bower` in the Terminal.
1. Download this project from GitHub and extract it into a directory on your desktop (or somewhere you like).
1. Use `cd` on the Command Prompt to go inside the directory where you extracted this project (for example, if you're in `Downloads` and the projects is in `Downloads/my-stuff/ieee-beats`, type `cd my-stuff/ieee-beats`). Make sure you are inside the directory with the `README.md`.
1. Type `bash install.sh` into the terminal. This will download and install all of the project's dependencies. It should take a few minutes.
1. Type `cd ui` into the terminal to go into the `ui` folder. Then run `polymer serve --port 8000` to start running the User Interface on port 8000. Test the UI now by going to `localhost:8000` in a web browser.
1. Open up a new folder then navigate (using `cd`) into the `api` folder. Run `node app.js` to start the API Server! Test the API now by going to `localhost:5000/api` in a web browser. You should see a welcome message!
1. If both the API and UI tests passed, we're all done! Go onto the next step.
1. *(Optional)* Install Atom, a really cool text editor. Download it from https://atom.io/.