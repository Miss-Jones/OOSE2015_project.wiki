# Documentation

## `public static final String gamename = "Pacman"`

gamename is the name of the game <br> menu is an int that saves the number of that state <br> play is an int that saves the number of that state <br> endwin is an int that saves the number of that state <br> endlose is an int that saves the number of that state

## `public Game(String gamename)`

Takes the gamename as input, and set the superclass gamename <br> also add states 0,1,2 and 3. <br>

 * **Parameters:** `gamename` — the String: The name of the game

## `@Override  public void initStatesList(GameContainer gc) throws SlickException`

Initiates the states and enters the 1st state.

## `public static void main(String[] args)`

The main, makes a new appcontainer, with the gamename <br> Sets the display mode and starts the appclication <br>

 * **Parameters:** `args` — 