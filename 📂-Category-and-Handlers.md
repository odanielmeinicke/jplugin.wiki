# Categories and Handlers 📂

In the `jplugin` system, **categories** and **handlers** provide powerful mechanisms for structuring, organizing, and controlling plugin behavior. Plugins can be grouped under **named categories**, each associated with a specific set of handlers that apply common rules and logic to all plugins within that group. Additionally, the system supports multiple **handler layers**, which are invoked in a well-defined order during the plugin lifecycle.

## ✳️ Plugin Categorization

Plugins can be annotated with one or more `@Category` annotations, which associate them with a category by name. This name is **case-insensitive** and used to group plugins logically:

```java
@Category("Utility")
@Plugin(name = "UtilPlugin")
public class UtilPlugin {
    ...
}
```

The category acts as a container of behaviors (handlers) that should be applied to all plugins belonging to it. Categories are centrally managed and retrieved through the plugin factory:

```java
PluginCategory utilityCategory = Plugins.getFactory().getCategory("Utility");
```

## 🔁 Handler Levels and Execution Order

There are **three distinct levels** of handlers in `jplugin`, and they are invoked **in a strict hierarchical order** for each plugin lifecycle event (e.g., creation, start, close):

1. **Global Handlers**
- Defined through `PluginFactory#getGlobalHandlers`.
- Automatically applied to **every plugin**, regardless of category or plugin-specific settings.
- Ideal for system-wide logging, monitoring, or validation rules.

2. **Category Handlers**
- Defined within a specific `PluginCategory` and accessed via `category.getHandlers()`.
- These are **mutable** and apply to all plugins in the category.
- Ensure uniform behavior among plugins with similar roles or responsibilities.

3. **Plugin-specific Handlers**
- Defined per plugin and accessible via `PluginInfo#getHandlers()`.
- Allow fine-grained, plugin-level control over lifecycle behaviors.

## 📌 Example: Registering a Category Handler

To register a category-wide handler that applies to all plugins under `"Utility"`:

```java
Plugins.getFactory()
       .getCategory("Utility")
       .getHandlers()
       .add(info -> System.out.println("Utility started: " + info.getName()));
```

When a plugin is loaded and one or more of its specified categories
(at the `@Category` annotations) **do not exist yet**,
the system will automatically **create new categories** on the fly.
These categories are not static—they are dynamically managed and stored by the `PluginFactory`,
that means you can access it later and manage their handlers dynamically.

## 🧠 Handler Capabilities

Handlers implement the `PluginHandler` interface and provide hooks for responding to key lifecycle events:

- `accept(PluginInfo.Builder builder)` — Validate or reject a plugin before it is fully constructed. — Useful to change some properties before initialization, like adding dependencies, changing priority, ect...
- `accept(PluginInfo info)` — Validate dynamic changes to the plugin after creation.
- `start(PluginInfo info)` — Hook into the startup phase; may throw `PluginInitializeException` to cancel startup.
- `run(PluginInfo info)` — Called when the plugin reaches the `RUNNING` state.
- `state(PluginInfo info, State previous)` — Called on any state change.
- `close(PluginInfo info)` — Called during shutdown; may throw `PluginInterruptException`.

Handlers can be used for:
- **Validation** (e.g., dependency checks, security policies)
- **Configuration** (e.g., changing builder/plugin values before fully startup)
- **Instrumentation** (e.g., logging, telemetry)
- **Policy Enforcement** (e.g., preventing certain states)
- **Lifecycle Extensions** (e.g., custom behavior on start/stop)

## 📂 About Plugin Categories

Each `PluginCategory`:
- Has a **unique, pure and case-insensitive name** (`getName()`).
- Provides a fixed set of **handlers** (`getHandlers()`).
- Maintains a live, two-way link to its associated **plugins** (`getPlugins()`).

Removing a plugin from a category’s plugin list will also remove the category from the plugin’s internal category list and vice versa, ensuring **bidirectional consistency**.

## ✅ Use Cases

- Apply consistent logic across plugins of a shared domain (e.g., all "Utility" plugins).
- Centralize policy enforcement or logging at a category level.
- Dynamically filter plugins by category during discovery or loading.

## 📂 Special Category: "Category Reference"

The **"Category Reference"** category introduces a unique dynamic: plugins assigned to this category can act as actual **plugin categories** themselves.

### 🔄 Auto-registration Mechanism

When a plugin is categorized under `"Category Reference"` **and its plugin instance implements `PluginCategory`**, the following behavior applies:

