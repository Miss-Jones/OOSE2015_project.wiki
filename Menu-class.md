# Documentation

## `public Menu(int state)`

Menu state

 * **Parameters:** `state` — the int: The state

## `@Override  public void init(GameContainer gc, StateBasedGame sbg) throws SlickException`

Creates the path to the images for each instance of the GUI images

## `@Override  public void render(GameContainer gc, StateBasedGame sbg, Graphics g)throws SlickException`

Used for drawing the GUI of the menu

## `@Override  public void update(GameContainer gc, StateBasedGame sbg, int delta)throws SlickException`

Takes the mouse position and enters either of the instances in the main menu when clicked. <br> Makes sounds in playmode and when exiting.

## `@Override  public int getID()`

returns the integer getID <br> This is an override function