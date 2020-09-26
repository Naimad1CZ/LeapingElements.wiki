If you want to implement some object differently, you can create a plugin. Just add a new (Maven) module to the game with dependency on PluginAPI module. Then you implement plugin by creating 5 non-abstract classes, each of them extends one of the [AbstractEnemy, AbstractHero, AbstractTurret, AbstractProjectile, AbstractStar].

Then you create a MANIFEST.MF file in src/main/resources/META-INF folder and add those rows:
```
AbstractEnemy: <your_path>
AbstractHero: <your_path>
AbstractProjectile: <your_path>
AbstractStar: <your_path>
AbstractTurret: <your_path>
```
where `<your_path>` is where your class that extends given abstract class lies in src/main/java filder. For example, if you have file MyEnemy.java in src/main/java/my_implementation filder, you write `my_implementation.MyEnemy`.

Then you create a JAR artifact from that module. And then you can load it as your own plugin.

It's recommended to put your plugins (packed in JAR) to /plugins folder.