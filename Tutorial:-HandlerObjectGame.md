
***


### Presentation

The *HandlerObjectGame* allows to handle many objects, in order to update and render them.
It is possible to add and remove objects while using the handler. Changes will be performed at the end of the handler update.

--

### Define an object type

`AbstractObject.java`

```java
public class AbstractObject
        extends ObjectGame
{
    public AbstractObject()
    {
        super(new SetupGame(Media.get("object.xml")));
    }

    public void update(double extrp)
    {
        System.out.println("I am updating: " + this);
    }

    public void render(Graphic g)
    {
        System.out.println("I am rendering: " + this);
    }
}
```

--

### Implement the handler

`Handler.java`

```java
public final class Handler
        extends HandlerObjectGame<AbstractObject>
{
    public Handler()
    {
        super();
    }

    @Override
    protected void update(double extrp, AbstractObject object)
    {
        object.update(extrp);
    }

    @Override
    protected void render(Graphic g, AbstractObject object)
    {
        object.render(g);
    }
}
```


### Program test

`AppGameHandler.java`

```java
public final class AppGameHandler
{
    public static void main(String[] args)
    {
        Engine.start("Handler", Version.create(1, 0, 0), Media.getPath("resources", "handler"));

        final Handler handler = new Handler();
        handler.add(new AbstractObject());
        handler.add(new AbstractObject());

        for (int i = 0; i < 2; i++)
        {
            handler.update(1.0);
            handler.render(null);
        }
    }
}
```

--

### Conclusion

You can now update a series of object, and render them. New objects can be added at any time.