Frontend powered by React
Documentation: https://reactjs.org/docs/getting-started.html
Steps to start frontend react app:
*npm install to install dependencies that have not been installed and runs npm run build automatically
*npm run build if npm install is not needed
*npm run start to start local host
*save file for changes to appear on local host

== Frontend documentation == 
The frontend framework is React. https://reactjs.org/docs/getting-started.html

=== ''' React Components '''=== 
----
==== 1. App.js ==== 
*Routes to /home and opens Home component 
*Routes to /game_board and opens GameBoard component
==== 2. Home.js Component ====  
*Component opened from App.js and routed to /home page
*Includes GameInfo modal which uses cookies to open customized GameBoard component in /game_board

==== 3. GameBoard.js Component ====  
*Component opened from App.js and routed to /game_board page
*Routes to /game_board and opens GameBoard component and displays non customized game
*Includes React Digraph import and functions for CRUD operations on nodes, edges, etc.
*Card play display and card play functions.
==== 4. Modal Components ====  
 4.1 GameInfo.js
*Called in Home Component to construct values needed to pass between modal and GameBoard to customize games
*using the user inputs in the modal via cookies.

=== ''' Front-end Integration Testing '''=== 
----
Integration testing for the front-end is done via [Cypress](https://www.cypress.io/). 
Cypress is included as a dependency in package.json.
To run Cyprus tests: 
Running `npx cypress open ` in terminal will open up a Cyprus GUI that displays the tests and allows developers to select the tests to run. Click on the desired tests and Cypress will open up a browser to run them in.