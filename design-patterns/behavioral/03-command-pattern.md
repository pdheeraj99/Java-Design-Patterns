# Behavioral Patterns: Command - The Action Encapsulator! 🎖️

Hey there, commander! Observer pattern tho manam event-based communication chusam. Ippudu, manam inko chala powerful pattern chuddam, adi oka **request** ne oka object laaga treat chestundi: **The Command Pattern**.

### The Problem: Decoupling the Requester from the Performer

Imagine you're designing a universal remote control.
-   The remote has buttons (`Button` class, the **Invoker**).
-   These buttons can control various devices like `Light`, `TV`, `Stereo` (the **Receivers**).

The `Button` class `onPress()` method lo, manam `if (device == 'light') light.on(); else if (device == 'tv') tv.on();` lanti logic rayakudadu. The `Button` (Invoker) should not know anything about what it is controlling. It should be completely decoupled from the `Light` or `TV` (Receivers).

Manaki oka solution kavali: oka request ni (e.g., "turn the light on") oka standalone object laaga package cheyali. Aa object ni manam `Button` ki isthe, `Button` just aa object `execute()` method ni call chestundi.

Ee "request encapsulation" idea ne **The Command Pattern**.

> The Command Pattern encapsulates a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.

---

## The Core Idea: An Object for Every Action

Ee pattern lo 4 main actors untayi:
1.  **Command:** Oka `execute()` method tho unde interface.
2.  **Concrete Command:** `Command` interface ni implement chestundi. Idi oka **Receiver** object ki reference ni hold chestundi. Daani `execute()` method lo, adi receiver mida action ni call chestundi. (e.g., `LightOnCommand` holds a `Light` object).
3.  **Receiver:** Asalu pani chese object (e.g., `Light`, `TV`).
4.  **Invoker:** `Command` object ni hold chesi, daani `execute()` method ni call chese object (e.g., `RemoteControl`). The invoker ki receiver gurinchi em teliyadu.

```mermaid
classDiagram
    direction LR

    Invoker o-- Command
    Client --> Invoker
    Client --> ConcreteCommand
    ConcreteCommand --|> Command
    ConcreteCommand o-- Receiver

    class Client {
        +createCommands()
    }
    class Invoker {
        -command: Command
        +setCommand(cmd: Command)
        +onButtonPress()
    }
    class Command {
        <<interface>>
        +execute()
    }
    class ConcreteCommand {
        -receiver: Receiver
        +execute()
    }
    class Receiver {
        +action()
    }
```

### Let's Code our Remote Control!

**Step 1: The Receiver Classes**

```java
// Light.java (Receiver 1)
public class Light {
    public void turnOn() { System.out.println("The light is ON"); }
    public void turnOff() { System.out.println("The light is OFF"); }
}

// TV.java (Receiver 2)
public class TV {
    public void turnOn() { System.out.println("The TV is ON"); }
    public void turnOff() { System.out.println("The TV is OFF"); }
}
```

**Step 2: The Command Interface**

```java
// Command.java
public interface Command {
    void execute();
}
```

**Step 3: The Concrete Command Classes**

```java
// LightOnCommand.java
public class LightOnCommand implements Command {
    private final Light light; // Holds a reference to the receiver
    public LightOnCommand(Light light) { this.light = light; }
    public void execute() { light.turnOn(); } // Delegates the call
}

// LightOffCommand.java
public class LightOffCommand implements Command {
    private final Light light;
    public LightOffCommand(Light light) { this.light = light; }
    public void execute() { light.turnOff(); }
}
```

**Step 4: The Invoker Class**

```java
// SimpleRemoteControl.java (Invoker)
public class SimpleRemoteControl {
    private Command slot;

    public void setCommand(Command command) {
        this.slot = command;
    }

    public void buttonWasPressed() {
        System.out.println("Button pressed...");
        if (slot != null) {
            slot.execute();
        }
    }
}
```

**Step 5: The Client Code**

```java
// RemoteLoader.java (Client)
public class RemoteLoader {
    public static void main(String[] args) {
        SimpleRemoteControl remote = new SimpleRemoteControl();
        Light livingRoomLight = new Light();

        // Create a command and set it on the remote
        Command lightOn = new LightOnCommand(livingRoomLight);
        remote.setCommand(lightOn);

        // Press the button
        remote.buttonWasPressed(); // Output: The light is ON

        // Now set a different command
        remote.setCommand(new LightOffCommand(livingRoomLight));
        remote.buttonWasPressed(); // Output: The light is OFF
    }
}
```

### The "Undo" Superpower (Interview Gold!) 🌟

Command pattern యొక్క biggest advantage idi. Manam command ki `undo()` method add cheyochu.

**Modified Command Interface:**
`public interface Command { void execute(); void undo(); }`

**Modified Concrete Command:**
```java
public class LightOnCommand implements Command {
    private final Light light;
    public LightOnCommand(Light light) { this.light = light; }
    public void execute() { light.turnOn(); }
    public void undo() { light.turnOff(); } // The reverse action
}
```
**Modified Invoker:**
Invoker (`RemoteControl`) last executed command ni oka stack lo store chesukuni, undo button press cheste, stack nunchi pop chesi `undo()` method ni call chestundi. Idi **"Implement undo/redo for a text editor"** ane classic interview question ki foundation.

### When to Use Command Pattern?

-   Requests ni queue cheyadaniki (e.g., task queue in a server).
-   Undo/Redo functionality implement cheyadaniki.
-   Requests ni log cheyadaniki (prathi command object ni save cheyochu).
-   Invoker ni receiver nunchi completely decouple cheyadaniki.

---

**Cliffhanger:** Command pattern tho manam oka complete action ni object laaga encapsulate chesam. Kani, oka vela manam oka **algorithm skeleton** ni define chesi, daani loni konni specific **steps** ni matrame subclasses tho override cheyinchali anukondi? For example, building a house anedi oka algorithm (`prepareFoundation`, `buildWalls`, `addRoof`). Ee skeleton same, kani `buildWalls` step `WoodenHouse` ki, `BrickHouse` ki veru ga untundi. Ee problem ni a pattern solve chestundi? 🤔 Get ready for **The Template Method Pattern**! 🏗️✨