# Documentation

## `Player(int x, int y, int l, String n)`

 * **Parameters:**
   * `x` — the int: x coordinate of player
   * `y` — the int: y coordinate of player
   * `l` — the int: lives of the player
   * `n` — the String: the name of the player

## `public String GetName()`

gets the name of the player using a string

 * **Returns:** this.name the String

## `public void SetScore(int s)`

Sets the score

 * **Parameters:** `s` — the integer:

## `public int GetScore()`

gets the score

 * **Returns:** this.score the integer

## `public void SetCoinsEaten(int x)`

set the coins eaten

 * **Parameters:** `x` — the integer: coins eaten

## `public int GetCoinsEaten()`

gets the coins eaten

 * **Returns:** this.coinseaten the int

## `public int getMAXcoins()`

Gets the max coins of the level

 * **Returns:** this.MAX.coins the int

## `public int getLives()`

get the lives

 * **Returns:** this.lives the integer

## `public void setLives(int l)`

sets the lives

 * **Parameters:** `l` — the integer: lives

## `public boolean WIN()`

Checks if coins eaten is equal or above the max coins of the level

 * **Returns:** true if coins eaten is more than max coins, else false

## `public void SetDieAni(String img1, String img2, String img3,String img4, String img5, String img6,String img7, String img8, String img9,String img10, String img11, String img12, int dur)`

sets the die animation, based in the location of the images

 * **Parameters:**
   * `img1` — the String: First image
   * `img2` — the String: Second image
   * `img3` — the String: Third image
   * `img4` — the String: Fourth image
   * `img5` — the String: Fifth image
   * `img6` — the String: Sixth image
   * `img7` — the String: Seventh image
   * `img8` — the String: Eighth image
   * `img9` — the String: Ninth image
   * `img10` — the String: Tenth image
   * `img11` — the String: Eleventh image
   * `img12` — the String: Twelfth image
   * `dur` — the integer: Duration in miliseconds

## `public Animation getDieAni()`

gets the die animation

 * **Returns:** this.die the Animation

## `public void die()`

If the Player dies, remove a live and play the die sound

## `@Override public void movePath(Level map)`

Moves the path which is calculated <br> this is an override method

## `@Override public void SetTargetPos(TiledMap map, int collisionLayerId)`

Sets the target position<br> this is an override method

## `@Override public void SetPath(Level map)`

Sets the path<br> this is an override method

## `public void GoStepRight(TiledMap map, int moveableLayerId)`

Put one step to the right of the end of the path

 * **Parameters:**
   * `map` — the TiledMap: input the current map
   * `moveableLayerId` — the integer: what layer to move on

## `public void GoStepLeft(TiledMap map, int moveableLayerId)`

Put one step to the left of the end of the path

 * **Parameters:**
   * `map` — the TiledMap: input the current map
   * `moveableLayerId` — the integer: what layer to move on

## `public void GoStepUp(TiledMap map, int moveableLayerId)`

Put one step up at the end of the path

 * **Parameters:**
   * `map` — the TiledMap: input the current map
   * `moveableLayerId` — the integer: what layer to move on

## `public void GoStepDown(TiledMap map, int moveableLayerId)`

Put one step down at the end of the path

 * **Parameters:**
   * `map` — the TiledMap: input the current map
   * `moveableLayerId` — the integer: what layer to move on