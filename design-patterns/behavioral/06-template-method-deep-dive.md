# Behavioral Patterns: Template Method Deep Dive (The Recipe!) 🏗️

Arey Mawa! State pattern tho manam object behavior ni daani state batti marcham. Super! Ippudu manam inheritance ni chala clever ga use chese oka pattern ni chuddam.

Imagine nuvvu Biryani chestunnav. `Chicken Biryani` aina, `Mutton Biryani` aina, `Veg Biryani` aina, main recipe (the "algorithm") same to same untundi:
1.  Rice ni soak cheyi.
2.  Masala prepare cheyi. (**Ee step maarutundi!** Chicken ki oka laaga, Mutton ki inko laaga).
3.  Dum pettu.
4.  Serve cheyi.

Chusava? Main recipe (the "template") okate, kani madhyalo oka specific step matrame maarutondi. Ee "fixed algorithm skeleton with interchangeable steps" concept ye **The Template Method Pattern**.

**Core Idea:** Manam oka base abstract class lo, oka `final` "template method" (the recipe) define chestam. Ee method, algorithm loni anni steps ni correct order lo call chestundi. Ee steps lo konni common (base class lone implement chesinaవి), konni `abstract` (subclasses compulsory ga implement cheyalsinavi).

Let's see how this recipe works in code.

---

### Example 1: The Classic 🎓 (Building a House)

#### The Story (The Noob's Problem)
"Mawa, nenu oka construction company app chestunna. Manam `WoodenHouse` and `BrickHouse` build cheyali. Rendi lo kuda `buildFoundation()` and `buildWindows()` same. Kani `buildWalls()` and `buildPillars()` veru. Nenu rendu classes lo code ni copy-paste chestunna. Repu `GlassHouse` add cheyalante, malli copy-paste cheyali. Ee code duplication ni ela tagginchali?"

#### The Code (The Pro's Solution)
Oka common `HouseBuilder` recipe (template) create cheddam.

```java
// Step 1: The Abstract Class with the Template Method
public abstract class HouseBuilder {

    // This is the TEMPLATE METHOD. It's final so subclasses cannot change the algorithm order.
    public final void buildHouse() {
        buildFoundation(); // Common step
        buildPillars();    // Step that subclasses will define
        buildWalls();      // Step that subclasses will define
        buildWindows();    // Common step
        System.out.println("🏠 House is built!");
    }

    // Common steps are private and implemented in the base class
    private void buildFoundation() {
        System.out.println("Building a strong concrete foundation.");
    }
    private void buildWindows() {
        System.out.println("Installing modern glass windows.");
    }

    // Abstract steps that subclasses MUST provide
    protected abstract void buildPillars();
    protected abstract void buildWalls();
}

// Step 2: Concrete Subclasses that fill in the blanks
public class WoodenHouseBuilder extends HouseBuilder {
    @Override
    protected void buildPillars() {
        System.out.println("Building pillars with strong wood.");
    }
    @Override
    protected void buildWalls() {
        System.out.println("Building walls with wooden panels.");
    }
}

public class BrickHouseBuilder extends HouseBuilder {
    @Override
    protected void buildPillars() {
        System.out.println("Building pillars with steel and concrete.");
    }
    @Override
    protected void buildWalls() {
        System.out.println("Building walls with bricks.");
    }
}
```

#### Interview lo Ela Cheppali?
> "To avoid code duplication in processes that share a common algorithm structure, I would use the Template Method pattern. For a house building process, I'd create an abstract `HouseBuilder` class with a final `buildHouse()` template method. This method would call a series of steps. Common steps like `buildFoundation` would be implemented in the base class, while variable steps like `buildWalls` would be declared abstract, forcing subclasses like `WoodenHouseBuilder` and `BrickHouseBuilder` to provide their specific implementations. This ensures the algorithm's structure is preserved while allowing customization."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **Find Duplication:** Mee code lo, rendu or ekkuva classes lo same sequence of method calls undemo chudandi.
2.  **Create Abstract Base:** Aa common sequence ni oka `final` template method ga oka abstract base class lo pettandi.
3.  **Identify Variable Steps:** Aa sequence lo ye steps maarutunnayo, vaatini `abstract` cheyandi.
4.  **Implement Subclasses:** Original classes ni ee abstract class ni extend chesela marchandi. Avi ippudu kevalam abstract methods ni matrame implement chestayi.

---

### Example 2: The Framework View 🛠️ (JUnit Test Setup)

#### The Story (The Noob's Problem)
"Mawa, nenu JUnit tests rastunna. Prati test method ki mundu, nenu database connection open chesi, konni tables create cheyali. Test ayyaka, connection close cheyali. Ee setup and teardown logic ni prati `@Test` method lo rayala? Chala repetitive ga undi."

