Front End Project Structure
Public/Src/App.js is the file that index.html opens to start web page.
-Routes to /home and opens Home component which displays the modal component to enter game info
  -- GameInfo modal component then uses cookies to open customized GameBoard component in /game_board
-Routes to /game_board and opens GameBoard component and displays non 