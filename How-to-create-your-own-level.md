## How to create your own level

1. Install Tiled Map Editor from here:
   [https://thorbjorn.itch.io/tiled](https://thorbjorn.itch.io/tiled)
2. Create a new map with settings
   - Orientation: Orthogonal
   - Tile layer format: CSV
   - Tile render order: Right Down
   - Map size: fixed, with Width and Height as you wish, but preferably at least 23 on Width and 12 on Height to fill the whole screen
   - Tile size: recommended 64 x 64 px, but you can choose other size if you have appropriate sized tileset for terrain
3. Every map has to have those 3 layers: Image layer, Tile layer and Object layer, so add them

![](https://github.com/Naimad1CZ/LeapingElements/blob/master/screenshots/Tiled1.png)

4. In Image layer, choose an image that will serve as a background. The image has to have at least 768px in height (to fill the whole screen) and will be repeated horizontally.
5. In Tile layer, you will be placing terrain blocks in the grid. Create a new Tileset (based on a single image or collection of images) or import existing by choosing Map -\&gt; Add external Tileset and choose a file with .tsx extension. You can import a game&#39;s default tileset by choosing a file DefaultTileset.tsx in /src/main/resources/Objects. All tiles have to have a custom property &quot;kind&quot; with one of values: {&quot;solid&quot;, &quot;water&quot;, &quot;air&quot;}. DefaultTileset has those properties already set.
6. In Object layer, you will be placing all the other objects. Create a new Tileset (based on a collection of images of objects) or import existing Tileset (default Tileset for objects is DeaultObjects.tsx in src/main/resources/Objects). Objects can have their own skin, and there can be multiple objects with the same properties, but different skin. Every object has mandatory property &quot;class&quot; with one of the values: {&quot;Hero&quot;, &quot;SimpleEnemy&quot;, &quot;Turret&quot;, &quot;Star&quot;}.
   - Hero – they can have a property &quot;type&quot; with one of values {&quot;fire&quot;, &quot;ice&quot;}. In this case, they have properties &quot;movementSpeed&quot;, &quot;jumpSpeed&quot;, &quot;swimmingSpeed&quot;, &quot;lives&quot; and &quot;HUDImageSource&quot; as optional (will be filled with some default values), otherwise (if type is not specified or has other value) they have &quot;HUDImageSource&quot; mandatory.
       * movementSpeed – info about speed of the hero (default 280 for &quot;fire&quot;, 250 for &quot;ice type&quot;, 300 for other), must be a number
       * jumpSpeed – info about jump height of the hero (default 410 for &quot;fire&quot;, 250 for &quot;ice type&quot;, 350 for other), must be a number
       * swimmingSpeed – info about swimming speed, (default 0 for &quot;fire&quot;, 120 for &quot;ice type&quot;, 0 for other) put 0 if the hero should drown in water, must be a number
       * lives – how much lives does the hero have at the start of the level (default 3 for &quot;fire&quot;, 4 for &quot;ice type&quot;, 3 for other), must be an integer
       * HUDImageSource – path to the file (with the base repository /src/main/resources/) with the image of the hero that will be displayed on the top of the screen (default &quot;Objects/HeroFireSmall.png&quot; for &quot;fire&quot;, &quot;Objects/HeroIceSmall.png&quot; for &quot;ice&quot;). Specifying the path of image that doesn&#39;t exist in base game might result in a need of the recompilation of the game.
   - SimpleEnemy – they have only one mandatory property &quot;routeLength&quot; which means, how much distance (in pixels) to the right should the enemy go before going back to the original position (and repeat the route)
   - Turret – they have a mandatory property &quot;type&quot; with one of the values {&quot;fire&quot;, &quot;ice&quot;, &quot;combined&quot;}, a mandatory property &quot;shootingAngle&quot; meaning the angle (in degrees) at which the turret should shoot, with 0 meaning to shoot down and 90 meaning to shoot right. Must be a number. Also, there are optional properties &quot;shootingInterval&quot;, &quot;shootingSpeed&quot; and &quot;pathToBulletImage&quot;.
       * shootingInterval – info, how often (in seconds) the turret shoots, default to 1.5, must be a number.
       * shootingSpeed – info, how fast is a projectile shot by a turret, default to 400, must be a number
       * pathToBulletImage - path to the file (with the base repository /src/main/resources/) with the image of the projectile shot by the turret.(default &quot;Objects/BulletFire.png&quot; for &quot;fire&quot;, &quot;Objects/BulletIce.png&quot; for &quot;ice&quot;, &quot;Objects/BulletCombined.png&quot; for &quot;combined&quot;). Specifying the path of image that doesn&#39;t exist in base game might result in a need of the recompilation of the game.
   - Star – they have an optional property &quot;value&quot; which says how many score points will the player get for claiming this star. Default to 1, must be an integer. Take note that the level is completed when the score is equal or higher to the sum of scores of all start in the level (which means that if you want to make a level, where the player doesn&#39;t have to get all stars, make some star/stars with negative value)

![](https://github.com/Naimad1CZ/LeapingElements/blob/master/screenshots/Tiled2.png)

7. Save the file and load the level from the game and enjoy your custom level! You can also send it to me via mail to DWaloszek@seznam.cz, and I might add it to the game :) Also, contact me in case of any troubles, and I will try to help you.