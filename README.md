# Visual Java

**Visual Java** is a modern Java IDE, framework, and game engine focused on making
software development easier through a visual interface — combining traditional
coding with a Unity-inspired visual workflow: Scene Editor, Inspector, File
Explorer, Console, and drag & drop object management.

Originally built as a 2D/3D game engine, Visual Java has grown into a complete
development environment for:

- 🎮 2D and 3D games
- 🖥️ Desktop applications
- 📂 File management applications
- 🌐 API-based / inter-process communication tools
- ⚙️ Java frameworks and general-purpose tools
- 🔌 Extensible projects through plugins *(coming soon)*

> **Current version: 1.6** — see the [Roadmap](#roadmap) for what's next.

---

## Table of Contents

- [Screenshots](#screenshots)
- [Installation](#installation)
- [What is JVL?](#what-is-jvl)
- [Architecture](#architecture)
- [What can you build?](#what-can-you-build)
- [How the Scene Editor works](#how-the-scene-editor-works)
- [Why Visual Java?](#why-visual-java)
- [Collaboration](#collaboration)
- [Roadmap](#roadmap)
- [Requirements](#requirements)

---

## Screenshots

### Home
![Visual Java Home](assets/img_home.png)

---

### Code Editor
![Code Editor](assets/img_code.png)

---

### Scene Editor
![Scene Editor](assets/img_programframe.png)

---

### Collaboration
![Collaboration](assets/img_collab.png)

### Video tutorial
[![Visual Java Tutorial](https://img.youtube.com/vi/Zokx1bkcQnc/0.jpg)](https://www.youtube.com/watch?v=Zokx1bkcQnc)
---

## Installation

1. Download `VisualJavaSetup.exe` from the [Releases](../../releases) page.
2. Run the installer.
3. Done.

That's it — no extra setup needed:

- ✔ **Java Runtime included** — the installer bundles its own Java runtime, so you
  don't need to install Java separately just to run the IDE.
- ✔ **JVL Runtime installs itself automatically** the first time a project needs it
  (you'll get a one-time prompt).
- ✔ **No manual configuration** — no PATH editing, no JDK setup, no project wizard
  required to get started.

> Currently distributed as a Windows installer (`.exe`). Linux and macOS support is
> planned — see [Roadmap](#roadmap).

If you'd rather build/run from source, see [Requirements](#requirements) below —
in that case a JDK is required, same as any Java project.

---

## What is JVL?

This is probably the part of the project people ask about the most, so here's a
straight answer to the "is it a language / runtime / compiler / parser?" question:

**JVL (Java Visual Language) is a small syntax layer on top of real Java — not a
separate language, not a separate compiler.**

Concretely, here's what happens when you hit **Run**:

1. You write code in `.jvl` files (or plain `.java` files — both work in the same
   project).
2. A **preprocessor** rewrites JVL's shortcut syntax into equivalent, valid Java
   source — for example `class Player()` becomes `class Player {`, `System.print(x)`
   becomes `System.out.println(x)`, and so on.
3. The generated source is compiled with the **real, standard `javac` compiler** —
   there is no custom JVL compiler. If it compiles, it's because it's valid Java
   underneath.
4. The result runs as a normal Java program.

So, to answer each question directly:

| Question | Answer |
|---|---|
| Is it a language? | It's a **syntax extension** of Java (shortcuts, annotations, small conveniences) — every `.jvl` file becomes plain Java before anything else happens. |
| Is it a runtime? | Not by itself. There *is* something called the **JVL Runtime**, but that's a separate background service (see below) — it has nothing to do with compiling or running your code, it's opt-in. |
| Is it a compiler? | No. Compilation is done by the standard `javac`, same as any Java project. JVL only transforms source text *before* `javac` sees it. |
| Is it a parser? | The preprocessor does lightweight, targeted text transformation of JVL-specific syntax — it isn't a full alternate language front-end. |
| Is it an extension of Java? | Yes — that's the most accurate way to describe it. |

### Then what is the "JVL Runtime"?

A **separate, optional background service**, independent from the language and the
compiler. It starts automatically when a project needs it, and can also be managed
from a terminal:

```
jvl                 # status (PID, uptime, memory...)
jvl -version
jvl -start
jvl -stop
jvl -logs
jvl -help

jvl -openmethod 1|2  # manual / automatic startup with Windows

jvl -api list
jvl -api create <name>
jvl -api delete <name>
jvl -api getapi <name>

jvl -api set type PERMANENT|ONCE|TEMPORARY <name>
jvl -api set txt <name> "<text>"

jvl -api call <name> <method> [key value ...]
```

Its main job is the **JVL API system**: letting different Visual Java applications
talk to each other (register methods, call them from another process, broadcast
messages) without you having to write your own networking code. You only need it
running if your app actually uses `jvl.api.Api` — plain apps never touch it.

---

## Architecture

High-level flow, from the IDE to a running program:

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

The **JVL Runtime** deliberately sits *outside* this pipeline — it's not required to
compile or run a project, it only comes into play if your code calls the JVL API.

---

## What can you build?

| Type | Status |
|---|---|
| Desktop application | ✅ |
| 2D game | ✅ |
| 3D game | 🧪 Experimental (LWJGL-based, actively being improved) |
| Inter-process / API-based tools | ✅ via the built-in JVL API system |
| General-purpose Java framework / tool | ✅ |
| File management application | ✅ |
| Plugin (Minecraft Mod/Plugin dev, Web dev...) | 🔜 Coming soon |

---

## How the Scene Editor works

Inspired by the workflow of engines like Unity — place things visually, control
them with code:

- **Scene** — the visual canvas where you place and arrange objects for your
  current project.
- **Objects** — shapes (rect, circle, triangle...), images, and UI widgets
  (buttons, text, text fields, panels) you drag into the scene.
- **Inspector** — select an object to edit its properties directly: position,
  size, rotation, scale, color, texture, layer...
- **File Explorer** — browse and manage your project's files without leaving the
  IDE.
- **Console** — build output, runtime logs, and errors in one place.
- **Scene Preview** — see your layout as you build it.

The object you place visually and the object you control from code are **the same
object** — you load what you placed in the editor from your `.jvl`/`.java` code
(`VJObject.load(...)`, or the matching constructor for UI widgets) and it's already
positioned, colored, and sized the way you set it up visually. No need to keep a
visual mock and a code version in sync by hand.

---

## Why Visual Java?

| | Visual Java | Traditional Java IDE |
|---|:---:|:---:|
| Standard `javac` compilation | ✅ | ✅ |
| Scene Editor (visual placement of game/UI objects) | ✅ | ❌ |
| Drag & Drop object management | ✅ | ❌ |
| Built-in runtime for inter-app communication (JVL) | ✅ | ❌ |
| Real-time local collaboration, built in | ✅ | ⚠️ usually external tools (Git, Live Share...) |
| Plugin system | 🔜 Coming soon | varies by IDE |

Visual Java isn't trying to replace `javac` or the language — it's adding a visual
layer and a batteries-included workflow on top of real Java, so you spend less time
wiring up boilerplate and more time on the actual project.

---

## Collaboration

Visual Java supports **local multiplayer development** out of the box — no external
service required.

The host simply picks:

- Project folder to share
- Port
- Maximum users
- Username

Other developers just need the same server address and a username to connect and
work on the same project in real time — seeing each other's cursors, file changes,
and scene edits as they happen, and running the project together.

---

## Roadmap

- ✔ **1.0** — First public prototype (code editor, early block programming)
- ✔ **1.2** — First complete version: full graphical interface, block programming,
  graphics engine
- ✔ **1.5** — Rendering improvements, Assets Manager, paint-like object editor,
  initial 3D support (LWJGL)
- ✔ **1.6** *(current)* — Redesigned interface, JVL Runtime, Scene Editor +
  Inspector, File Explorer, Console, local Collaboration, plugin loading system
- 🔄 **Next** — Improved 3D engine, upgraded block programming, first official
  plugins (Minecraft Development, Web Development)
- 🔄 **Future** — Plugin SDK, Linux & macOS support, performance improvements

---

## Requirements

**Using the installer (recommended):**
- Windows 10/11
- Nothing else — the installer bundles its own Java runtime.

**Building/running from source:**
- Java 21 (JDK)
- Windows *(Linux and macOS support planned)*


# Visual Java 1.0 (Snapshot)

**First public release**

### Features

* First Visual Java prototype
* Java code editor
* Initial block programming system (work in progress)

---

# Visual Java 1.1 (Snapshot)

### Features

* Experimental version
* Released together with version 1.2
* Non-graphical build used for internal testing

---

# Visual Java 1.2 (Snapshot)

**First complete version**

### Added

* Complete graphical interface
* Block programming system
* Graphics engine
* VJ processor improvements
* Multiple bug fixes

---

# Visual Java 1.3 (Snapshot)

### Improvements

* Improved block programming
* Graphics engine fixes
* First Visual Java objects

---

# Visual Java 1.4 (Snapshot)

### Improvements

* Object system improvements
* Block programming fixes
* Stability improvements

---

# Visual Java 1.5 (Snapshot)

### Added

* Rendering improvements
* New programming blocks
* Integrated Assets Manager
* Paint-like object editor
* Initial 3D support using LWJGL

---

# Visual Java 1.6

### Major Update

Visual Java evolved from a game engine into a complete development framework.

### Added

* Completely redesigned interface
* JVL Runtime
* Background communication service
* Terminal commands
* JVL API system
* Scene object system
* Scene editor
* Inspector
* File Explorer
* Console
* Scene Preview
* Local collaboration system
* Plugin loading system

---

# Future Versions

The following features are planned for future releases:

* Improved 3D engine
* Better visual programming
* Minecraft Development plugin
* Web Development plugin
* Additional plugins
* Cross-platform support (Linux and macOS)
* Performance improvements

---

Thank you to everyone who has followed the development of Visual Java from the very first snapshot.
