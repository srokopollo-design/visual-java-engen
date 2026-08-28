# Visual Java

**Visual Java** is a modern Java IDE, framework, and game development environment
designed to make software development easier through a visual workflow.

It combines traditional Java programming with a Unity-inspired interface featuring
a Scene Editor, Inspector, File Explorer, Console, drag & drop object management,
and visual development tools.

Originally created as a 2D/3D game engine, Visual Java has evolved into a
general-purpose development environment for:

- 🎮 2D and 3D games
- 🖥️ Desktop applications
- 📂 File management applications
- 🌐 API-based and inter-process communication tools
- ⚙️ Java frameworks and general-purpose tools
- ⛏️ Minecraft plugins and development tools
- 🧩 Visual programming
- 🔌 Extensible projects through plugins

> **Current version: 1.7** — see the [Roadmap](#roadmap) for what's next.

---

## Table of Contents

- [Screenshots](#screenshots)
- [Installation](#installation)
- [What is JVL?](#what-is-jvl)
- [The JVL Runtime](#the-jvl-runtime)
- [Architecture](#architecture)
- [What can you build?](#what-can-you-build)
- [Scene Editor](#scene-editor)
- [3D Development](#3d-development)
- [Minecraft Development](#minecraft-development)
- [Code Editor](#code-editor)
- [Visual Programming](#visual-programming)
- [Collaboration](#collaboration)
- [Why Visual Java?](#why-visual-java)
- [Roadmap](#roadmap)
- [Version History](#version-history)
- [Requirements](#requirements)

---

## Screenshots

### Code Editor
![Code Editor](assets/img_code.png)

Visual Java includes a dedicated Java/JVL code editor with syntax assistance,
suggestions, comments, and contextual information designed to make writing code
easier.

---

### Scene Editor
![Scene Editor](assets/img_programframe.png)

The Scene Editor allows you to visually create and organize objects while
developing your application or game.

---

### 3D Editor
![3D Editor](assets/img_3d.png)

Visual Java now supports real 3D development, allowing you to create and run
playable 3D projects.

---

### Collaboration
![Collaboration](assets/img_collab.png)

Work on the same project with other developers through Visual Java's built-in
local collaboration system.

### Video tutorial
[![Visual Java Tutorial](https://img.youtube.com/vi/Zokx1bkcQnc/0.jpg)](https://www.youtube.com/watch?v=Zokx1bkcQnc)

---

## Installation

1. Download `VisualJavaSetup.exe` from the [Releases](../../releases) page.
2. Run the installer.
3. Follow the installation steps.
4. Launch Visual Java.
5. Start creating your project.

That's it — no additional setup required:

- ✔ **Java Runtime included** — the installer bundles its own Java runtime.
- ✔ **JVL Runtime installation** — installed automatically the first time a project
  requires it.
- ✔ **No manual Java configuration** — no PATH editing or manual runtime setup is
  required when using the installer.
- ✔ **Ready to use** — create a project and start developing immediately.

> Visual Java is currently distributed as a Windows installer (`.exe`).
> Linux and macOS support are planned for a future release.

If you prefer to build Visual Java from source, see [Requirements](#requirements).

---

## What is JVL?

**JVL (Java Visual Language)** is a syntax layer built on top of standard Java.

It is **not** a separate programming language and does **not** use a custom
compiler. JVL makes Java code easier and shorter to write by providing additional
syntax and conveniences while keeping the underlying language fully compatible
with Java.

When you run a JVL project:

```
JVL / Java source
        ↓
JVL Preprocessor
        ↓
Standard Java source
        ↓
javac
        ↓
Java application
```

The JVL preprocessor transforms JVL-specific syntax into valid Java source code.
The resulting source is then compiled using the standard Java compiler (`javac`).

### Example

A JVL class can be written as:

```java
class Player {
    // code
}
```

Methods can be written as:

```java
void jump {
    // code
}
```

Events can be declared using annotations:

```java
@OnClick
void click {
    // code
}
```

JVL can also be written very similarly to standard Java:

```java
public static void main {
    // code
}
```

The goal is to make JVL feel familiar to Java developers instead of introducing an
entirely new syntax system.

| JVL is: | Answer |
|---|:---:|
| A programming language? | A Java syntax extension |
| A compiler? | ❌ No |
| A runtime? | ❌ No |
| A replacement for Java? | ❌ No |
| Compiled by `javac`? | ✅ Yes |
| Based on Java? | ✅ Yes |

---

## The JVL Runtime

The JVL Runtime is a separate, **optional** background service. It is **not**
required to compile or run normal Visual Java projects.

Its primary purpose is the **JVL API system**, which allows different Visual Java
applications and processes to communicate with each other.

The runtime can be controlled from a terminal:

```
jvl                 # status
jvl -version
jvl -start
jvl -stop
jvl -logs
jvl -help

jvl -openmethod 1|2

jvl -api list
jvl -api create <name>
jvl -api delete <name>
jvl -api getapi <name>

jvl -api set type PERMANENT|ONCE|TEMPORARY <name>
jvl -api set txt <name> "<text>"

jvl -api call <name> <method> [key value ...]
```

Applications only need the JVL Runtime when they use the JVL API system. Normal
Java/JVL applications can run without it.

---

## Architecture

Visual Java is built around several independent systems.

```mermaid
flowchart TD
    A["Visual Java IDE"] --> B["Scene Editor<br/>(visual objects, .vj files)"]
    A --> C["Code Editor<br/>(.jvl / .java files)"]
    B --> D["JVL Preprocessor<br/>(.jvl syntax → valid Java)"]
    C --> D
    D --> E["javac<br/>(standard Java compiler)"]
    E --> F["Compiled Application"]
    F -.optional, only if used.-> G["JVL Runtime<br/>(background service, inter-app API)"]
```

Zooming into what happens when you press **Run**:

```mermaid
flowchart LR
    A["Press Run"] --> B["Save all open files"]
    B --> C["Preprocess every .jvl / .java file"]
    C --> D["Compile with javac"]
    D -->|success| E["Launch as a normal Java process"]
    D -->|errors| F["Show errors in Console"]
```

The **JVL Runtime** is intentionally outside this pipeline. It is only used when a
project requires the JVL API system.

---

## What can you build?

| Project Type | Status |
|---|:---:|
| Desktop applications | ✅ |
| 2D games | ✅ |
| 3D games | ✅ |
| General Java tools | ✅ |
| File management applications | ✅ |
| Inter-process communication tools | ✅ |
| Minecraft plugins | 🧪 Pre-alpha |
| Minecraft mods | 🔜 Planned |
| Visual GUI development | 🔄 In development |
| Visual programming | 🔄 In development |
| Plugin development | 🔄 In development |

---

## Scene Editor

The Scene Editor provides a visual workflow for creating applications and games.

- **Scene** — the visual workspace where objects are placed and arranged.
- **Objects** — you can add and manage objects such as rectangles, circles,
  triangles, images, buttons, text, text fields, panels, and other scene objects.
- **Inspector** — select an object and edit its properties directly: position,
  size, rotation, scale, color, texture, layer, and other object properties.
- **File Explorer** — browse and manage project files directly from the IDE.
- **Console** — view build output, runtime logs, errors, and debug information.
- **Scene Preview** — preview your scene while developing.

The visual object and the object controlled by your code are **the same object**.
Objects created in the Scene Editor can be loaded and controlled from JVL/Java
code without manually recreating their visual properties.

---

## 3D Development

Visual Java started primarily as a 2D engine, but 3D development has now become a
functional part of the platform.

As of Visual Java 1.7, you can:

- Create 3D projects
- Work with 3D objects
- Build playable 3D scenes
- Run 3D applications and games
- Use the Visual Java development workflow for 3D projects

The 3D engine is still actively being improved, but it is now usable for real
projects. Further improvements to rendering, UI, and 3D tools are planned.

---

## Minecraft Development

Visual Java 1.7 introduces the first public **Minecraft Development pre-alpha**.

The goal is to make Minecraft plugin and mod development more accessible through
the Visual Java workflow.

Currently, the system supports the creation of basic plugins for:

- Paper
- Spigot
- Bukkit

Supported Minecraft versions currently range from **1.8 → 1.21.10**.

Current development features include:

- Basic commands
- Event-based systems
- Tag-based systems
- Plugin project creation
- Version selection

> ⚠️ The Minecraft Development system is still pre-alpha and may contain bugs and
> incomplete features.

### Planned Minecraft tools

Future versions will introduce more advanced visual development tools, including:

- Visual GUI editor
- Custom item editor
- Texture pack integration
- 3D item models
- Vanilla Item Display systems
- Block Display systems
- Additional event tools
- Visual programming for plugins
- Minecraft mod development

---

## Code Editor

Visual Java includes a dedicated code editor designed specifically around Java
and JVL development.

Recent versions have significantly improved:

- Code suggestions
- Context-aware suggestions
- Syntax assistance
- Comments
- Code completion
- Editor stability
- General coding workflow

The goal is to make writing Java/JVL code faster while still allowing developers
to write normal Java when needed.

---

## Visual Programming

Visual Java has included a block-based programming system since its early
versions. The system is being redesigned and improved to become a more powerful
visual programming environment.

The long-term goal is to support visual programming for:

- 2D games
- 3D games
- Java applications
- Minecraft plugins
- Minecraft mods

The visual programming system is intended to work alongside normal Java/JVL
development rather than replacing it.

---

## Collaboration

Visual Java includes built-in **local collaboration** — no external service
required.

A host can choose:

- Project folder
- Port
- Maximum number of users
- Username

Other developers can connect using the server address and their username, and
can work together while seeing:

- Other users' cursors
- File changes
- Scene changes
- Project updates

The project can also be run collaboratively.

---

## Why Visual Java?

| Feature | Visual Java | Traditional Java IDE |
|---|:---:|:---:|
| Standard `javac` compilation | ✅ | ✅ |
| Java development | ✅ | ✅ |
| JVL syntax layer | ✅ | ❌ |
| Scene Editor | ✅ | ❌ |
| Visual object management | ✅ | ❌ |
| Integrated 2D workflow | ✅ | ⚠️ |
| Integrated 3D workflow | ✅ | ⚠️ |
| Built-in JVL API Runtime | ✅ | ❌ |
| Local collaboration | ✅ | ⚠️ |
| Minecraft Development | 🧪 | Varies |
| Visual programming | 🔄 | Varies |
| Plugin system | 🔄 | Varies |

Visual Java is not trying to replace Java or `javac`. Instead, it adds a visual
layer and an integrated workflow on top of the Java ecosystem.

The goal is simple: **keep Java, make development more visual.**

---

## Roadmap

### ✔ Completed
- Java code editor
- JVL syntax system
- 2D graphics engine
- Scene Editor
- Inspector
- File Explorer
- Console
- Assets Manager
- 2D object system
- Initial 3D support
- Functional 3D engine
- JVL Runtime
- JVL API system
- Local collaboration
- Plugin loading system
- Improved code suggestions
- Minecraft Development pre-alpha

### 🔄 Next
- Important bug fixes and stability improvements
- Improved 3D engine
- 2D UI support inside 3D projects
- Minecraft Development beta
- Visual Minecraft GUI editor
- Custom item tools
- Texture pack support
- 3D model tools
- Improved visual programming
- Minecraft plugin visual programming

### 🔜 Future
- Minecraft mod development
- Visual mod editor
- Advanced visual programming
- Plugin SDK
- Official development plugins
- Linux support
- macOS support
- Performance improvements
- Additional development tools

---

## Version History

<details>
<summary><strong>Visual Java 1.7 — Current</strong></summary>

Visual Java 1.7 focuses on stability, usability, 3D development, code editing, and
the beginning of Minecraft Development.

**Added / Improved**
- Major stability improvements
- Important bug fixes
- Functional 3D game development
- Improved 3D workflow
- Improved Code Editor
- Better code suggestions
- Improved contextual comments
- Improved code completion
- Redesigned JVL class syntax
- Redesigned JVL method syntax
- Improved JVL event system
- Better compatibility with standard Java syntax
- Minecraft Development pre-alpha
  - Paper plugin development
  - Spigot plugin development
  - Bukkit plugin development
  - Minecraft version selection from 1.8 to 1.21.10
  - Basic Minecraft commands
  - Event systems
  - Tag-based systems

Visual Java 1.7 represents the point where Visual Java becomes a much more
practical environment for real game and application development.

</details>

<details>
<summary><strong>Visual Java 1.6 — Major Update</strong></summary>

Visual Java evolved from a game engine into a complete development environment.

**Added**
- Completely redesigned interface
- JVL Runtime
- Background communication service
- JVL API system
- Terminal commands
- Scene object system
- Scene Editor
- Inspector
- File Explorer
- Console
- Scene Preview
- Local collaboration system
- Plugin loading system

</details>

<details>
<summary><strong>Visual Java 1.5 — Snapshot</strong></summary>

**Added**
- Rendering improvements
- New programming blocks
- Integrated Assets Manager
- Paint-like object editor
- Initial 3D support using LWJGL

</details>

<details>
<summary><strong>Visual Java 1.4 — Snapshot</strong></summary>

**Improvements**
- Object system improvements
- Block programming fixes
- Stability improvements

</details>

<details>
<summary><strong>Visual Java 1.3 — Snapshot</strong></summary>

**Improvements**
- Improved block programming
- Graphics engine fixes
- First Visual Java object system

</details>

<details>
<summary><strong>Visual Java 1.2 — Snapshot</strong></summary>

First complete version.

**Added**
- Complete graphical interface
- Block programming system
- Graphics engine
- VJ processor improvements
- Multiple bug fixes

</details>

<details>
<summary><strong>Visual Java 1.1 — Snapshot</strong></summary>

**Features**
- Experimental version
- Released together with version 1.2
- Non-graphical build for internal testing

</details>

<details>
<summary><strong>Visual Java 1.0 — Snapshot</strong></summary>

First public release.

**Features**
- First Visual Java prototype
- Java code editor
- Initial block programming system
- Early development environment

</details>

---

## Requirements

**Using the installer**
- Windows 10 / 11
- Nothing else is required — the installer includes its own Java runtime.

**Building from source**
- Java 21 (JDK)
- Windows

> Linux and macOS support are planned.

---

## Future Vision

Visual Java is being developed with a long-term goal of bringing different types
of development into one environment.

```mermaid
flowchart TD
    A["Visual Java"] --> B["Games<br/>2D / 3D"]
    A --> C["Java Apps<br/>Desktop / Tools"]
    A --> D["Minecraft<br/>Plugins / Mods"]
    B --> E["Visual Programming"]
    C --> E
    D --> E
```

Whether you want to create a game, a Java application, a Minecraft plugin, or
eventually a Minecraft mod, Visual Java aims to provide the same simple workflow:

**Create visually → Write code → Build → Run.**

---

## Thank You

Thank you to everyone who has followed Visual Java from the very first snapshot.

The project has evolved significantly since version 1.0, and there is still a lot
more to build. Visual Java is just getting started.