- The loading priority is marked as `-10` (if not zero/explicitly changed by any reason), that means it will load before the normal plug-ins with a safe margin, so they will load using that newly created category.
- Upon activation (`run` phase), the plugin **automatically registers itself** as a new category in the system using the name returned by `PluginCategory#getName()`.
- On shutdown (`close` phase), the plugin is **cleanly unregistered** as a category, and its plugin list is cleared to avoid stale references.

### ✅ Requirements to Act as a Category

To be registered through this mechanism, the plugin **must**:

1. Be assigned to the category `"Category Reference"`.
2. Have its plugin instance implement the `PluginCategory` interface.
3. Be in a state where its instance is available by the time `run(...)` is triggered.

Failure to meet these criteria during initialization or shutdown will result in runtime exceptions, ensuring category integrity.

### 📐 Use Case

This feature is ideal for **modularizing category logic**: you can implement reusable category definitions as plugins themselves, attach handlers to them, and dynamically plug them into the system by simply assigning them to the `"Category Reference"` group.

This allows fully declarative category definition and registration, promoting both reusability and consistency in how category policies are distributed and applied.

## 🧱 Recommendation: Use [AbstractPluginCategory](https://github.com/odanielmeinicke/jplugin/blob/main/src/main/java/dev/meinicke/plugin/category/AbstractPluginCategory.java) for Category Reference Plugins

When creating a plugin that belongs to the `"Category Reference"` category, it's strongly recommended to extend the `AbstractPluginCategory` class rather than implementing the `PluginCategory` interface directly.

This abstract base class provides:

- A default implementation of `getName()`, `getHandlers()`, and `getPlugins()`.
- A built-in, self-updating `Collection<PluginInfo>` implementation for managing associated plugins.
- Proper `equals()`, `hashCode()`, and `toString()` overrides based on the category name.
- Compatibility with the auto-registration system, which relies on consistent behavior from category instances.

By inheriting from `AbstractPluginCategory`, your plugin gains a reliable and consistent category structure, while also reducing boilerplate and potential implementation errors.

This makes it much easier to build category-aware plugins that integrate seamlessly with the jPlugin system, especially when participating in the auto-registration process triggered by `"Category Reference"`.

## 🚀 Examples

```java
import dev.meinicke.plugin.annotation.Category;
import dev.meinicke.plugin.annotation.Plugin;
import dev.meinicke.plugin.category.AbstractPluginCategory;

// Will load automatically as a registered plugin category
@Category("Category Reference")
@Plugin
final class HTTPPageCategory extends AbstractPluginCategory {

  public HTTPPageCategory() {
    super("HTTP Page"); // The category name, the plugins must use that string at the @Category annotation.
  }

  @Override
  public boolean accept(@NotNull PluginInfo.Builder builder) {
    return checkReference(builder.getReference());
  }

  @Override // Take a read at the javadocs to know the difference between those two methods!
  public boolean accept(@NotNull PluginInfo info) {
    return checkReference(info.getReference());
  }

  public boolean checkReference(@NotNull Class<?> reference) {
    // Check if the class extends Page
    // If a class with the 'HTTP Page' category but that doesn't extends the Page class
    // Tries to load, this method will be called. And if returned false, the loading will be interrupted.
    boolean allow = info.getReference().getSuperclass() == Page.class;
    if (!allow) {
      System.out.println("The class " + builder.getReference().getName() + " is trying to load as HTTP Page but doesn't extends Page!");
    }

    return allow;
  }

  @Override
  public void start(@NotNull PluginInfo info) throws PluginInitializeException {
    // When the plug-in starts, it adds the Page instance to the HTTP Environment to start
    // receiving connections as a valid http page
    HTTPEnvironment.getPages().add((Page) info.getInstance());
  }
}
```

```java
package my.website.pages;

import dev.meinicke.plugin.annotation.Initializer;
import dev.meinicke.plugin.initializer.ConstructorPluginInitializer;

/**
 * This is a plug-in that represents an HTTP page at an website environment
 * As you can see, this class is private and final, but the JPlugin still can access it.
 */
@Category(name = "HTTP Page")
@Plugin(name = "Authentication Page", description = "The authentication page that allow users to access the dashboard at the website.")
final class Authentication extends Page {

  // The constructor must have no parameters, and could have any visilibity.
  private Authentication() {
    super("/authentication"); // The page path
  }

  @Override
  public void execute(HttpClient client, HttpData data) {
    // Do stuff here
  }

}
```

## 🧩 Summary

The combination of **global handlers**, **category-based handlers**, and **plugin-specific handlers** provides a **layered and modular lifecycle system** for controlling plugins in complex environments. Categories allow for scalable management and ensure that core behaviors are applied predictably across sets of related plugins.
