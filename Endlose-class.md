# Documentation

## `Endlose(int state)`

State when the game is over by loosing to no more lives

 * **Parameters:** `state` — the integer: the state

## `@Override  public void init(GameContainer gc, StateBasedGame sbg)throws SlickException`

Loads a custom font and sets its size <br> Opens the location for the pictures used

## `@Override  public void render(GameContainer gc, StateBasedGame sbg, Graphics g)throws SlickException`

Used for drawing the size of the fonts <br> The score is also displayed

## `@Override  public void update(GameContainer gc, StateBasedGame sbg, int delta)throws SlickException`

Update is used for maneuvering the mouse on the screen and clicking on the menu or play again, working like a button

## `@Override  public int getID()`

returns the integer getID <br> This is an override function