# Structural Patterns: Composite - The Tree Whisperer! 🌳

Hello, structural designers! Facade pattern tho manam complex subsystems ni simplify chesam. Ippudu manam oka special type of structure ni handle cheyadaniki oka elegant pattern nerchukundam: **tree-like structures**.

### The Problem: Treating Individuals and Groups Uniformly

Imagine you're designing a file system. A file system is a classic tree structure:
-   You have individual **Files** (e.g., `photo.jpg`, `document.txt`).
-   You have **Folders** (or Directories), which can contain both files and other folders.

Ippudu, manam oka operation perform cheyali, for example, "Calculate the total size".
-   Oka single `File` ki size calculate cheyadam easy.
-   Oka `Folder` ki size calculate cheyali ante, daani lopalina unna anni files and sub-folders size ni kalipi cheppali.

Client code ela untundi? It has to check: "Is this a file? If yes, get its size. Is this a folder? If yes, loop through its contents and recursively calculate the size." Ee `if/else` logic client code ni complex ga and error-prone ga chestundi.

Manaki oka solution kavali, adi `File` (individual object, or "leaf") ni and `Folder` (group of objects, or "composite") ni **okela treat cheyagalagali**. Client code ki "ee object file aa folder aa" ane teda teliyakkarledu.

Ee problem ki chala elegant solution ye **The Composite Pattern**.

> The Composite Pattern composes objects into tree structures to represent part-whole hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly.

---

## The Core Idea: A Common Interface for All

Composite pattern lo, manam "leaf" objects (`File`) ki and "composite" objects (`Folder`) ki, iddariki common interface (`FileSystemComponent`) create chestam.

-   **Component:** The common interface for all objects in the tree. It declares the common operations (e.g., `getSize()`).
-   **Leaf:** An individual object that has no children. It implements the component's operations directly.
-   **Composite:** A group object that can have children (leaves or other composites). It also implements the component's operations, but it usually **delegates** the work to its children.

```mermaid
classDiagram
    direction UP

    Component <|-- Leaf
    Component <|-- Composite

    Composite o-- "0..*" Component

    class Component {
        <<interface>>
        +operation()
        +add(Component)
        +remove(Component)
        +getChild(index): Component
    }
    class Leaf {
        +operation()
    }
    class Composite {
        -children: List~Component~
        +operation()
        +add(Component)
        +remove(Component)
        +getChild(index): Component
    }
    class Client {
        +process(c: Component)
    }
    Client --> Component
```
*Note: `add`, `remove` lanti methods ni Component interface lo pettala leda anedi oka design choice. Pedite, client ki easy ga untundi (transparency), kani Leaf class lo ee methods ki empty implementation ivvali. Pettakapote, type safety perugutundi kani client code `instanceof` check cheyalsi vastundi.*

### Let's Code our File System!

**Step 1: The Component Interface**

```java
// FileSystemComponent.java (Component)
public interface FileSystemComponent {
    String getName();
    int getSize(); // The common operation
    void print();
}
```

**Step 2: The Leaf Class**

```java
// File.java (Leaf)
public class File implements FileSystemComponent {
    private final String name;
    private final int size;

    public File(String name, int size) {
        this.name = name;
        this.size = size;
    }

    @Override
    public String getName() {
        return name;
    }

    @Override
    public int getSize() {
        // A file knows its own size directly.
        return size;
    }

    @Override
    public void print() {
        System.out.println("File: " + getName() + ", Size: " + getSize() + "KB");
    }
}
```

**Step 3: The Composite Class**

```java
import java.util.ArrayList;
import java.util.List;

// Folder.java (Composite)
public class Folder implements FileSystemComponent {
    private final String name;
    private final List<FileSystemComponent> children = new ArrayList<>();

    public Folder(String name) {
        this.name = name;
    }

    public void addComponent(FileSystemComponent component) {
        children.add(component);
    }

    @Override
    public String getName() {
        return name;
    }

    @Override
    public int getSize() {
        // A folder's size is the sum of the sizes of its children.
        int totalSize = 0;
        for (FileSystemComponent component : children) {
            totalSize += component.getSize(); // Recursive call!
        }
        return totalSize;
    }

    @Override
    public void print() {
        System.out.println("Folder: " + getName() + ", Total Size: " + getSize() + "KB");
        System.out.println("--- Contents of " + getName() + " ---");
        for (FileSystemComponent component : children) {
            component.print();
        }
        System.out.println("--------------------------");
    }
}
```

**Step 4: The Client Code**

Client code ippudu enta simple ga undo chudandi. Adi kevalam `FileSystemComponent` interface thone matladutundi.

```java
// FileSystemClient.java
public class FileSystemClient {
    public static void main(String[] args) {
        // Create some files (leaves)
        File resume = new File("resume.pdf", 150);
        File photo = new File("profile.jpg", 500);

        // Create a folder (composite)
        Folder documents = new Folder("My Documents");
        documents.addComponent(resume);

        // Create another folder
        Folder pictures = new Folder("My Pictures");
        pictures.addComponent(photo);

        // Create the root folder
        Folder root = new Folder("Root");
        root.addComponent(documents);
        root.addComponent(pictures);
        root.addComponent(new File("temp.tmp", 10));

        // The client can treat everything uniformly!
        System.out.println("Size of resume.pdf: " + resume.getSize() + "KB");
        System.out.println("Size of 'My Documents' folder: " + documents.getSize() + "KB");
        System.out.println("Size of the entire 'Root' folder: " + root.getSize() + "KB");

        System.out.println("\n--- Printing entire structure ---");
        root.print();
    }
}
```

### When to Use Composite?

-   You need to represent a part-whole hierarchy of objects (a tree).
-   You want clients to be able to treat individual objects and groups of objects uniformly.
-   Common examples: UI toolkits (a `Panel` can contain `Button`s and other `Panel`s), organization charts, and of course, file systems.

---

**Cliffhanger:** Composite pattern tho manam part-whole hierarchies ni handle chesam. Kani, oka vela manam oka **abstraction** ni daani **implementation** nunchi separate cheyali anukondi? For example, manam `Circle` and `Square` (abstractions) anevi `WindowsAPI` or `LinuxAPI` (implementations) use chesi draw cheyali. Manam `WindowsCircle`, `LinuxCircle`, `WindowsSquare`, `LinuxSquare`... ila class explosion create cheyakudadu. How can we vary the abstraction and implementation independently? 🤔 Ee problem ki solution ye **The Bridge Pattern**. Ready to build a bridge? 🌉✨