#### The Code (The Pro's Solution)
JUnit (and other testing frameworks) Template Method pattern ni vaadutayi.
-   **Template Method:** The test runner's internal `runTest` method.
-   **The "Recipe":**
    1.  Call all `@BeforeAll` methods (once per class).
    2.  For each test method:
        a. Call all `@BeforeEach` methods.
        b. Call the `@Test` method itself (this is the "variable step" you provide).
        c. Call all `@AfterEach` methods.
    3.  Call all `@AfterAll` methods (once per class).

```java
// How JUnit conceptually works
public abstract class MyTestClass {

    // You override these "hooks" to plug into the template.
    @BeforeEach
    public void setUp() {
        System.out.println("Setting up for a test...");
    }

    @AfterEach
    public void tearDown() {
        System.out.println("Tearing down after a test...");
    }

    // This is your implementation of a variable step
    @Test
    public void myActualTestLogic() {
        System.out.println("--- EXECUTING TEST LOGIC ---");
        assertTrue(true);
    }

    // The test runner calls a template method like this:
    // public final void run(Test aTest) {
    //     setUp();
    //     aTest.myActualTestLogic();
    //     tearDown();
    // }
}
```

#### Interview lo Ela Cheppali?
> "Testing frameworks like JUnit are a great example of the Template Method pattern. The framework's test runner defines a fixed algorithm for executing tests: `setup -> execute_test -> teardown`. As developers, we don't change this algorithm. Instead, we provide our implementation for the variable steps by annotating our methods with `@BeforeEach`, `@Test`, and `@AfterEach`. These are essentially hooks that allow us to plug our custom logic into the framework's execution template."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **Use Annotations:** JUnit 5 or TestNG lanti modern frameworks lo, manam direct ga ee annotations vaadutam.
2.  **`@BeforeEach`:** Prati test ki mundu common setup logic (e.g., creating a mock object, resetting a database) kosam vaadandi.
3.  **`@AfterEach`:** Prati test tarvata common cleanup logic (e.g., deleting temporary files, closing connections) kosam vaadandi.
4.  **`@BeforeAll` / `@AfterAll`:** Class mothaniki okasari matrame jaragalsina expensive setup/cleanup kosam vaadandi.

---

### Example 3: The Backend Scenario 🏭 (Data Processing Pipeline)

#### The Story (The Noob's Problem)
"Mawa, manam oka data pipeline build chestunnam. Source nunchi data teeskuni, daanini process chesi, destination ki rayali. `Read -> Process -> Write`. Ee flow fix. Kani, manam `File` nunchi `Database` ki, or `API` nunchi `Kafka` ki... ila different sources and destinations support cheyali."

#### The Code (The Pro's Solution)
Oka `DataProcessor` template create cheddam.

```java
public abstract class DataProcessor {
    // The Template Method
    public final void processData() {
        byte[] data = readData();
        byte[] processedData = process(data);
        saveData(processedData);
        System.out.println("✅ Data processing complete.");
    }

    // The variable steps that subclasses must implement
    protected abstract byte[] readData();
    protected abstract byte[] process(byte[] data);
    protected abstract void saveData(byte[] data);
}

// A concrete implementation
public class FileToDbProcessor extends DataProcessor {
    @Override
    protected byte[] readData() {
        System.out.println("Reading data from a source file...");
        return "file_data".getBytes();
    }
    @Override
    protected byte[] process(byte[] data) {
        System.out.println("Processing file data (e.g., converting format)...");
        return "processed_data".getBytes();
    }
    @Override
    protected void saveData(byte[] data) {
        System.out.println("Saving processed data to the database...");
    }
}
```

#### Interview lo Ela Cheppali?
> "In a data engineering project, I used the Template Method pattern to structure our ETL (Extract, Transform, Load) jobs. I created an abstract `DataProcessor` class with a `processData` template method that defined the sequence `read -> transform -> write`. Concrete classes like `S3ToRedshiftProcessor` or `ApiToKafkaProcessor` would then extend this base class and provide their specific implementations for the `readData`, `transformData`, and `saveData` steps, reusing the common orchestration logic."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **Apache Beam / Spark:** Real-world big data processing lo, Apache Beam or Spark lanti frameworks vaadutam. Avi ee concept ni inka advanced level lo implement chestayi.
2.  **Spring Batch:** Batch processing jobs kosam Spring Batch vaadutam. Andulo `ItemReader`, `ItemProcessor`, `ItemWriter` ane concepts untayi. Idi kuda Template Method pattern ki chala similar ga untundi. The framework provides the skeleton, and you provide the implementation for the steps.

