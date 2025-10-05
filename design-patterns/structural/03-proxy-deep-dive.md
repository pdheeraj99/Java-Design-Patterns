# Structural Patterns: Proxy Deep Dive (The Gatekeeper!) 🕵️‍♂️

Arey Mawa! Welcome to Tier 2 patterns. Ikkada manam inkonni powerful concepts nerchukuntam. First, the **Proxy Pattern**.

Nuvvu "Proxy" ane word vini untav kada? College lo proxy attendence, or internet lo proxy server. Rendi lo common point enti? **"ఒకరి బదులుగా ఇంకొకరు"** (someone acting on behalf of another). Software lo kuda anthe.

Proxy pattern ante, manam asalu object బదులుగా, oka "dummy" or "surrogate" object ni create chesi, client ki istam. Client aa dummy object thone matladutundi, daniki asalu object tho matladutunnanu ane feeling untundi. Ee dummy object (the Proxy), venakala asalu object ki access ni control chestundi.

Let's see how this "gatekeeper" works with our new 3 golden rules.

---

### Example 1: The Classic 🎓 (Lazy Loading an Image)

#### The Story (The Noob's Problem)
"Mawa, nenu oka photo gallery app chestunna. App open cheyagane, home screen lo 100 photo thumbnails chupinchali. Kani, app chala slow ga start avutondi. Enduku ante, nenu `new HighResolutionImage("photo1.jpg")` ani call cheyagane, adi 50MB unna original image ni memory loki load chesestondi. 100 photos ki 100 sarlu ila chestunte, app start avvadanike chala time padutondi. User inka ye photo click cheyaledu, appude antha load enduku?"

#### The Code (The Pro's Solution)
Ee problem ki solution ye **Virtual Proxy**. Ante, avasaram ayinappudu matrame asalu object ni create chese proxy.

```java
// Step 1: Renditiki common interface create cheddam. Client deenithone matladutundi.
public interface Image {
    void display();
}

// Step 2: Asalu, "expensive" object. Idi load avvadaniki time padutundi.
public class RealImage implements Image {
    private String filename;
    public RealImage(String filename) {
        this.filename = filename;
        loadFromDisk(); // The slow operation!
    }
    private void loadFromDisk() {
        System.out.println("🏋️‍♂️ Loading " + filename + " from disk... (SLOW OPERATION)");
    }
    public void display() {
        System.out.println("🖼️ Displaying " + filename);
    }
}

// Step 3: Mana Gatekeeper, the Proxy!
public class ProxyImage implements Image {
    private RealImage realImage; // It holds the real object, but it's initially null.
    private String filename;

    public ProxyImage(String filename) {
        this.filename = filename;
    }

    public void display() {
        // Avasaram ayinappudu MATRAME asalu object ni create cheddam.
        if (realImage == null) {
            System.out.println("💡 Proxy: Real image not loaded yet. Loading now...");
            realImage = new RealImage(filename); // Lazy Loading!
        }
        // Ippudu asalu object ki pani appagiddam.
        realImage.display();
    }
}
```

#### Interview lo Ela Cheppali?
> "A classic use case for the Proxy pattern is **lazy initialization**, also known as a **Virtual Proxy**. In a photo gallery application, instead of loading all high-resolution images at startup, I would provide the client with `ProxyImage` objects. These proxies are lightweight. Only when the client calls the `display()` method on a proxy for the first time does the proxy create and load the actual `RealImage` object. This significantly improves the application's startup time and saves memory."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **Identify:** Mee code lo expensive object creations (`new ExpensiveObject()`) ekkada unnayo chudandi. (e.g., Database connections, file parsing, network calls).
2.  **Create Interface:** Aa expensive object ki, oka interface (`Image`) create cheyandi.
3.  **Implement Proxy:** Aa interface ni implement chese oka Proxy class (`ProxyImage`) rayandi. Lopalina, asalu object ki null reference pettukondi.
4.  **Lazy Load:** Proxy loni method (`display()`) lo, asalu object `null` aite, appudu `new ExpensiveObject()` call cheyandi.
5.  **Replace:** Client code lo, `new ExpensiveObject()` బదులుగా `new ProxyForExpensiveObject()` vaadandi. Anthe!

---

### Example 2: The Framework View 🛠️ (Spring AOP)

#### The Story (The Noob's Problem)
"Mawa, Spring lo manam oka method mida `@Transactional` ani pedite chalu, transaction automatically start ayyi, end avutondi. Leda `@PreAuthorize('hasRole(\"ADMIN\")')` ani pedite, security check jarugutondi. Ee magic antha ela jarugutundi? Mana business logic method venakala, mundu ee code antha evaru add chestunnaru?"

#### The Code (The Pro's Solution)
Ee magic venakala unna hero ye **Proxy Pattern**. Spring, runtime lo mana `UserService` object బదులుగా, daani **proxy** ni create chestundi. Ee proxy, asalu method ni call chese mundu transaction ni start chesi, tarvata commit chestundi.

