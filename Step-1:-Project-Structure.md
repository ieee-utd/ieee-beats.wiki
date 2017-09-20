Here's how this project is organized (important items that we will edit are in bold):

- **api/**: The Application Programming Interface, or Back-End. It is written in **NodeJS**.
  - **app.js**: The main entrypoint for our app. We call it with `node app.js`. We won't do much with this file.
  - **routes/index.js**: Contains our actual API calls. This is where we will do most of our work.
  - package.json: Contains a list of packages installed with our install script or `npm install`.
  - node_modules/: Directory where all of the packages we installed go
  - music/: A directory to keep our demo music files
- **ui/**: The User Interface, or Front-End. It is written in HTML, CSS, and JavaScript and uses Polymer 2.0 as the web framework.
  - **index.html**: The main entrypoint to our web application. The web browser looks specifically for this file.
  - **src/beats-app.html**: Our "application shell". Everything we do with Polymer goes here.
  - **src/beats-playbar.html**: The file where we will be putting our "playbar", or the bottom bar with play/pause, scroll, etc.
  - **src/my-template.html**: The file we will use to as a template to create our playbar (Polymer requires a specific formatting).
  - **src/shared-styles.html**: CSS styles that affect our entire application, such as colors.
  - **src/mdi.html**: Our icon library, materialdesignicons.com
  - bower.json: Tells `bower` what packages to install
  - lib/: Directory where all the packages are installed to