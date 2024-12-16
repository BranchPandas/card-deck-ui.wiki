# This project set up

This project uses Express.js to serve content. After running `npm run dev` you should have a url in the the terminal to bring to the project.

## server/index.js

`server/index.js` is the entry point for the app. 'server' is a folder which can eventually contain more server files. `server/index.js` serves the files of the app (html, css, js files). It is written to dynamically reflect the folder structure of the `pages` directory and the `playground-pages` directory. Also, it can serve files from the `assets` folder.

## app/

This is the directory containing all the frontend logic for the app. The app directory has sub-directories for organization

### assets/

Currently holds the image sprite of card faces. The name of the image reflects the image source.

### components/

These are HTML component source files. They use a method which lets you define the name of a new custom html element, and you can tie any amount of markup/styling/logic to this html tag. This helps to reduce bloat in your code base by allowing refactoring.

I have found them to be more flexible than some established frontend frameworks because the components are easy to interact with from outside the component. This allows for even more customization when using the components.

> NOTE: You can also create custom html templates via Express.js. If this approach is use and complex logic is needed within the template, you can install and use a template engine of your choice and ingrate it with express. 

#### component-builds.js

This file is the bundled output of the webpack.components.config.js file. 
You can import all components in to a page (or playground page) by adding `<script src="/components"></script>`

### pages/

### playground-pages/

## webpack.components.config.js