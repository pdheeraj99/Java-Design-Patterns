# Tier 3 Patterns: Quick Guide ⚡

Arey Mawa! Welcome to the Tier 3 patterns. Ee patterns interviews lo Tier 1 and 2 antha frequent ga raavu, kani telusukunte neeku oka edge untundi. Manam వీటిని quick ga, to-the-point ga, mana 3 golden rules tho nerchukundam.

---

## 1. Chain of Responsibility Pattern 🔗 (The Assembly Line)

#### The Story (The Noob's Problem)
"Mawa, nenu oka expense report submit chestunna. Amount chinna ga unte, naa `Manager` approve chestaru. Inka ekkuva unte, `Director`. Inka ekkuva unte, `VP`. Nenu submit chesetappudu, 'ee amount ki evariki pampali?' ani nene decide cheyala? System ye chusukovali kada?"

#### The Pro's Solution
Request ni oka "chain" lo pampeddam. Prati approver, daaniki avasaram aite handle chestundi, lekapote chain lo unna next person ki pass chestundi.

```java
// The Handler abstract class
public abstract class Approver {
    protected Approver nextApprover;
    public void setNext(Approver next) { this.nextApprover = next; }
    public abstract void process(double amount);
}

// Concrete Handlers
public class Manager extends Approver {
    public void process(double amount) {
        if (amount <= 500) System.out.println("Manager approved.");
        else if (nextApprover != null) nextApprover.process(amount);
    }
}
public class Director extends Approver {
    public void process(double amount) {
        if (amount <= 5000) System.out.println("Director approved.");
        else if (nextApprover != null) nextApprover.process(amount);
    }
}
// ... and so on for VP

// Client Code:
// Approver manager = new Manager();
// Approver director = new Director();
// manager.setNext(director);
// manager.process(700); // Manager passes it to Director.
```

#### Interview lo Ela Cheppali?
> "I use the Chain of Responsibility pattern when multiple objects can handle a request, and the actual handler is unknown beforehand. It decouples the sender from the receiver. A classic example is an expense approval workflow where a request is passed along a chain of approvers (Manager -> Director -> VP) until one of them handles it. Java's `ServletFilter` mechanism is a great real-world example of this pattern."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **Use Case:** Validation pipelines. Oka object ni save chese mundu, adi chala rules pass avvali (`ValidationRule1`, `ValidationRule2`...). Ee rules ni oka chain laaga create cheyochu.
2.  **Spring:** Spring Security's filter chain is a perfect office example. Prati web request, an `AuthenticationFilter`, `AuthorizationFilter` lanti chain dwara veltundi.

---

## 2. Mediator Pattern 🚦 (The Traffic Controller)

#### The Story (The Noob's Problem)
"Mawa, nenu oka UI form chestunna. Andulo oka `Checkbox`, oka `TextBox`, oka `Button` unnayi. `Checkbox` check cheste, `Button` enable avvali. `TextBox` lo text unte, `Button` enable avvali. `Button` click cheste, `TextBox` clear avvali. Ippudu `Checkbox` ki `Button` gurinchi teliyali, `Button` ki `TextBox` gurinchi teliyali... anni okadanito okati matladukunte, code chala messy ('spaghetti code') aipotondi."

#### The Pro's Solution
Ee components anni direct ga matladukovadam బదులుగా, manam oka central **Mediator** (e.g., `FormDialog`) tho matladela cheddam. Prati component, event jaragagane Mediator ki cheptundi. Mediator, migatha components ki em cheyalo cheptundi.

```java
// The Mediator Interface
public interface FormMediator { void onEvent(UIComponent source, String event); }

// Colleague (the components)
public abstract class UIComponent { protected FormMediator mediator; /* ... */ }
public class Checkbox extends UIComponent { public void check() { mediator.onEvent(this, "checked"); } }
public class Button extends UIComponent { /* ... */ }

// Concrete Mediator
public class MyFormDialog implements FormMediator {
    private Checkbox termsCheckbox;
    private Button submitButton;

    public void onEvent(UIComponent source, String event) {
        if (source == termsCheckbox && "checked".equals(event)) {
            System.out.println("Mediator: Checkbox was checked, enabling button.");
            submitButton.setEnabled(true);
        }
    }
}
```

