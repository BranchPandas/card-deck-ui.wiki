# Welcome to the Wiki, where you can find info to help you develop on this project

1. Start by going to a new directory on your machine and running `git clone https://github.com/BranchPandas/card-deck-ui.git; git clone https://github.com/BranchPandas/card-deck-ui.wiki.git`
   1. This will create two local git repos for this project, one for the codebase and another for this Wiki.
   2. Contribute to both!
2. Run `cd card-deck-ui; npm install;`
   1. This will move to the correct directory and install packages for this project (See `package.json`)
3. Spin up the project locally by running `npm run dev`
   1. This is a special command in `package.json` scripts.
   2. This command uses a package called concurrently to spin up multiple services in a single terminal
      1. (Without it, you would have to open a new terminal for each and run the commands separately) 

---

## Now you can start developing this project

Explore the project specs  

If you have questions, please document the questions in this wiki under the Questions wiki page.








# What will the UI look like?

# Animation technique 
    transition position styles

# CSS technique  

    Using a projection method to get a card to animate to correct location

# Custom components
    The ability to use html tag syntax for components
    Grouping logic, styles, markdown.
    Markdown to also be dynamic 
    A way to communicate with elements within templates


--- 

# Tasks to assign

- Create repo
  - file structures
  - bundler
  - server.js
- Create components
  - cards
    - Players cards
      - 3D plane
    - Opponents Cards
      - 3D plane
  - Player hand
    - Fan of cards
  - Table
    - 3D plane

# Research

- How to access the gyroscope API in browsers which have it.
- The Projection method for moving cards to the table. 
- Getting a sprite and a method which cast images to html cards


## Tasks

1. Create File Structure
   1. Create directory app/pages
      1. Create a demo page for WIP
      2.  Each page can have index.html, index.js, and styles.css file
   2. Create an express server that treats every directory of app/pages/<ex-directory-name>/ as a static folder
      1. app/pages/<page-slug>/*.*
         1. Each page can have index.html, index.js, and styles.css file
   3. The express server should also server a root level static folder for assets and other files.
   4. Set up a webpack configuration for custom components
      1. Create app/components directory
         1. component folders 
            1. index.html.txt
            2. index.scss.txt
            3. index.js
         2. Add the component utility method


    


