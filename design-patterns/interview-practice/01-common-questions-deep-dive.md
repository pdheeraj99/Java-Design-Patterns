# Interview Practice: Common Questions Deep Dive 🎙️

Arey Mawa! Welcome to the interview practice round. Ikkada manam interviewer adige common questions ki, just definition cheppakunda, oka experienced professional laaga, practical examples tho, confident ga ela answer cheyalo nerchukundam.

---

### Q1: "Strategy vs. State pattern - Rendi diagrams okela untayi. Asalu teda enti?"

#### The "Noob" Answer:
"Strategy algorithms ni swap chestundi. State behavior ni change chestundi." (Correct, but too basic).

#### The "PRO" Answer (Use an Analogy):
"Good question! Rendi structure okela unna, vaati **purpose (intent)** completely veru. Nenu deenini oka simple analogy tho explain chestanu:

Imagine a video game character.
-   The character can have different **weapons**: a `Sword`, an `Axe`, or a `Bow`. Nuvvu ee weapons madhya switch avvochu. Idi **Strategy Pattern**. The character *HAS-A* weapon strategy, and the player (the Client) decides which one to use. The sword doesn't know about the axe.
-   The character can be in different **states**: `Running`, `Jumping`, or `Swimming`. Ee states lo character behavior maaripotundi. `Running` state lo `jump()` cheyochu, kani `Swimming` state lo cheyalem. `Running` state nunchi `Jumping` state ki transition untundi. Idi **State Pattern**. The character *IS-IN-A* state, and the state transitions are usually managed internally.

So, in short, I use **Strategy** when I want the **client to choose an algorithm** from a family of independent algorithms. I use **State** when an object's **behavior itself changes** as it moves through a well-defined lifecycle."

---

### Q2: "Okay, then when would you use Adapter, and when would you use Facade?"

#### The "Noob" Answer:
"Adapter interfaces ni convert chestundi. Facade interface ni simplify chestundi." (Correct, but lacks depth).

#### The "PRO" Answer (Focus on the Problem):
"I choose between them based on the problem I'm trying to solve.

-   I use **Adapter** when I have a **translation problem**. Ante, naa daggara unna oka class (`ClassA`) undi, kani nenu vaadalanukunna system ki `ClassB` type object kavali. Ee `ClassA` and `ClassB` interfaces match avvatledu. Appudu nenu oka `Adapter` create chesi, `ClassA` ni `ClassB` laaga act chesela chestanu. It's a **reactive fix** to make two existing, incompatible things work together. A power plug adapter is the perfect analogy.

-   I use **Facade** when I have a **complexity problem**. Ante, oka pani cheyadaniki, client 5-6 different subsystem classes tho matladalsi vastondi. Idi chala complex. Appudu nenu oka `Facade` class create chesi, aa 5-6 calls ni daani lopaliki move chesi, client ki oka single, simple method (`doThatOneThing()`) ni expose chestanu. It's a **proactive design choice** to make a system easier to use. A 'Start' button on a microwave is the analogy."

---

### Q3: "Decorator vs. Proxy - Rendu kuda wrappers ye. How do you decide?"

#### The "Noob" Answer:
"Decorator behavior add chestundi. Proxy access control chestundi." (Correct, but needs examples).

#### The "PRO" Answer (Focus on Intent and Client's View):
"Excellent question. Rendi kuda wrapping technique vaadina, vaati **intent** lo clear difference undi.

-   I use **Decorator** when I want to **add new responsibilities** to an object dynamically, and the client is usually aware of this. For example, `new BufferedInputStream(new FileInputStream(...))`. Ikkada nenu consciously `FileInputStream` ki "buffering" ane kottha power ni add chestunnanu. I can also stack multiple decorators, like wrapping it further in a `GzipInputStream`. The key is **augmenting behavior**.

-   I use **Proxy** when I want to **control access** to an object, and the client often *doesn't even know* it's talking to a proxy. The proxy has the exact same interface as the real object. For example, a **Virtual Proxy** for lazy-loading an image, or a **Protection Proxy** that checks security permissions before calling the real object's method. The key is **managing the object's lifecycle or access**.

So, nenu adige question: 'Am I adding new functionality visible to the client (Decorator), or am I managing the real object behind the scenes (Proxy)?' Ee answer batti nenu decide chestanu."

---

### Q4: "Okay, I get the theory. Tell me about a time you actually used one of these patterns in a real project."

#### The "Noob" Answer:
"Nenu Singleton ni database connection ki vaadanu." (Too common, doesn't show deep thinking).

#### The "PRO" Answer (Use the STAR method - Situation, Task, Action, Result):
"Absolutely. In my previous project, we were building a reporting service.
-   **(Situation):** The service needed to generate reports in different formats like `PDF`, `CSV`, and `Excel`. The core logic of fetching data and processing it was the same for all formats.
-   **(Task):** My task was to design the 'export' module in a way that was clean, and we could easily add new formats like `XML` in the future without changing the existing code.
-   **(Action):** I used the **Strategy Pattern**. I defined a `ReportExporter` interface with an `export(data)` method. Then I created `PdfExportStrategy`, `CsvExportStrategy`, and `ExcelExportStrategy` classes. The main `ReportService` (the Context) was configured with one of these strategies. When the user chose a format, the controller would set the appropriate strategy on the service before calling `generateReport()`.
-   **(Result):** This design was a huge success. It was completely decoupled. Later, when the business asked for `XML` export, a new developer was able to add it in just a few hours by simply creating a new `XmlExportStrategy` class. No existing, tested code was touched. This perfectly followed the Open/Closed principle."

Mawa, ee answers lo, manam just definition cheppatledu. We are showing that we understand the **'why'**, the **'when'**, and the **'how'**. This is what separates a good developer from a great one in an interview. Keep this approach in mind! 💪🔥