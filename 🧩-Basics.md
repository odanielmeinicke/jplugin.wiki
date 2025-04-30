# Plugin Basics Development Guide 🧩

Welcome to the **Plugins** section of jplugin! Here you’ll learn how to create, configure, and manage plugins using all the core features: dependencies, initializers, priorities, categories, and attributes. Let’s dive in! 🚀

> This is a basic guide! Do not forget to read the others wiki pages to be more inside the framework.

## 1. Creating a Basic Plugin 🔨

A plugin is simply a Java class annotated with `@Plugin`.  
Here’s the minimal setup:

```java
@Plugin
public class HelloPlugin {
  // Private to prevent instancing outside the jplugin context, just as security :)
  private HelloPlugin() {
    System.out.println("👋 Hello, World!");
  }
}
```

**Explanation**
- `@Plugin` marks the class as a plugin.
- The no-arg constructor is invoked by the default initializer.
- On startup, you’ll see “👋 Hello, World!” in the console.

---

## 2. Declaring Dependencies 🔗

If your plugin relies on others, use `@Dependency`:

```java
@Dependency(type = FooPlugin.class)
@Dependency(type = BarPlugin.class)
@Plugin(name = "BazPlugin", description = "Uses Foo and Bar")
public class BazPlugin {
  public static void initialize() {
    FooPlugin.doSomething();
    BarPlugin.doSomethingElse();
    System.out.println("✅ Baz is ready!");
  }
}
```

**Key Points**
- Classes declared at `@Dependency` must be valid plug-ins with the `@Plugin` annotation;
- Plugins `FooPlugin` and `BarPlugin` will load **before** `BazPlugin`;
- You can repeat `@Dependency` to declare multiple dependencies.

> ⚠️ **Stay alert with cyclic dependencies**:  
> Cyclic dependencies (PluginA → PluginB → PluginA) create infinite loops 🔁 and throws an exception 🛑.  
> To avoid this, **design your plugins with clear, acyclic dependency chains** ➡️.  
> If two plugins must communicate, consider using a shared interface or service plugin instead 🧩.  
> Break cycles early — they’re hard to debug later! 🕵️‍♂️

---

## 3. Choosing an Initializer 🚀

jplugin offers three core initialization strategies:

### 1. [Constructor-based](https://github.com/odanielmeinicke/jplugin/blob/main/src/main/java/dev/meinicke/plugin/initializer/ConstructorPluginInitializer.java) (default)
- Invokes your plugin’s constructor—no annotation needed unless overriding.
- Supports either a no-arg constructor or one taking a `PluginContext` (context constructor wins if present).
- Any visibility (private, protected, package, public) is allowed.
- The constructed object becomes the plugin’s instance.
- On shutdown, if the instance implements `Closeable`, `close()` is called; otherwise if it implements `Flushable`, `flush()` is called.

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

### 2. [Static-based](https://github.com/odanielmeinicke/jplugin/blob/main/src/main/java/dev/meinicke/plugin/initializer/StaticPluginInitializer.java)
- Simply ensures the plugin class is loaded; no instance is created.
- Any static initializers or blocks may run, but timing is not guaranteed if the class was already loaded.
- No lifecycle methods (`initialize`/`interrupt`) are invoked and no cleanup hooks are performed.

```java
@Initializer(type = StaticPluginInitializer.class)
@Plugin
public class StaticOnly {
    static {
        System.out.println("🏛️ Static init at class load, but this can be fired by loading the class using others ways.");
    }
}
```

### 3. [Method-based](https://github.com/odanielmeinicke/jplugin/blob/main/src/main/java/dev/meinicke/plugin/initializer/MethodPluginInitializer.java)
- Calls static lifecycle methods on the plugin class:
   - **Initialization**: default `initialize()` or overload with `PluginContext`.
   - **Interruption**: default `interrupt()` or overload accepting the plugin instance.
- Both methods must be static and can have any visibility.
- The return value of the initialization method (if non-void) becomes the plugin’s instance.
- On shutdown, a valid `interrupt` method takes precedence; if none, automatic cleanup via `Closeable`/`Flushable` applies.
- **Custom method names** can be specified via `@Attribute` keys `"initialization method"` and `"interruption method"`.
- You may target methods in other classes by using a fully-qualified name and `#`, e.g. `com.example.Helper#start`.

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

Each initializer adapts to different plugin designs—choose the one that best fits your startup and teardown requirements.

---

## 4. Setting Priority 🔢

Control load order among independent plugins using an integer number. Simple, huh.

```java
// Will load after all the normal plugins, including "high" and "low" priority plugins below.
@Priority(5)
@Plugin(name="LowestPriority")
public class LowestPriorityPlugin { ... }

// Will load before lowest, but after the normal plugins, since explicit priority number is considered as 1.
@Priority
@Plugin(name="LowPriority")
public class LowPriorityPlugin { ... }

// Will load before all normal plugins
@Priority(-1)
@Plugin(name="HighPriority")
public class HighPriorityPlugin { ... }
```

**Behavior**
- Lower numbers load **first**, higher numbers load **before**.
- Priority numbers can be negative.
- No annotation → priority `0`. That's the default priority for all plug-ins.
- Explicit empty `@Priority` → `-1` (even higher).

---

# Categories and Handlers 📂

In jplugin, **categories** and **handlers** structure and control plugin behavior through layered, modular lifecycle hooks.

## ✳️ Plugin Categorization

- Assign plugins to one or more categories via `@Category("Name")` (case-insensitive).
- Categories are created automatically when first referenced.
- Retrieve or configure a category at runtime:

```java
Plugins.getFactory().getCategory("Utility").getHandlers().add(...);
```

## 🔁 Handler Levels and Execution Order

