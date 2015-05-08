# Documentation

## `public SimpleMap(TiledMap map, int blockingLayerId)`

Takes this.map and set it to the map <br> Takes this.blockingLayerId and set it to the blockingLayerId <br>

 * **Parameters:**
   * `map` — the TiledMap: makes this.map to the map
   * `blockingLayerId` — the integer: makes this.blockingLayerId to the blockingLayerId

## `@Override public boolean blocked(PathFindingContext ctx, int x, int y)`

Used for checking if there is a wall or not on the path.<br> This is an override method

 * **Returns:** map.getTileId the boolean

## `@Override public float getCost(PathFindingContext ctx, int x, int y)`

Get cost of every tile<br> this is an override method

## `@Override public int getHeightInTiles()`

gets the height of the tiles<br> this is an override method

 * **Returns:** map.getHeight the integer

## `@Override public int getWidthInTiles()`

gets the width of the tiles<br> this is an override method

 * **Returns:** map.getWidth the integer

## `@Override public void pathFinderVisited(int arg0, int arg1)`

checks if the path have been visited using arguments 0 and 1 this is an override method