```java
// Your original service
public class UserServiceImpl implements UserService {
    public void createUser(String username) {
        System.out.println("Executing business logic: Creating user " + username);
    }
}

// What Spring creates at runtime (Simplified Concept)
public class TransactionalProxy implements UserService {
    private UserServiceImpl realService; // Wraps the real service

    public TransactionalProxy(UserServiceImpl realService) {
        this.realService = realService;
    }

    public void createUser(String username) {
        System.out.println("PROXY: Starting transaction...  memulai");
        try {
            realService.createUser(username); // Call the real method
            System.out.println("PROXY: Committing transaction... పూర్తి");
        } catch (Exception e) {
            System.out.println("PROXY: Rolling back transaction... రద్దు");
            throw e;
        }
    }
}

// When you @Autowired UserService, Spring gives you the PROXY, not the real object!
```

#### Interview lo Ela Cheppali?
> "Spring AOP (Aspect-Oriented Programming) is a powerful real-world implementation of the Proxy pattern. When we annotate a method with something like `@Transactional` or `@Cacheable`, Spring doesn't modify our class's bytecode. Instead, it creates a **dynamic proxy** at runtime that wraps our bean. This proxy intercepts method calls, applies the required behavior (like starting a transaction or checking a cache), and then delegates the call to the actual business method. This keeps our business logic clean and free of cross-cutting concerns."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **Add Dependency:** `spring-boot-starter-aop` ni mee `pom.xml` or `build.gradle` lo add cheyandi.
2.  **Create Aspect:** Oka `@Aspect` class create cheyandi.
3.  **Define Pointcut:** Ee logic ye methods ki apply avvalo cheppadaniki oka Pointcut rayandi (e.g., `execution(* com.myapp.service.*.*(..))`).
4.  **Create Advice:** `@Before`, `@After`, `@Around` lanti annotations tho advice methods rayandi. Ee methods lo mee cross-cutting logic (logging, security) untundi.
5.  **Enable AOP:** Mee main application class mida `@EnableAspectJAutoProxy` petti, Spring ki proxy-based AOP ni enable cheyamani cheppandi.

---

### Example 3: The Backend Scenario 🏭 (Protection Proxy)

#### The Story (The Noob's Problem)
"Mawa, mana HR app lo, `EmployeeService` undi. Daani lo `getSalary()` and `getPerformanceReview()` ane methods unnayi. `getPerformanceReview()` anedi evaraina chudochu. Kani `getSalary()` anedi kevalam `MANAGER` role unna vallu matrame chudali. Ee check ni `EmployeeService` lo `if (user.getRole() == 'MANAGER')` ani petteyoccha?"

#### The Code (The Pro's Solution)
Business logic ni security logic tho mix cheyakudadu. Oka **Protection Proxy** vaadudam.

```java
public interface EmployeeService {
    String getPerformanceReview(int employeeId);
    double getSalary(int employeeId);
}

public class RealEmployeeService implements EmployeeService {
    public String getPerformanceReview(int id) { return "Employee is doing great!"; }
    public double getSalary(int id) { return 50000.0; }
}

public class EmployeeServiceProxy implements EmployeeService {
    private RealEmployeeService realService = new RealEmployeeService();
    private User currentUser;

    public EmployeeServiceProxy(User currentUser) { this.currentUser = currentUser; }

    public String getPerformanceReview(int id) {
        return realService.getPerformanceReview(id); // No security needed here
    }

    public double getSalary(int id) {
        // The GATEKEEPER logic!
        if ("MANAGER".equals(currentUser.getRole())) {
            return realService.getSalary(id);
        } else {
            throw new AccessDeniedException("You are not authorized to view salary.");
        }
    }
}
```

#### Interview lo Ela Cheppali?
> "To enforce access control rules without cluttering my business logic, I would use a **Protection Proxy**. For example, to restrict access to a `getSalary()` method, I would create an `EmployeeServiceProxy`. This proxy would first check the role of the current user. If the user has the required 'MANAGER' role, it delegates the call to the `RealEmployeeService`; otherwise, it throws an `AccessDeniedException`. This separates security concerns from business logic."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **Define Interface:** Business service ki oka interface (`EmployeeService`) undali.
2.  **Create Real Service:** Business logic antha ee real service (`RealEmployeeService`) lo pettandi.
3.  **Create Proxy:** Interface ni implement chese proxy (`EmployeeServiceProxy`) rayandi. Constructor lo `User` object teeskondi.
4.  **Implement Checks:** Proxy methods lo, user role ni check chesi, logic raayandi.
5.  **Inject Proxy:** Mee Controller or client classes lo, `RealEmployeeService` బదులుగా `EmployeeServiceProxy` ni inject cheyandi.

---

### Example 4: The Unconventional Use-Case 🎮 (Caching Proxy)

#### The Story (The Noob's Problem)
"Mawa, manam oka dictionary app chestunnam. Adi oka third-party API ni call chesi word meanings testondi. Ee API call chala slow. User okate word ("Proxy") ni 10 sarlu search cheste, manam 10 sarlu slow API call chestunnam. Waste kada?"