Handlers run in a **strict hierarchy** for each lifecycle event:

1. **Global Handlers**
    - Defined in `PluginFactory#getGlobalHandlers`
    - Apply to **all** plugins system-wide.
2. **Category Handlers**
    - Defined per category via `PluginCategory#getHandlers()`
    - Apply to **all** plugins in that category.
3. **Plugin-specific Handlers**
    - Defined on the plugin itself via `PluginInfo#getHandlers()`
    - Apply only to that plugin.

## 🧠 Handler Capabilities

Implementers of `PluginHandler` can intercept and act on:

- **accept(Builder)**: Validate or modify before plugin construction.
- **accept(PluginInfo)**: Validate or allow dynamic changes after creation.
- **start(PluginInfo)**: Hook into initialization; may throw `PluginInitializeException`.
- **run(PluginInfo)**: Invoke when the plugin reaches RUNNING.
- **state(PluginInfo, previousState)**: React to any state transition.
- **close(PluginInfo)**: Hook into shutdown; may throw `PluginInterruptException`.

Use them for validation, instrumentation, policy enforcement, configuration adjustments, or custom lifecycle extensions.

## 🚀 Quick Example

```java
@Category("Utility")
@Plugin(name="UtilPlugin")
public class UtilPlugin { ... }
```

```java
// This is before loading the plug-ins, please.
Plugins.getFactory()
       .getCategory("Utility")
       .getHandlers()
       .add(...);
```

Categories and handlers together form a flexible, layered system that ensures consistent, centralized control over plugin loading, execution, and shutdown.

---

## 6. Adding Attributes 🗝️

Attributes are **compile-time** annotations attached to plugin classes that describe custom key/value pairs. They are **not** metadata—rather, they feed into a mutable runtime store (`Attributes`) accessible via `PluginContext.getAttributes()`. This allows you to configure plugins declaratively and then adjust values programmatically if needed.

### 🔑 Defining Attributes

Annotate your plugin with one or more `@Attribute` entries. Each annotation specifies:

- **key**: a unique, case-insensitive identifier.
- **type**: the Java class of the value (String, primitive, Class, array, etc.).
- **one and only one** value field (e.g. `string`, `integer`, `classValue`, `booleanArray`, etc.) must be non-default.

```java
import dev.meinicke.plugin.attribute.AttributeHolder;
import dev.meinicke.plugin.context.PluginContext;

@Attribute(key = "initialization method", type = String.class, string = "boot")
@Attribute(key = "timeout", type = int.class, integer = 3000)
// A custom attribute that can be used later by the PluginContext
@Initializer(type = MethodPluginInitializer.class)
@Plugin(name = "CustomAttrPlugin")
public class CustomAttrPlugin {
  private static void boot(PluginContext ctx) {
    // Retrieve from Attributes, not Metadata:
    AttributeHolder attribute = ctx.getAttributes().getByKey("timeout");
    int timeout = attribute.getAsInteger();

    System.out.println("⏱️ Timeout is " + timeout + "ms");
  }
}
```

### 📚 Key Mechanisms and Best Practices

1. **Case-Insensitive Keys**
   - Attributes use lowercased keys internally.
   - `ctx.getAttributes().getByKey("TIMEOUT")` will match `"timeout"`.

2. **Strong Type Enforcement**
   - `type=int.class` enforces that `integer`, while `type=int[].class` enforces that `integerArray` is used;
   - For primitive types, it's non-primitive representation will work same (e.g. `type=int.class` works the same as `type=Integer.class`);
   - Mismatched retrieval (e.g. `getAsString("timeout")`) throws [IllegalAttributeTypeException](https://github.com/odanielmeinicke/jplugin/blob/main/src/main/java/dev/meinicke/plugin/exception/IllegalAttributeTypeException.java).

3. **Single Value Rule**
   - Exactly one value field per annotation;
   - If you declare both `string` and `stringArray`, the system rejects at runtime when the plugin loads.

4. **Runtime Mutability**
   - Although declared at compile-time, attributes can be **mutated** via `Attributes.put(...)`;
   - This allows plugins to adapt configurations (e.g. feature toggles) at startup or in response to other events.

5. **Retrieval API**
   - Use type-safe getters on `Attributes`:
     - `getAsString()`, `getAsInteger()`, `getAsClass()`, `getAsBooleanArray()`, etc.
   - Use predicate checks (`isString()`, `isInteger()`) before retrieving to avoid exceptions.

6. **Distinction from Metadata**
   - **Metadata** (`PluginContext.getMetadata()`) is **mutable** at runtime and can have any [Object]() value, while attributes can have only specific objects (primitives, some arrays, classes and strings);
   - **Attributes** (`PluginContext.getAttributes()`) start with compile-time defaults but can be also modified dynamically by the framework or your code. It's recommended to specify plugin configurations, not additional info (like metadata).

By leveraging **Attributes**, you combine declarative defaults with the flexibility of runtime configuration—without conflating them with metadata. 🚀

---

## 7. Putting It All Together 🎉

### Full Example

```java
@Dependency(type = FooPlugin.class)
@Category("Integration")
@Priority(2)
@Attribute(key="initialization method", type=String.class, string="startHere")
@Attribute(key="interruption method",  type=String.class, string="stopHere")
@Initializer(type=MethodPluginInitializer.class)
@Plugin(name="MyAdvancedPlugin", description="An all-in-one demo")
public class MyAdvancedPlugin {
  public static void startHere(PluginContext ctx) {
    System.out.println("✨ Advanced init with context");
  }
  public static void stopHere() {
    System.out.println("🔚 Advanced cleanup");
  }
}
```

Run with:

```java
Plugins.initialize("com.myproject.plugins", true);
```

---

Enjoy building your plugins with jplugin! 🚀✨  
