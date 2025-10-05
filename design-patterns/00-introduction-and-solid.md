# Day 1: Foundation & Core Concepts 🚀

Namaste, fellow coder! 🙏 Ee roju manam Java design patterns prapanchaniki mana prayananni modalettabotunnam. Mid-level interviews lo crack cheyadaniki idi chala important topic. Ready ga unnara? Let's dive in!

---

## Part 1: Design Patterns Ante Enti? 🤔 (What are Design Patterns?)

Imagine you're building a house. Every time you need to build a door, you don't reinvent it, right? You use a standard, proven design for a door.

**Design Patterns anthe!** Software lo manaku repeat ayye problems ki, already prove chesinchina, ready-made solutions ivve design patterns.

> "Design patterns are typical solutions to commonly occurring problems in software design."

Simple ga cheppalante, evaro experienced developers face chesina problems ki, వాళ్ళు kanipettina best solutions ni manam reuse chesukuntunnam.

### Interviews lo Enduku Important? 🧐

Interviewers adige questions ki design patterns use chesi answer cheste, adi mee experience ni, problem-solving skills ni చూపిస్తుంది.

1.  **Shared Language:** Team lo andaru "Let's use a Factory here" ante, అందరికీ ardam avutundi.
2.  **Proven Solutions:** Time-tested solutions kabatti, code quality and maintainability perugutundi.
3.  **Shows Experience:** Idi meeku just theory kaadu, practical knowledge undi ani prove chestundi.

### Three Main Categories 🗂️

Manam ee journey lo cover chese patterns ni moodu categories ga divide cheyochu:

1.  **Creational Patterns ( वस्तू నిర్మాణ పద్ధతులు):** Object creation mechanisms gurinchi deal chestayi. Evi code ni inka flexible ga, reusable ga chestayi.
    - *Example: Singleton, Factory, Builder.*
2.  **Structural Patterns (నిర్మాణాత్మక పద్ధతులు):** Objects and classes ni kalipi pedda structures ga ela form cheyalo cheptayi.
    - *Example: Adapter, Decorator, Facade.*
3.  **Behavioral Patterns (ప్రవర్తనా పద్ధతులు):** Objects madhya communication and responsibility assignments gurinchi focus chestayi.
    - *Example: Strategy, Observer, Command.*

---

## Part 2: SOLID Principles Refresher 💪

Design patterns ki SOLID principles ki chala close connection undi. Ee principles follow avutu code raaste, adi clean ga, maintainable ga, and easy to understand ga untundi. Let's do a quick recap!

### 1. S - Single Responsibility Principle (SRP)
*   **Concept:** "Okka class ki okate responsibility undali."
*   **Ante enti bhayya?:** Oka class or module, okka pani matrame cheyali. Example ki, `User` class undi anukondi. Adi user data (name, email) ni manage cheyali anthe kani, database lo save cheyadam, email pampadam lanti panulu cheyakudadu. Aa panulaki `UserDB` and `EmailService` lanti separate classes undali.
*   **Why?:** Change cheyadam easy avutundi. User data lo change vaste, `User` class okkate marustam.

### 2. O - Open/Closed Principle (OCP)
*   **Concept:** "Software entities... should be open for extension, but closed for modification."
*   **Ante enti?:** Unna code ni (class ni) modify cheyakunda, daniki kotta functionality add cheyagalagali.
*   **How?:** Interfaces or Abstract classes use chesi. For example, oka `PaymentProcessor` interface undi anukondi. Manam `CreditCardPayment`, `PayPalPayment` ani kotta payment methods add cheyochu, kani original `PaymentProcessor` interface ni eppudu touch cheyam.
*   **Why?:** Unna working code ni disturb cheyakunda, system ni expand cheyochu.

### 3. L - Liskov Substitution Principle (LSP)
*   **Concept:** "Objects of a superclass shall be replaceable with objects of its subclasses without breaking the application."
*   **Ante enti?:** Parent class place lo child class ni vaadithe, program lo elanti issue రాకూడదు.
*   **Example:** `Bird` ane parent class ki `fly()` method undi anukondi. `Sparrow` class `Bird` ni extend cheste `fly()` cheyagaladu. Kani `Ostrich` class `Bird` ni extend cheste `fly()` cheyaladu. So, `Ostrich` is not a good substitute for `Bird`. LSP violate avutondi. Daaniki బదులుగా `FlyingBird` and `NonFlyingBird` ani separate abstractions create cheyali.
*   **Why?:** Inheritance ni correct ga use cheyadaniki help chestundi.

### 4. I - Interface Segregation Principle (ISP)
*   **Concept:** "No client should be forced to depend on methods it does not use."
*   **Ante enti?:** Pedda pedda interfaces బదులుగా, chinnaga, specific ga unde interfaces create cheyali.
*   **Example:** `Worker` ane interface lo `work()` and `eat()` methods unnayi anukondi. `HumanWorker` ki rendu methods avasaram. Kani `RobotWorker` ki `eat()` avasaram ledu. So, `work()` method tho `Workable` interface, `eat()` method tho `Eatable` interface create cheyadam better.
*   **Why?:** Unnecessary methods implement cheyalsina avasaram undadu.

### 5. D - Dependency Inversion Principle (DIP)
*   **Concept:** "High-level modules should not depend on low-level modules. Both should depend on abstractions."
*   **Ante enti?:** Direct ga concrete classes mida depend avvakunda, interfaces (abstractions) mida depend avvali.
*   **Example:** `Notification` class direct ga `Email` class ni use cheyakudadu. `Notification` class `MessageService` (interface) mida depend avvali. Aa `MessageService` ni `EmailService` or `SMSService` classes implement cheyochu. Ee process ni **Dependency Injection** tho achieve chestam.
*   **Why?:** Code chala loosely coupled ga untundi. Testing and maintenance chala easy avutundi.

---

Phew! That's a solid foundation. 🔥 Ee concepts ni manasulo pettukondi, because next manam first creational pattern—**Singleton**—gurinchi deep dive cheyabotunnam!

**Cliffhanger:** Okka system lo okate object undali ante ela? Thread-safe ga ela manage cheyali? 🤔 Next session lo chuddam! ✨