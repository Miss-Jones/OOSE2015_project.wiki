# Documentation

## `public Play(int state)`

play state

 * **Parameters:** `state` — the integer: The state

## `@Override public void init(GameContainer gc, StateBasedGame sbg)throws SlickException`

Set images for the power up and for the coin <br> Set the maps with the matching level <br> Set the hitbox with the matching level <br> Set the animations to the player when moving up, down, left, right <br> Set the path for the player <br> Set the animations for each ghost when moving up, down, left, right <br> Set the path for the ghosts <br> Loads a custom font and sets its size

## `@Override public void render(GameContainer gc, StateBasedGame sbg, Graphics g)throws SlickException`

Used for drawing the coins around the map <br> Sets up the size and placement of the GUI The commented part makes the path of the ghost visible with the matching color to the ghost (e.g. red ghost, red path, etc.)

## `@Override public void update(GameContainer gc, StateBasedGame sbg, int delta)throws SlickException`

Update: updates different values for e.g. movement and sprites depending on the delta time

## `@Override public int getID()`

returns the integer getID <br> This is an override function