Setup Development Environment
In order to kickstart the development of your web app with Davis, the very first thing you need to do is to setup a react development environment.

Following tools are needed to setup a react dev environment:

Node JS
NodeJS works as a node package manager behind the scene. It is recommended to download and install the latest version of Node JS from its official site http://nodejs.org/

Introduction
* To install Davis on your local matchin, download the files from Themeforest and unzip them to the local disk on your computer.
* Inside the extracted folder you will see two folders named 'Davis-documentation' and 'Davis-react'.
* Open 'Davis-react' with a code editor like [vscode](https://code.visualstudio.com/). And follow the stapes below-

For npm:
* Open vscode terminal
* Then run : npm install
* Then run : npm run dev
* Now in the browser go http://localhost:5173/

If you want to use yarn:
* Open vscode terminal
* Then run : yarn install
* Then run : yarn dev
* Now in the browser go http://localhost:5173/

Introduction
* public - All static files
* images - All images for this template
* src - Content all the react file
* components - All components with relevant SCSS
* pages - All pages on that template
* scss - Common SCSS file
* data - All content (data) of the template
* app.jsx - Starting poing of react components
* main.jsx - Entry poing of react app
* index.html - Static index page.
* package.json - All packages have information
* node_modules - After install Davis you can see this folder, this folder content all installed package.
Template Data
* We are creating a JSON file called HomePageData.json, all data comes from that JSON file
* If you want to change any type of content please open HomePageData.json file and change or update your data.
* On that file, we separate all sections of data, like hero, socialBtns, brands, etc. Just open it you will understand.

Pages and Components Info
* Home (/pages/Home.jsx)
* Common Components:
* Header (/components/Header)
* Footer (/components/Footer)
* Template Features:
* ES6+
* React JS 18.2.0+
* Dependencies
Here are the dependencies list which being used in the Davis React Template:

`HTML          "dependencies": {`
              `"aos": "^2.3.4",`
              `"bootstrap": "^5.3.0",`
              `"gsap": "^3.12.2",`
              `"html-react-parser": "^4.2.0",`
              `"react": "^18.2.0",`
              `"react-dom": "^18.2.0",`
              `"react-router-dom": "^6.14.2",`
              `"react-scroll": "^1.8.9",`
              `"react-slick": "^0.29.0",`
              `"sass": "^1.63.6",`
              `"slick-carousel": "^1.8.1"`
            `},`
            `"devDependencies": {`
              `"@iconify/react": "^4.1.1",`
              `"@types/react": "^18.2.14",`
              `"@types/react-dom": "^18.2.6",`
              `"@vitejs/plugin-react": "^4.0.1",`
              `"eslint": "^8.44.0",`
              `"eslint-plugin-react": "^7.32.2",`
              `"eslint-plugin-react-hooks": "^4.6.0",`
              `"eslint-plugin-react-refresh": "^0.4.1",`
              `"vite": "^4.4.0"`
            `}`
        
Fonts
By default, the template loads [Inter](https://fonts.google.com/specimen/Inter?query=Inter) and [Open Sans](https://fonts.google.com/specimen/Open+Sans?query=Open) font from Google Web Font Services, you can change the font with the one that suits you best.

You will find the font code in the "scss/default/_typography.scss

CSS@import url("https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Open+Sans&display=swap");
                    
Icons
We use [Iconify](https://icon-sets.iconify.design/) package for icon.
For use [Iconify](https://icon-sets.iconify.design/), go to [Iconify](https://icon-sets.iconify.design/) site, search your icon, select react and use that react component.

Deploy
For deploy first run the command npm run build or yarn build
Now you will get build folder.
Using an FTP Client (such as Filezilla or Total Commander), you will need to upload all of the contents of the 'build' folder to your server.