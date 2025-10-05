# Day 9: System Design with Patterns - Notification Service 📨

Let's tackle another common system design problem: A generic, multi-channel notification service.

**Problem:** Design a service that can send notifications (Email, SMS, Push) to users. The service should be scalable and extensible.

---

## Step 1: Understand the Requirements

A robust notification service needs to:
1.  Support multiple channels: Email, SMS, Push notifications.
2.  Allow for easy addition of new channels in the future (e.g., Slack, Teams).
3.  Allow for constructing complex notifications with various optional fields (title, body, icon, metadata).
4.  Be able to send a single notification through multiple channels at once (e.g., Email + Push).
5.  Handle cross-cutting concerns like rate limiting, caching, and priority-based routing.

## Step 2: Identify the Actors and Patterns

Let's map design patterns to solve these requirements.

### 1. Constructing Notifications: **Builder Pattern**

A notification can be complex: it has a recipient, a title, a body, maybe an icon, a priority, a TTL (time-to-live), etc. Many of these are optional.

-   **Pattern:** **Builder**
-   **Why?** To avoid a "telescoping constructor" with dozens of parameters. The Builder provides a fluent, readable API to construct a complex `Notification` object step-by-step and ensures it's immutable once built.
-   **Implementation:** `Notification notification = new Notification.Builder(recipient).withTitle("...").withBody("...").build();`

### 2. Sending via Multiple Channels: **Decorator Pattern**

A key requirement is to send a notification via one or more channels. We need to "stack" these sending behaviors.

-   **Pattern:** **Decorator**
-   **Why?** It allows us to dynamically add sending responsibilities to a base notifier object. We can wrap a base notifier in an `EmailDecorator`, then wrap that in an `SMSDecorator`. When we call `send()`, it will trigger the whole chain.
-   **Implementation:** An `Notifier` interface with a `send(notification)` method. A `BaseNotifier` (which does nothing) and then `EmailDecorator`, `SMSDecorator`, `PushDecorator` that wrap a `Notifier` and add their specific sending logic.

### 3. Subscribing to Events: **Observer Pattern**

Internal systems might want to know when a notification is sent, fails, or is opened.

-   **Pattern:** **Observer**
-   **Why?** To allow multiple other services (logging, analytics, billing) to "subscribe" to events from the `NotificationService` without creating tight coupling.
-   **Implementation:** The `NotificationService` acts as the `Subject`. We can have `LoggingObserver`, `AnalyticsObserver`, etc., that implement a `NotificationEventObserver` interface. When a notification is sent, the service calls `notify("SENT", notification)`.

### 4. Filtering and Routing: **Chain of Responsibility Pattern**

Before sending, a notification might need to go through several checks or processing steps.
-   Is the user subscribed to this type of notification?
-   Is this a high-priority notification that needs to bypass the queue?
-   Does it pass a spam filter?

-   **Pattern:** **Chain of Responsibility**
-   **Why?** To create a pipeline of processing steps. Each handler in the chain can process the notification and either pass it to the next handler or stop the chain. This is very flexible and adheres to SRP.
-   **Implementation:** A `NotificationHandler` chain. `DoNotDisturbHandler` -> `PriorityHandler` -> `SpamFilterHandler`. The client sends the notification to the head of the chain.

### 5. Rate Limiting and Caching: **Proxy Pattern**

Third-party SMS gateways are expensive. We need to control how often we call them.

-   **Pattern:** **Proxy**
-   **Why?** To control access to the real, expensive `SMSSender` object.
-   **Implementation:** A `ThrottlingProxy` can be placed in front of the `RealSMSSender`. The proxy keeps track of how many messages have been sent in the last minute. If the limit is exceeded, it can either reject the request or queue it. This is a form of **Protection Proxy**.

## Step 3: High-Level Diagram

```mermaid
classDiagram
    class NotificationBuilder {
        +build(): Notification
    }
    class Notifier {
        <<interface>>
        +send(notification)
    }
    class NotifierDecorator {
        <<abstract>>
        #wrapped: Notifier
    }
    class EmailDecorator {
        +send(notification)
    }
    class NotificationHandler {
        <<abstract>>
        #next: NotificationHandler
        +handle(notification)
    }
    class NotificationService {
        <<Subject>>
        +register(observer)
    }
    class ThrottlingProxy {
        <<Proxy>>
        -realSender: RealSMSSender
        +send()
    }

    NotificationBuilder ..> Notification
    NotifierDecorator --|> Notifier
    EmailDecorator --|> NotifierDecorator
    NotificationService --> NotificationHandler
    NotificationService --> Notifier
    ThrottlingProxy --> RealSMSSender
```

## Step 4: Explaining Trade-offs

-   **Decorator vs. Strategy for Channels:** "I chose the **Decorator** pattern for handling different channels because it naturally supports stacking multiple responsibilities—sending via Email *and* Push. If the requirement was to choose only *one* channel per notification, the **Strategy** pattern would have been a better fit, as it's designed for swapping out entire algorithms."
-   **Chain of Responsibility for Flexibility:** "By using the Chain of Responsibility for pre-processing, we can easily reorder or add new rules (like a `BlacklistHandler`) without changing the core sending logic. This makes the system very extensible."
-   **Why Proxy?** "I introduced a Proxy for the SMS sender to encapsulate the rate-limiting logic. This separates the business concern (sending an SMS) from the operational concern (managing cost and API limits). The rest of the system doesn't need to know that throttling is happening."

---

**Next Up:** We have practiced recognizing, comparing, and applying patterns in system design. The final step is to prepare for a mock interview and review everything we've learned. Let's head to Day 10! 🎓✨