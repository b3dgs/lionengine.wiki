***

### Presentation

The *FactoryObjectGame* improves the *FactoryGame* by creating typed objects using a generic way.
Also, the factory implementation is a bit more easer, as the configuration *Media* is already provided by the object type.
The only constraint is to extend the enumeration type with *ObjectType*, in order to make it compatible.

The *ObjectType* interface allows to get the target class instance, from the type, and also its configuration file.
This way, no more switch is needed to create instances of object from their types, as it can be done automatically by reflection.

The only one argument should always be the same, using a *SetupGame* single argument.

The utility class *ObjectTypeUtility* can be used to provide a fast implementation of an *ObjectType*.

--

### Define a type

In its default implementation, the pathName is the type name as lower case + ".xml", which is the configuration file.
So here, the configuration file for *OBJECT_TYPE1* is *object\_type1.xml*.

`ObjectType.java`

```java
public enum Type implements ObjectType
{
    OBJECT_TYPE1(ObjectType1.class),
    OBJECT_TYPE2(ObjectType2.class);

    private final Class<?> target;
    private final String pathName;

    private Type(Class<?> target)
    {
        this.target = target;
        pathName = ObjectTypeUtility.getPathName(this);
    }

    @Override
    public Class<?> getTargetClass()
    {
        return target;
    }

    @Override
    public String getPathName()
    {
        return pathName;
    }
}
```

--

### Create an abstract object with additional parameters and two implementations

`AbstractObject.java`

```java
public abstract class AbstractObject
        extends ObjectGame
{
    private final Type type;
    private final Object param;

    protected AbstractObject(Setup setup)
    {
        super(setup);
        type = setup.type;
        param = setup.param;
    }

    public Type getType()
    {
        return type;
    }

    public Object getParam()
    {
        return param;
    }
}
```

`ObjectType1.java`

```java
public final class ObjectType1
        extends AbstractObject
{
    public ObjectType1(Setup setup)
    {
        super(setup);
    }
}
```

`ObjectType1.java`

```java
public final class ObjectType2
        extends AbstractObject
{
    public ObjectType2(Setup setup)
    {
        super(setup);
    }
}
```

--

### Create the object minimal properties

`resources/factory/object_type1.xml`
```
<?xml version="1.0" encoding="UTF-8"?>
<object>
</object>
```

`resources/factory/object_type2.xml`
```
<?xml version="1.0" encoding="UTF-8"?>
<object>
</object>
```

--

### Define the setup implementation

`Setup.java`

```java
public final class Setup
        extends SetupGame
{
    final Type type;
    final Object param;

    public Setup(Media config, Type type, Object param)
    {
        super(config);
        this.type = type;
        this.param = param;
    }
}
```

--

### Implement the factory

As we used the default implementation of our *ObjectType*, all objects that can be created by the factory must be in *"factory/"* folder.
To change that, you must modify the implementation of the pathName.
You can also override *createSetup(Type type)* which is the original setup creation method, by making it more complex in order to handle different directories.
If you don't want to use internal reflection, you can define your own *create* method by using a classic switch and direct call the constructors.

`Factory.java`

```java```
public final class Factory
        extends FactoryObjectGame<Type, Setup, AbstractObject>
{
    private final Object param;

    public Factory(Object param)
    {
        super(Type.class, "factory");
        this.param = param;
    }

    @Override
    protected Setup createSetup(Type type, Media config)
    {
        return new Setup(config, type, param);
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
        Engine.start("Factory", Version.create(1, 0, 0), Media.getPath("resources"));

        final Object param = new Object();
        final Factory factory = new Factory(param);
        factory.load();

        final AbstractObject base = factory.create(Type.OBJECT_TYPE1);
        final ObjectType1 objectType1 = factory.create(Type.OBJECT_TYPE1);
        final ObjectType2 objectType2 = factory.create(Type.OBJECT_TYPE2);

        System.out.println(base.getType());
        System.out.println(objectType1.getType());
        System.out.println(objectType2.getType());

        // Parameters are the same
        System.out.println(objectType1.getParam());
        System.out.println(objectType2.getParam());
    }
}
```

--

### Conclusion

It is now possible to create type instances, without doing any cast. Just ensure that you use the same type as the enumeration target type.
Else you will have an error during the creation.