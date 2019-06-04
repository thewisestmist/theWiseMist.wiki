*** start screen
- this is a modal that covers the game view
- ask user for name and a keyword
- need 2x input type=text 
- put name and keyword in global state (App.js)
- once they've entered that keyword, do API call with keyword as search parameter
- if no return: API call with random method
  -- else: if multiple returns, choose one at random
  -- else: if API call fails altogether, store a pre-made backup advice message
- once the name & keyword are entered, user clicks 'start' button to start maze
- 'start' button hides modal and we're ready to play!

*** maze
- maze grid is held in a 2D array at the global state
  -- in that array, walls are 1, empty space is 0
  -- the Wise Mist is 9
- user position (x,y) is held in global state
- on desktop:
  -- bind arrow keys to event listeners
- on mobile:
  -- display arrow buttons that do the same as the arrow keys on desktop
- on click of arrow key, check location adjacent to user position (x,y) in maze grid
  (e.g.: if click right, check userLocation(x+1, y) )
  -- if there's a wall at that location, do nothing
  -- if it's clear, update the user's (x,y) position 
  -- if that location is 9, the user has reached The Wise Mist and has won!


*** on successful maze completion
- show The Wise Mist modal which:
  -- display CSS animated image of Misty
  -- display message saying 'congratulations, {userName}!'
  -- display advice message