#### The Code (The Pro's Solution)
Results ni cache cheddam! A **Caching Proxy** is the perfect tool.

```java
public interface DictionaryService {
    String getMeaning(String word);
}

public class RealDictionaryService implements DictionaryService {
    public String getMeaning(String word) {
        System.out.println("📞 Calling expensive 3rd party API for '" + word + "'...");
        // ... simulate network delay ...
        return "A person authorized to act for another.";
    }
}

public class CachingDictionaryProxy implements DictionaryService {
    private RealDictionaryService realService = new RealDictionaryService();
    private Map<String, String> cache = new HashMap<>();

    public String getMeaning(String word) {
        // First, check the cache!
        if (cache.containsKey(word)) {
            System.out.println("✅ Found '" + word + "' in cache!");
            return cache.get(word);
        }

        // If not in cache, call the real service
        String meaning = realService.getMeaning(word);
        // Store the result in the cache for next time
        cache.put(word, meaning);
        return meaning;
    }
}
```

#### Interview lo Ela Cheppali?
> "To optimize repeated calls to an expensive resource, like a network API, I would use a **Caching Proxy**. The proxy would maintain an in-memory cache, like a `HashMap`. When a request comes in, the proxy first checks the cache. If a valid result is found, it's returned immediately, avoiding the slow network call. If not, the proxy delegates the call to the real service, stores the result in the cache, and then returns it to the client. This can dramatically improve response times."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **Identify Slow Operations:** Mee code lo network calls, heavy computations, or DB queries ni identify cheyandi.
2.  **Use a Cache Library:** Simple `HashMap` kaakunda, Guava Cache or Caffeine lanti professional caching libraries vaadandi. Avi cache size, eviction policies (e.g., remove after 10 minutes), lanti features istayi.
3.  **Create Proxy:** Mee service ki oka caching proxy rayandi. Lopalina, ee caching library ni vaadandi.
4.  **Wrap the Service:** Client code lo, asalu service ni ee caching proxy tho wrap cheyandi.

---

### Example 5: The Anti-Pattern / Pro-Move 🚨 (Proxy vs. Decorator)

#### The Story (The Noob's Problem)
"Mawa, nenu ippudu `Image` ki lazy loading (Proxy) and oka 'Copyright' watermark (kottha functionality) rendu add cheyali. Rendu kuda wrappers ye. Proxy vaadala? Decorator vaadala? Confusion ga undi!"

#### The Code (The Pro's Solution)
Ee renditiki తేడా vaati **INTENT** (purpose) lo undi.

-   **Proxy's Intent:** To **CONTROL ACCESS**. It manages the lifecycle of the real object. Client ki adi proxy tho matladutunnanu ani teliyakpovachu. Usually, oka object ki oka proxy untundi (e.g., security proxy).
-   **Decorator's Intent:** To **ADD BEHAVIOR/RESPONSIBILITY**. Client ye object ni decorate cheyalani decide chestundi. Manam multiple decorators ni okati mida okati stack cheyochu.

**The Pro-Move is to combine them!**

```java
public interface Image { void display(); }
public class RealImage implements Image { /* ... */ }

// First, the Proxy for lazy loading
public class ProxyImage implements Image { /* ... lazy loading logic ... */ }

// Now, the Decorator for adding a watermark
public class WatermarkDecorator implements Image {
    private Image wrappedImage;
    public WatermarkDecorator(Image image) { this.wrappedImage = image; }
    public void display() {
        wrappedImage.display();
        System.out.println("WATERMARK: © MyCompany"); // Added behavior
    }
}

// How the client uses them together
// 1. Create a proxy for the expensive object
Image image = new ProxyImage("my_photo.jpg");

// 2. Decorate the proxy to add new functionality
Image watermarkedImage = new WatermarkDecorator(image);

// 3. Display it!
watermarkedImage.display();
// Output:
// Proxy: Real image not loaded yet. Loading now...
// 🏋️‍♂️ Loading my_photo.jpg from disk...
// 🖼️ Displaying my_photo.jpg
// WATERMARK: © MyCompany
```

#### Interview lo Ela Cheppali?
> "While both Proxy and Decorator are wrapper patterns, their intent is different. I use **Proxy to control access** to an object, for things like lazy loading, security, or caching. I use **Decorator to add or alter behavior**, like adding a watermark to an image or compression to a data stream. They are not mutually exclusive; in fact, they can be used together powerfully. For example, you can decorate a proxy object. A client might be given a `ProxyImage` for lazy loading, and the client code can then choose to wrap it in a `WatermarkDecorator` to add a watermark."

Mawa, ee 5 examples tho, Proxy pattern mida neeku full command vachindani anukuntunna. Gatekeeper laaga access control cheyadam ippudu neeku chala easy! 😎

Next, manam oka action/request ne oka object laaga ela wrap cheyalo chuddam. Get ready for the **Command Pattern**! 🎖️✨