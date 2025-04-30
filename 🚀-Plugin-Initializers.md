## Plugin Initializers 🚀

jplugin supports three built-in strategies:

- **Constructor-based**

  > 📄 **This is the default initializer:** If no one is specified, the constructor initializer will be used.

  Invokes your class’s constructor (default), defining the generated instance as the **plugin's instance**.
  It also auto-close/flush the instance (if implements respectives `Closeable` and/or `Flushable` classes) during plugin interruption.

  ```java
  // The @Initializer annotation is not necessary since it's the default initialization mechanic.
  //@Initializer(type = ConstructorPluginInitializer.class)
  @Plugin
  public class CtorPlugin {
      public CtorPlugin() {
          System.out.println("🔧 Initialized with context!");
      }
  }
  ```

  **Key Points**
   - The constructor can have any visibility modifier (private, public, protected or package-protected);
   - The constructor optionally can have a [PluginContext](https://github.com/odanielmeinicke/jplugin/blob/main/src/main/java/dev/meinicke/plugin/context/PluginContext.java) parameter, to retrieve further information about the plugin during initialization;
   - If there are two constructors available (one with PluginContext and one without it), the constructor with the PluginContext parameter will have priority;
   - During plugin interruption, the instance can be notified using the `Closeable` or `Flushable` interfaces:
      - If the instance implements `Closeable`, `close()` is invoked.
      - If the instance does not implement `Closeable` but does implement `Flushable`, `flush()` is invoked.

- **Static-based**  
  Does nothing, only load the class if not loaded yet.
  You can use the class `static {}` as "initializer method".
  This initializer doesn't have a plugin's instance.

  ```java
  @Initializer(type = StaticPluginInitializer.class)
  @Plugin
  public class StaticOnly {
      static {
          System.out.println("🏛️ Static init at class load, but this can be fired by loading the class using others ways.");
      }
  }
  ```

- **Method-based**  
  Calls static `initialize` and `interrupt` methods:

  ```java
  @Initializer(type = MethodPluginInitializer.class)
  @Plugin
  public class MethodPlugin {
      public static void initialize() {
          System.out.println("🔧 Method init with context");
      }
      public static void interrupt() {
          System.out.println("🔒 Clean shutdown");
      }
  }
  ```

  ```java
  @Attribute(key = "initialization method", type = String.class, string = "start")
  @Attribute(key = "interruption method", type = String.class, string = "teardown")
  
  @Initializer(type = MethodPluginInitializer.class)
  @Plugin(description = "This one uses custom initialization method names via attributes!")
  public class MethodPlugin {
      public static void start(PluginContext ctx) {
          System.out.println("🔧 Method init with context");
      }
      public static void teardown() {
          System.out.println("🔒 Clean shutdown");
      }
  }
  ```

  **Tip**
   - Method names can be customized via `@Attribute` (see below).

  **Key Points**
   - `initialize` method may return anything, the returned object will be the **plugin's instance**; If void, no instance will be assigned to the plugin;
   - `initialize` method optionally can have a [PluginContext](https://github.com/odanielmeinicke/jplugin/blob/main/src/main/java/dev/meinicke/plugin/context/PluginContext.java) parameter, to retrieve plugin details at runtime;
   - `interrupt` method may have a parameter representing the object instance, must be assignable with the **plugin's instance** (returned by `initialize` method before);
   - Both initialization methods can have any visibility modifier (public, private, protected or package-protected).
   - Both initialization methods MUST be static.
   - If no valid interrupt method is found or an error occurs, the framework attempts an automatic cleanup using interfaces implemented by the plugin instance (if one exists):
      - Works only if the there's a valid **plugin's instance**.
      - If the instance implements `Closeable`, `close()` is invoked.
      - If the instance does not implement `Closeable` but does implement `Flushable`, `flush()` is invoked.

  **Attribute configurations**
   - `initialization method` - **String**: Specifies the exact name of the method used to initialize the plugin.
   - `interruption method` - **String**: Specifies the exact name of the method used to interrupt the plugin.

  **Note:** Those attributes can have customized class if specified a `#` character separating full class name and method name. (e.g. `com.myapp.plugins.MyPluginInitializerClass#initialize` will use the `initialize` method from the class `com.myapp.plugins.MyPluginInitializerClass`). This will try to find the class using `Class.forName(String)` method at the same ClassLoader the plugin is being initialized/interrupted!

## 🛠️ Creating a Custom Plugin Initializer

`PluginInitializer` is the primary extension point in jplugin for defining *how* a plugin class (annotated with `@Plugin`) is transformed into a running component. By writing your own initializer, you control:

- Annotation and metadata interpretation
- Dependency and category resolution
- Generation of a tailored `PluginInfo.Builder`
- Custom startup & shutdown logic

---

### 1. Define the Initializer Class

Create a new class that **implements** `dev.meinicke.plugin.initializer.PluginInitializer`.  
Give it a private or package‐protected no-arg constructor (to encourage singleton use):

```java
public final class MyCustomInitializer implements PluginInitializer {

    // Prevent arbitrary instantiation; framework can still reflectively create one
    private MyCustomInitializer() { }
    
    @Override
    public PluginInfo.Builder create(
        Class<?> reference,
        String name,
        String description,
        Class<?>[] dependencies,
        String[] categories,
        PluginContext context
    ) throws InvalidPluginException {
        // TODO: build and return your custom BuilderImpl
    }
}
```
    
---

### 2. Implement the `create(...)` Method

This single method must:

1. **Validate** the plugin class and its annotations (`@Plugin`, `@Dependency`, `@Category`, etc.)
2. **Optionally transform** or infer `name` / `description` if null
3. **Enforce** dependency ordering and category membership
4. **Construct** a `PluginInfo.Builder` (often a custom subclass of `AbstractPluginBuilder`)
5. **Return** the builder, ready for `build()` and later `start()`

Inside `create(...)`, you might:

- Call `builder.name(name != null ? name : reference.getSimpleName());`
- Inspect `PluginContext.getMetadata()` or `getAttributes()`
- Apply additional handlers via `builder.getHandlers().add(...)`
- Set a custom priority: `builder.priority(100);`

> I'd suggest you to use the [AbstractPluginBuilder](https://github.com/odanielmeinicke/jplugin/blob/main/src/main/java/dev/meinicke/plugin/initializer/AbstractPluginBuilder.java), it already contains some implemented features 😎 — Meinicke

---

### 3. Custom Builder and Lifecycle

Typically, you define an inner `BuilderImpl` that extends `AbstractPluginBuilder`:

```java
private final class BuilderImpl extends AbstractPluginBuilder {

   BuilderImpl(Class<?> ref, String name, String description, Class<?>[] dependencies, String[] cats, PluginContext ctx) {
      super(ref, ctx, name, description, dependencies, categories);
   }

   @Override
   public PluginInfo build() {
      // Return a PluginInfo with custom start/stop behavior
      return new PluginInfo(
              getReference(),
              getName(),
              getDescription(),
              /* ... */  getContext(),
              /* custom priority */ getPriority()
      ) {
         @Override
         public void start() throws PluginInitializeException {
            // custom startup logic
         }

         @Override
         public void close() throws PluginInterruptException {
            // custom shutdown logic
         }
      };
   }
}
```

---

### 4. Wire It Up

Annotate your plugin classes to use the new initializer:

```java
@Initializer(type = MyCustomInitializer.class)
@Plugin(name="SpecialPlugin", description="Uses custom initializer")
public class SpecialPlugin {
    // Your plugin implementation...
}
```

When the framework discovers `SpecialPlugin`, it will invoke **your** `create(...)` method, then call `build()` and `start()` on the returned `PluginInfo`.

---

### 5. Tips & Best Practices

- **Reuse `PluginContext`** to access other plugins, metadata, and runtime attributes.
- **Leverage handlers** (`PluginInfo#getHandlers()`) to plug into additional lifecycle events.
- **Fail fast**: throw `InvalidPluginException` if required annotations or methods are missing.
- **Minimal reflective logic** in `start()`/`close()`: keep `create(...)` lightweight and declarative.
- **Test thoroughly**: ensure your initializer correctly orders dependencies and handles shutdown cleanly.

---

With these steps, you can craft a fully custom initialization strategy that integrates deeply with your application’s requirements—unlocking the full power of jplugin’s flexible, annotation‐driven architecture. 🚀