#### Interview lo Ela Cheppali?
> "I use the Mediator pattern to centralize complex communication between multiple objects and reduce tight coupling. Instead of objects talking directly to each other, they all talk to a central Mediator. The Mediator then orchestrates the interactions. A classic example is a dialog box in a UI, where the dialog itself acts as a mediator for all the widgets within it, like buttons and text fields."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **Identify "Spaghetti":** Chala classes okadanito okati tightly coupled ga unnayo chudandi.
2.  **Create Mediator:** A central class that knows about all the other classes (Colleagues).
3.  **Refactor:** Colleague classes lo, vere colleagues ki unna direct references teesi, Mediator ki reference pettandi. Anni communications Mediator dwara jaragali.

---

## 3. Memento Pattern ⏰ (The Time Machine)

#### The Story (The Noob's Problem)
"Mawa, nenu oka text editor chestunna. User 'Ctrl+Z' press cheste, last change anedi 'Undo' avvali. Ante, nenu editor యొక్క previous state ni ekkadaina save chesukovali. Kani, editor loni `text` field anedi private. Daanini bayatiki expose cheyakunda, state ni ela save cheyali?"

#### The Pro's Solution
Editor (the **Originator**) tana state ni oka separate `Memento` object lo petti, daanini `History` (the **Caretaker**) ki istundi. `History` ki Memento lopalina em undo teliyadu, adi just daanini hold chestundi. Undo kavali anappudu, `History` aa Memento ni malli `Editor` ki istundi.

```java
// The Memento: Stores the state. It's just a simple data holder.
public class EditorState { // This is the Memento
    private final String content;
    public EditorState(String content) { this.content = content; }
    public String getContent() { return content; }
}

// The Originator: The object whose state we want to save.
public class Editor {
    private String content;
    public void type(String text) { this.content = text; }
    public EditorState save() { // Creates a Memento
        return new EditorState(this.content);
    }
    public void restore(EditorState state) { // Restores from a Memento
        this.content = state.getContent();
    }
}

// The Caretaker: Holds the history of mementos.
public class History {
    private Stack<EditorState> states = new Stack<>();
    public void push(EditorState state) { states.push(state); }
    public EditorState pop() { return states.pop(); }
}
```

#### Interview lo Ela Cheppali?
> "To implement undo/redo functionality without breaking encapsulation, I would use the Memento pattern. The `Editor` (Originator) would create a `Memento` object containing its current state. This Memento is then stored by a `History` object (the Caretaker). The Caretaker cannot see or modify the Memento's state. To perform an undo, the Caretaker gives the Memento back to the Editor, which then restores its state from it. This preserves the encapsulation of the Editor."

#### Office lo Ela Vaadali? (The Blueprint)
1.  **Use Case:** Any feature that requires "snapshots" or "rollback" functionality.
2.  **Implementation:** Follow the Originator, Memento, Caretaker structure. Memento ni immutable (final fields) cheyadam anedi best practice.

---

## 4. Visitor and Interpreter Patterns (The "Rarely Seen" Duo)

Ee rendu patterns interviews lo chala rare ga adugutaru, and office lo kuda manam from-scratch rayadam chala takkuva. So, just core idea telusukunte chalu.

### Visitor Pattern 🚶‍♀️
-   **Core Idea:** You have a stable structure of different classes (e.g., `Book`, `DVD`). You want to add a **new operation** (e.g., `calculateTaxes()`) on all these classes **without changing their code**. The Visitor pattern lets you do this.
-   **When to use:** When you have a stable object structure, but you need to add new functions to it often. Compilers use it to perform different operations (like type-checking, code generation) on a syntax tree.

### Interpreter Pattern 📜
-   **Core Idea:** Used to build a parser for a simple language or grammar. You represent each rule in your grammar as a class.
-   **When to use:** When you need to process a simple, text-based language. For example, parsing a search query like `"find all songs by 'A.R. Rahman'"`.
-   **Office Reality:** For any complex language, you don't write this by hand. You use parser-generator tools like **ANTLR**.

Mawa, ee patterns tho, Tier 3 kuda complete ayyindi. You now have a very solid understanding of a wide range of patterns! Next, manam final review and practice loki veldam. Ready aa? 🔥🚀✨