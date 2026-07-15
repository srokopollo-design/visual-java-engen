# Visual Java

Visual Java is a modern Java IDE, framework, and game engine focused on making software development easier through a visual interface.

Originally created as a game engine, Visual Java has evolved into a complete development environment capable of creating:

* 🎮 2D and 3D games
* 🖥️ Desktop applications
* 📂 File management applications
* 🌐 API-based applications
* ⚙️ Java frameworks and tools
* 🔌 Extensible projects through plugins (coming soon)

Visual Java combines traditional coding with a visual workflow inspired by engines such as Unity, featuring a Scene Editor, Inspector, File Explorer, Console, and drag & drop object management.

---

# JVL (Java Visual Language)

Visual Java uses **JVL (Java Visual Language)**, a simplified Java-based language designed specifically for Visual Java.

Unlike traditional IDEs, Visual Java does not include its own runtime. Instead, it uses the **JVL Runtime**, a separate background service that automatically starts when needed.

The runtime can also be managed directly from the terminal.

### Available commands

```text
jvl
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

The runtime also allows communication between different applications using the integrated JVL API system.

---

# Collaboration

Visual Java now supports **local multiplayer development**.

Developers can work together on the same project by creating a local collaboration server.

The host simply selects:

* Project folder
* Port
* Maximum users
* Username

Other users only need the same project folder and can connect to the server to collaborate in real time.

---

# Scene Editor

Visual Java includes a modern editor featuring:

* Scene hierarchy
* File Explorer
* Console
* Inspector
* Scene preview
* Drag & Drop objects

Objects can be created, edited, and managed directly from the visual interface.

---

# Plugin System

Visual Java now includes the foundation for a plugin system.

Plugins are loaded dynamically by the IDE, allowing Visual Java to be expanded with new development environments.

Planned official plugins include:

* Minecraft Mod Development
* Minecraft Plugin Development
* Web Development (HTML, CSS, JavaScript)

---

# Visual Java 1.6 (Latest)

This is one of the biggest updates so far.

### New Features

* Completely redesigned user interface
* Visual Java is now both a Game Engine and a general-purpose Development Framework
* Introduced the new **JVL Runtime**
* Background service for application communication
* Built-in JVL control panel
* Scene object system
* Scene editor with Inspector
* File Explorer
* Console
* Scene Preview
* Local collaboration system
* Plugin loading system

---

# Roadmap

Next update:

* Improve the 3D engine
* Upgrade block programming
* Release the first official plugins
* Minecraft Development tools
* Web Development tools

---

# Requirements

* Java 21
* Windows (Linux and macOS support planned)

# Visual Java - Legacy Versions

This document contains the history of previous Visual Java releases.

These versions are kept for archive purposes and to document the evolution of the project.




---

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
