# Documentation

## `Level()`

Level constructor

## `public void SetMap(String m)`

Takes this.map and sets it to a new TiledMap with this.mapName

 * **Parameters:** `m` — the String: changes this.mapName

## `public void SetMap(String m, String soundlocation)`

Used for the sound on the map

 * **Parameters:**
   * `m` — the String: changes this.mapName
   * `soundlocation` — the String: takes a string as argument for the sound location

## `public TiledMap GetMap()`

Returns the TiledMap this.map

 * **Returns:** this.map the TiledMap

## `public String GetMapName()`

Returns the String GetMapName

 * **Returns:** this.mapName the String

## `public void playSound()`

Used for playing the sound

## `public void stopSound()`

Used for stopping the sound

## `public void SetHitBox(String h)`

Sets the hitbox on the layer of that map

 * **Parameters:** `h` — the String:

## `public int GetIndexLayer()`

Returns the int GetIndexLayer

 * **Returns:** this.hitboxLayer the integer

## `public Shape[][] GetHitbox()`

Returns the Shape array GetHitbox

 * **Returns:** this.hitbox the Shape[]

## `public boolean[][] GetBlocked()`

Returns the 2d boolean array GetBlocked

 * **Returns:** this.blcoked the boolean

## `public void SetBlocked(int x, int y, boolean b)`

Sets up the block based on x-y coordinates

 * **Parameters:**
   * `x` — the integer: the x position
   * `y` — the integer: the y position
   * `b` — the boolean: true or false

## `public int GetHeight()`

Returns the integer GetHeight

 * **Returns:** this.map.getHeight the int

## `public int GetWidth()`

Returns the integer GetWidth

 * **Returns:** this.map.getWidth the int