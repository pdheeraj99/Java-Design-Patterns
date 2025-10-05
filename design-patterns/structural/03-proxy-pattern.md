# Structural Patterns: Proxy - The Gatekeeper! 🕵️‍♂️

Hey folks! Decorator pattern tho manam object ki runtime lo responsibilities add cheyadam chusam. Adi object ni "decorate" chestundi. Ippudu manam inko pattern chuddam, adi object ni "control" chestundi: **The Proxy Pattern**.

### The Problem: We Need a Surrogate

Imagine you have a class that manages a very large, high-resolution image.
`HighResolutionImage image = new HighResolutionImage("photo.jpg");`
Ee object ni create cheyagane, adi disk nunchi 100MB file ni load chesukuni, memory lo pettukuntundi anukondi. Idi chala time and resources teesukuntundi. Kani, user aa image ni chudakapovachu kuda. App open avvagane anni images ni load cheyadam anedi waste of resources.

Manaki oka "surrogate" or "placeholder" object kavali. Ee placeholder, asalu `HighResolutionImage` laage kanipinchali, kani adi asalu image ni, avasaram ayinappudu matrame (**lazy loading**) load cheyali.

Inkonni scenarios:
-   **Access Control:** Oka `Employee` object undi. Kevalam "Manager" role unna users matrame `getSalary()` method ni call cheyali. Migatha vallaki access ivvakudadu.
-   **Caching:** Network nunchi data fetch chese object undi. Prati sari network call cheyakunda, result ni cache chesi, next time cache nunchi ivvali.

Ee problems anni solve cheyadaniki manam **Proxy Pattern** ni vaadutam.

> The Proxy Pattern provides a surrogate or placeholder for another object to control access to it.

Simple ga cheppalante, client asalu object tho matladutunnanu anukuntadu, kani madhyalo mana **Proxy** (gatekeeper) untadu.

---

## The Core Idea: Stand-in and Control

Client, asalu object (Real Subject) బదులుగా Proxy object tho interact avutundi. Proxy ki, Real Subject ki iddariki common interface (Subject) untundi. So, client ki teda teliyadu.

Proxy, asalu object ki reference ni hold chestundi. Avasaram ayinappudu, adi asalu object ni create chesi, client request ni daaniki forward chestundi. Request ni forward chese mundu or tarvata, proxy tana logic (lazy loading, access check, caching) ni add chestundi.

```mermaid
classDiagram
    class Client
    class Subject {
        <<interface>>
        +request()
    }
    class RealSubject {
        +request()
    }
    class Proxy {
        -realSubject: RealSubject
        +request()
    }

    Client --> Subject
    Proxy ..|> Subject
    RealSubject ..|> Subject
    Proxy o-- RealSubject : controls access to
```

---

## Types of Proxies (Interview Focus!)

As per our roadmap, there are several types of proxies:

1.  **Virtual Proxy:** Mana image loading example laaga, expensive objects creation ni defer chestundi (lazy initialization).
2.  **Protection Proxy:** Mana employee salary example laaga, access control checks perform chestundi. Client ki permissions unnayo levo chustundi.
3.  **Remote Proxy:** Oka object different address space lo (e.g., vere server lo) unappudu, daaniki local representation ga pani chestundi. Network communication details ni hide chestundi.
4.  **Caching Proxy:** Expensive operation results ni cache chesi, subsequent calls ki fast ga response istundi.

### Let's Code a Virtual Proxy!

Manam image loading example ni implement cheddam.

**Step 1: The Subject Interface**

```java
// Image.java (Subject)
public interface Image {
    void display();
}
```

**Step 2: The Real Subject (The expensive object)**

```java
// RealImage.java (Real Subject)
public class RealImage implements Image {
    private final String filename;

    public RealImage(String filename) {
        this.filename = filename;
        // This is the expensive operation
        loadFromDisk();
    }

    private void loadFromDisk() {
        System.out.println("Loading image: " + filename + " from disk... (This is slow!)");
        // Simulate a delay
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void display() {
        System.out.println("Displaying image: " + filename);
    }
}
```

**Step 3: The Proxy Class**

```java
// ProxyImage.java (Proxy)
public class ProxyImage implements Image {
    private final String filename;
    private RealImage realImage; // The proxy holds a reference to the real subject

    public ProxyImage(String filename) {
        this.filename = filename;
        System.out.println("Proxy created for " + filename + ". Real image not loaded yet.");
    }

    @Override
    public void display() {
        // The real image is created and loaded only when display() is called for the first time.
        if (realImage == null) {
            System.out.println("Proxy: Real image needs to be loaded now.");
            realImage = new RealImage(filename);
        }

        // Now, delegate the call to the real subject
        realImage.display();
    }
}
```

**Step 4: The Client Code**

```java
// ImageViewer.java (Client)
public class ImageViewer {
    public static void main(String[] args) {
        System.out.println("Initializing viewer...");
        // Create proxies, not the real images. This is fast.
        Image image1 = new ProxyImage("photo1.jpg");
        Image image2 = new ProxyImage("photo2.png");

        System.out.println("\nViewer is ready. Images are not displayed yet.");
        System.out.println("----------------------------------------------");

        // Now, user clicks to display the first image.
        System.out.println("User wants to see photo1.jpg");
        image1.display(); // Loading happens here!

        System.out.println("\n----------------------------------------------");

        // User displays the same image again.
        System.out.println("User wants to see photo1.jpg again.");
        image1.display(); // No loading this time!
    }
}
```

### Interview Focus: Decorator vs. Proxy

Idi chala frequent ga adige question.

| Aspect             | Decorator                                     | Proxy                                            |
| ------------------ | --------------------------------------------- | ------------------------------------------------ |
| **Intent**         | To add or alter **behavior** of an object.    | To control **access** to an object.              |
| **Implementation** | Wraps an object to add new responsibilities.  | Stands in for an object, often managing its lifecycle. |
| **Client Knows?**  | Usually, the client code itself does the decorating. | Often, the client is unaware it's using a proxy. |
| **Analogy**        | Putting on clothes (hat, jacket).             | A security guard or a credit card.               |

---

**Exercise Time! 🏋️‍♂️**

As per our roadmap, it's time to practice.
**Task:** Create a **Protection Proxy** for a `ReportGenerator` class.
1.  Create a `Report` interface with a `generateReport()` method.
2.  Create a `RealReportGenerator` that implements it.
3.  Create a `User` class with a role (e.g., "Manager", "Developer").
4.  Create a `ReportGeneratorProxy` that takes a `User` in its constructor.
5.  The proxy's `generateReport()` method should only call the real generator's method if the user's role is "Manager". Otherwise, it should throw an `AccessDeniedException`.

---

**Cliffhanger:** Manam ippudu object access ni control cheyadam lo pro ayyam. Kani, oka vela mana system lo chala parts unte? For example, oka online order place cheyali ante, manam `PaymentService`, `InventoryService`, `ShippingService`, `NotificationService`... ila chala subsystems tho matladali. Client code ki ee complexity antha teliyakkarledu. Daaniki okka simple method `placeOrder()` unte chalu. Ee "simplification" problem ni a pattern solve chestundi? 🤔 Get ready for **The Facade Pattern**, the great simplifier! ✨ facade-pattern.md