---

### Example 4: The Unconventional Use-Case 🎮 (Game AI Turn)

#### The Story (The Noob's Problem)
"Mawa, mana turn-based game lo, prathi enemy (`Orc`, `Dragon`) turn vachinappudu, avi konni common steps follow avvali: 1. Status effects apply chesuko (e.g., poison damage). 2. A target ni select chesuko. 3. Action perform cheyi (attack, defend). 4. Turn end cheyi. Ee flow common, kani step 2 and 3 `Orc` ki, `Dragon` ki veru."

#### The Code (The Pro's Solution)
Oka `EnemyAI` template method.

```java
public abstract class EnemyAI {
    // The Template Method
    public final void executeTurn() {
        applyStatusEffects();
        chooseTarget(); // Variable step
        performAction();  // Variable step
        endTurn();
    }

    private void applyStatusEffects() { /* ... */ }
    private void endTurn() { /* ... */ }

    // Hooks or abstract methods for subclasses
    protected abstract void chooseTarget();
    protected abstract void performAction();
}

public class OrcAI extends EnemyAI {
    protected void chooseTarget() { System.out.println("Orc chooses the weakest player."); }
    protected void performAction() { System.out.println("Orc performs a basic club attack."); }
}

public class DragonAI extends EnemyAI {
    protected void chooseTarget() { System.out.println("Dragon chooses all players in front of it."); }
    protected void performAction() { System.out.println("Dragon breathes fire!"); }
}
```

#### Interview lo Ela Cheppali?
> "Template Method is also useful for structuring game AI. You can define a generic turn-based logic in an `EnemyAI` base class's `executeTurn` method. This template would have fixed steps like `applyStatusEffects` and variable steps like `chooseTarget` and `performAction`. Then, specific AI classes like `OrcAI` or `DragonAI` can provide their unique logic for choosing targets and attacking, while reusing the common turn structure."

#### Office lo Ela Vaadali? (The Blueprint)
Ee pattern game development lo chala common. Unity or Unreal Engine lo scripts రాసేటప్పుడు, manam base classes (like `MonoBehaviour`) ni extend chesi, `Start()`, `Update()`, `OnCollisionEnter()` lanti "hook" methods ni override chestam. The game engine venakala oka template method (`game loop`) ni run chestu, correct time lo ee hook methods ni call chestundi.

---

### Example 5: The Anti-Pattern / Pro-Move 🚨 (Template Method vs. Strategy)

#### The Story (The Noob's Problem)
"Mawa, House Builder example lo, `buildWalls` anedi oka step. Shipping cost example lo, `calculate` anedi oka algorithm. Rendu chudataniki okela unnayi. Ekkada Template Method vaadali? Ekkada Strategy vaadali? Full confusion!"

#### The Problem: This is a very common point of confusion. The key difference is **Inheritance vs. Composition**.

| Feature                 | Template Method (`HouseBuilder`)                                      | Strategy Pattern (`ShippingCalculator`)                               |
| ----------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **How it works?**       | Uses **Inheritance**. Subclasses *are a kind of* the base class.      | Uses **Composition**. Context *has a* strategy.                       |
| **What it changes?**    | Changes **parts of a single algorithm**. The skeleton is fixed.       | Replaces the **entire algorithm** with another one.                   |
| **Granularity**         | Fine-grained control. Manam chinna chinna steps ni override cheyochu. | Coarse-grained control. Manam motham algorithm ni swap chestam.       |
| **Runtime Flexibility** | Less flexible. Oka `WoodenHouse` object ni runtime lo `BrickHouse` ga marchalem. | More flexible. Manam runtime lo `setStrategy()` call chesi, algorithm ni easy ga marchochu. |

**The Pro-Move:** Explain the difference with the "Hollywood Principle".

#### Interview lo Ela Cheppali?
> "I choose between Template Method and Strategy based on the problem's nature and the required flexibility. I use **Template Method** when I have a fixed algorithm structure with minor variations in some steps. It's based on inheritance and follows the 'Hollywood Principle' - 'Don't call us, we'll call you,' where the base class calls the subclass methods.
>
> I use **Strategy**, on the other hand, when I need to switch out the entire algorithm at runtime. It's based on composition and is more flexible. For example, if I need to change the shipping calculator for a cart from 'Standard' to 'Express' after it's created, Strategy is the perfect choice. You can't do that with Template Method."

Mawa, ee 5 examples tho, Template Method mida neeku full command vachindani anukuntunna. It's all about creating a recipe and letting others fill in the special ingredients.

Next, manam oka complex system ni oka simple interface venakala ela hide cheyalo chuddam. Get ready for the **Facade Pattern**! ✨ facade-pattern.md