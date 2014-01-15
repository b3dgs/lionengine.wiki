***

### Presentation

The *WorldGame* is used as the main game container, rather than the *Sequence*, as it supports *save* and *load* features.
The main goal of a world is to handle the game logic update and render order.
With such a class, the *Sequence* is only used to load a *WorldGame*, update and render it, nothing more.

--

### Create the world

To show all the main features, the world will just save a simple string, and load it.
It will also display on screen the loaded string.

`World.java`

```java
final class World
        extends WorldGame
{
    private final Text text;
    private String str;

    World(Sequence sequence)
    {
        super(sequence);
        text = UtilityImage.createText(Text.SERIF, 12, TextStyle.NORMAL);
    }

    @Override
    public void update(double extrp)
    {
    }

    @Override
    public void render(Graphic g)
    {
        text.draw(g, 0, 0, str);
    }

    @Override
    protected void saving(FileWriting file) throws IOException
    {
        file.writeString("world");
    }

    @Override
    protected void loading(FileReading file) throws IOException
    {
        str = file.readString();
    }
}
```

--

### Implement the scene

The only object handled by the scene is the world, calling save and load just to show how it is working.

`Scene.java`

```java
final class Scene
        extends Sequence
{
    private static final Resolution NATIVE = new Resolution(320, 240, 60);

    private final World world;

    Scene(Loader loader)
    {
        super(loader, Scene.NATIVE);
        world = new World(this);
    }

    @Override
    protected void load()
    {
        world.saveToFile(Media.get("world.lvl"));
        world.loadFromFile(Media.get("world.lvl"));
    }

    @Override
    protected void update(double extrp)
    {
        world.update(extrp);
    }

    @Override
    protected void render(Graphic g)
    {
        world.render(g);
    }
}
```

--

### Program test

`AppWorld.java`

```java
public final class AppWorld
{
    public static final String NAME = "World";
    public static final Version VERSION = Version.create(1, 0, 0);
    private static final String RESOURCES = Media.getPath("resources", "world");

    public static void main(String[] args)
    {
        Engine.start(AppWorld.NAME, AppWorld.VERSION, AppWorld.RESOURCES);
        final Resolution output = new Resolution(640, 480, 60);
        final Config config = new Config(output, 16, true);
        final Loader loader = new Loader(config);
        loader.start(new Scene(loader));
    }
}
```

--

### Conclusion

As you can see, this is very basic. But once you will add more things in your world (such as Map, Handler...),
it will be easy to define a game saving and loading, as each complex object can be saved easily (*MapTile* already have save and load functions).
You can also implement different version of a world, and just select it from the *Sequence*, without changing any other thing.