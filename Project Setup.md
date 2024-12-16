# This project set up

This project uses Express.js to serve content. After running `npm run dev` you should have a url in the the terminal to bring to the project.

## server/index.js

`server/index.js` is the entry point for the app. 'server' is a folder which can eventually contain more server files. `server/index.js` serves the files of the app (html, css, js files). It is written to dynamically reflect the folder structure of the `pages` directory and the `playground-pages` directory. Also, it can serve files from the `assets` folder.

## app/

This is the directory containing all the frontend logic for the app. The app directory has sub-directories for organization

### assets/

Statically served files exist in this folder. (via `server/index.js`)

#### assets/styles

Global style sheets (compiled by Sass)

> NOTE: Because these styles are commonly imported, I've added a shortcut url (via `server/index.js`) for importing styles.  `<link rel="stylesheet" href="/global-styles.css">`

#### assets/card-skins

Currently holds the image sprite of card faces. 

#### assets/webpack

Contains the webpack build files for the components

> NOTE: Because components are commonly imported, I've added a shortcut url (via `server/index.js`) for importing components.  `<script src="/components"></script>`


### components/

The components folder contains the HTML component source files each within their own component folder. But this root folder also contains two important files: 
- `custom-html-element.js` which is has a helper function for creating custom HTML components. You most likely won't need to edit this file.
- `registerComponents.js` is the file that `webpack.components.config.js` points to, and every time you create a new component, make sure to register it there.


Custom HTML elements are a method which lets you define any amount of markup/styling/logic and bind this data to an html tag, which you can name. This method helps to reduce bloat in your code base by allowing refactoring. 

I have found custom HTML components to be more flexible than some established frontend frameworks because the components are easy to interact with from outside the component when it comes to HTML/CSS/JavaScript. This allows for even more customization when using the components.

> NOTE: There are other ways to create templates. You can also create custom HTML templates via Express.js. If you use a server approach, you can install and use a template engine of your choice and integrate it with express, or use JavaScript template strings. 

You can pass values to custom html components through inline attributes, and or by calling a method that every component has (via `custom-html-element.js`) to set the data.

### pages/

These are the actual pages a user would be visiting. Each page should be a folder. The folder name is the slug url. The folder acts as a static folder like `assets` and you can add additional files within page folders.

### playground-pages/

These are similar to the regular pages. I added these in case a developer wants to experiment with an idea. 

## webpack.components.config.js

> JavaScript is good at importing JavaScript files and json files out-of-the-box. A bundler helps with importing all of the other file types you might need.

This file points to `app/components/registerComponent.js`. It simply resolves an import tree into a single file.

The important part is the `module.rules` array. This is where I can customize how imports are handled.

I have a special rule to be aware of, and is the handling of `txt` files. I use the file type `index.html.txt` for custom HTML elements. Webpack imports these files as strings... Because of this the component files can be written with template strings.

You can pass values to custom html components through inline attributes, and or by calling a method that every component has (via `custom-html-element.js`) to set the data.

