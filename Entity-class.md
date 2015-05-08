# Documentation

## `Entity()`

Constructor where we initialize all the values

## `public Shape getHitBox()`

returns the Shape getHitBox, which has the position x,y and a box of 32*32 pixels

 * **Returns:** new Rectangle

## `public void Move(int del, int height, int width)`

Move is an update that starts the movement of the entities

 * **Parameters:**
   * `del` — the integer: The Delta time
   * `height` — the integer: Height of the screen
   * `width` — the integer: Width of the screen

## `public void MoveUp()`

Controls the direction up, by setting the speed

## `public void MoveDown()`

Controls the direction down, by setting the speed

## `public void MoveLeft()`

Controls the direction left, by setting the speed

## `public void MoveRight()`

Controls the direction right, by setting the speed

## `public void StopUpDown()`

Stops up and down movement, by setting the speed

## `public void StopLeftRight()`

Stops the left and right move, by setting the speed

## `public float GetPosX()`

Returns GetPosX the float

 * **Returns:** this.posX the float

## `public float GetPosY()`

Returns GetPosY the float

 * **Returns:** this.posY the float

## `public double getSpeedX()`

Returns GetSpeedX the double

 * **Returns:** this.speedX the double

## `public double getSpeedY()`

Returns GetSpeedY the double

 * **Returns:** this.speedY the double

## `public boolean DEAD()`

Checks if the character is dead by the amount of lives there is left

 * **Returns:** true if this.lives<0, else false

## `public void SetAniUp(String first, String second, String third)`

Used for setting the animation of the character when moving upwards

 * **Parameters:**
   * `first` — the String: location for the first picture
   * `second` — the String: location for the second picture
   * `third` — the String: location for the third picture

## `public Animation GetAniUp()`

Used for getting the upwards animation

 * **Returns:** this.up the Animation

## `public void SetAniDown(String first, String second, String third)`

Used for setting the animation of the character when moving downwards

 * **Parameters:**
   * `first` — the String: location for the first picture
   * `second` — the String: location for the second picture
   * `third` — the String: location for the third picture

## `public Animation GetAniDown()`

Used for getting the downwards animation

 * **Returns:** this.down the Animation

## `public void SetAniLeft(String first, String second, String third)`

Used for setting the animation of the character when moving left

 * **Parameters:**
   * `first` — the String: location for the first picture
   * `second` — the String: location for the second picture
   * `third` — the String: location for the third picture

## `public Animation GetAniLeft()`

Used for getting the left moving animation

 * **Returns:** this.down the Animation

## `public void SetAniRight(String first, String second, String third)`

Used for setting the animation of the character when moving right

 * **Parameters:**
   * `first` — the String: location for the first picture
   * `second` — the String: location for the second picture
   * `third` — the String: location for the third picture

## `public Animation GetAniRight()`

Used for getting the right moving animation

 * **Returns:** this.down the Animation

## `public void SetSprite(Animation s)`

Used to set the animation of the sprite

 * **Parameters:** `s` — the Animation: this.sprite is set to s

## `public Animation GetSprite()`

Used to get the animation of the sprite

 * **Returns:** this.sprite the Animation

## `public int[] GetAnimationDuration()`

Using an array to retrieve the duration of the animation

 * **Returns:** this.anidur the integer array

## `public void SetAnimationDuration(int[] a)`

Set the duration of the animation in the integer array

 * **Parameters:** `a` — the integer array: The animation duration should only hold 3 values

## `public void SetTargetPos(TiledMap map, int collisionLayerId)`

Setting the collisionLayerId with the TiledMap so that the collision matches the Layer ID of the TiledMap

 * **Parameters:**
   * `map` — the TiledMap: based on the TiledMap
   * `collisionLayerId` — the integer: based on the collisionLayerId

## `public void SetPath(Level map)`

Creating a path based on the free space between the walls of the TiledMap, based on the collisionLayerId

 * **Parameters:** `map` — the Level: based on the level

## `public void movePath(Level map)`

Making it possible to move on the path created from SetPath in the 4 directions(up,down,left,right)

 * **Parameters:** `map` — the Level: based on the level

## `public Shape[] getPathHitbox()`

Creating a hitbox for the path, for moving around

 * **Returns:** temp the Shape[]: getting the hitbox

## `public int getPathLenght()`

Getting the length of the path

 * **Returns:** this.path.getLength the integer