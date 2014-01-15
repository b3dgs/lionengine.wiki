***

### Presentation

The *FactoryGame* is designed to create new object instances from an enumeration type, solving its dependencies on other classes.
This way it is really easy to create a new object, regardless of what it needs to be created.

To handle the dependencies, a *SetupGame* per type will be created by the factory when initializing it. Requirements must be linked to the *SetupGame* from the factory during this process.
Once this step is over, a simple call to *create()* will provide a new instance of the type (it will internally link the *SetupGame* and the type to perform the construction with the additional object parameters).

The *SetupGame* is used to share data between multiple instances of an object. The minimum requirement is a configuration file, in XML. It is used to define some object properties.
Basically, you must create one XML file per type.

--

### Define a type

This type will be used to identify the object we will create with the factory.

`Type.java`

```java
public enum Type
{
    TYPE1,
    TYPE2;
}
```

--

### Create the object minimal properties

```xml
<?xml version="1.0" encoding="UTF-8"?>
<object>
</object>
```

This is the minimal file content, but you can add any node you want and retrieve them in your object.
In this case, the field 'index' is just used as an example.
The requirement is simple: one XML per type.

`resources/factory/TYPE1.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<object index="1">
</object>
```

`resources/factory/TYPE2.xml`
```xml
<?xml version="1.0" encoding="UTF-8"?>
<object index="2">
</object>
```

--

### Define the setup implementation

The setup is used to resolve the dependencies problem, which are provided by the factory.
Then, as the object directly depends on the setup, it will be possible to add new dependencies without changing anything, excepted the setup.

`Setup.java`

```java
public class Setup
        extends SetupGame
{
    final Object param1;
    final Object param2;

    public Setup(Media config, Object param1, Object param2)
    {
        super(config);
        this.param1 = param1;
        this.param2 = param2;
    }
}
```

--

### Create an abstract object with additional parameters and two implementations

This is our base object, using a single argument with the setup.

`AbstractObject.java`

```java
public abstract class AbstractObject
        extends ObjectGame
{
    private final Object param1;
    private final Object param2;
    private final int index;

    protected AbstractObject(Setup setup)
    {
        super(setup);
        this.param1 = setup.param1;
        this.param2 = setup.param2;
        index = getDataInteger("index");
    }

    public Object getParam1()
    {
        return param1;
    }

    public Object getParam2()
    {
        return param2;
    }

    public int getIndex()
    {
        return index;
    }
}
```

And our two objects implementation.

`ObjectType1`

```java
public class ObjectType1
        extends AbstractObject
{
    public ObjectType1(Setup setup)
    {
        super(setup);
    }
}
```

`ObjectType2.java`

```java
public class ObjectType2
        extends AbstractObject
{
    public ObjectType2(Setup setup)
    {
        super(setup);
    }
}
```

--

### Implement the factory

The factory depends on the object type and the setup implementation used. It also provides the dependencies used by the setup.

`Factory.java`

```java
public class Factory
        extends FactoryGame<Type, Setup>
{
    private final Object param1;
    private final Object param2;

    public Factory(Object param1, Object param2)
    {
        super(Type.class);
        this.param1 = param1;
        this.param2 = param2;
    }

    public AbstractObject create(Type type)
    {
        switch (type)
        {
            case TYPE1:
                return new ObjectType1(getSetup(type));
            case TYPE2:
                return new ObjectType2(getSetup(type));
            default:
                throw new RuntimeException("Unknown type: " + type);
        }
    }

    @Override
    protected Setup createSetup(Type type)
    {
        return new Setup(Media.get(type.name() + ".xml"), param1, param2);
    }
}
```

--

### Program test

`AppFactory.java`

```java
public final class AppFactory
{
    public static void main(String[] args)
    {
        Engine.start("Factory", Version.create(1, 0, 0), Media.getPath("resources", "factory"));

        final Object param1 = new Object();
        final Object param2 = new Object();

        final Factory factory = new Factory(param1, param2);
        factory.load();

        final AbstractObject object1 = factory.create(Type.TYPE1);
        final AbstractObject object2 = factory.create(Type.TYPE2);

        System.out.println(object1.getParam1() + " - " + object2.getParam1()); // same
        System.out.println(object1.getParam2() + " - " + object2.getParam2()); // same
        System.out.println(object1.getIndex() + " - " + object2.getIndex());
    }
}
```

--

### Conclusion

You can now create multiple instances of any object type, create new types, add new parameters and extend the configuration easily.
This is the lower level factory. A more powerful version of the factory can be found in *FactoryObjectGame*.