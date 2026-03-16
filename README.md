# FinServe — Digital Banking & Transaction Management System

> A console-based Java application that simulates a banking backend system, built using core **Data Structures and Algorithms (DSA)** concepts. Designed for 2nd Year B.E./B.Tech Computer Science Engineering students.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Data Structures Used](#data-structures-used)
- [Project Structure](#project-structure)
- [Class Design](#class-design)
- [How to Run](#how-to-run)
- [Sample Output](#sample-output)
- [Fraud Detection — How It Works](#fraud-detection--how-it-works)
- [Algorithm Complexity Reference](#algorithm-complexity-reference)
- [Technologies Used](#technologies-used)
- [Viva Preparation](#viva-preparation)

---

## Project Overview

**FinServe** is a menu-driven console banking simulation built entirely in plain Java (no external frameworks). It models real-world banking operations — customer onboarding, multi-account management, deposits, withdrawals, fund transfers, EMI scheduling, fraud detection, teller token management, and admin undo/rollback — each powered by a specific data structure.

| Property | Details |
|---|---|
| Language | Java (JDK 8+) |
| Type | Console Application |
| Architecture | Layered OOP (model / ds / service / util) |
| Total Files | 16 Java classes |
| Total Packages | 4 |

---

## Features

| # | Feature | Description |
|---|---|---|
| 1 | **Customer Management** | Add customers, search by ID (HashMap O(1)) or name (linear O(n)), sort by balance or risk score |
| 2 | **Account Management** | Open Savings / Current / Loan accounts; EMI schedule stored in an Array |
| 3 | **Deposit / Withdraw** | Update balance, log to Linked List history, push to Undo Stack |
| 4 | **Fund Transfer** | Move funds between accounts; both accounts get transaction history entries |
| 5 | **Transaction History** | Per-account Linked List — newest transactions shown first (head insertion O(1)) |
| 6 | **Admin Undo / Rollback** | Stack-based LIFO undo — reverses the last transaction and restores balances |
| 7 | **Audit Trail** | Full Stack view, newest to oldest |
| 8 | **Service Requests** | FIFO Queue — customers raise requests, processed in arrival order |
| 9 | **Teller Token System** | Circular Queue — bank counter token machine with wrap-around slots |
| 10 | **Fraud Alerts** | Transactions ≥ Rs. 1 Lakh auto-generate alerts; Priority Queue (Max-Heap) processes highest risk first |
| 11 | **EMI Schedule** | Loan EMI calculated and stored in a fixed-size Array |
| 12 | **Search Comparison** | Side-by-side demo of naive O(n) search vs HashMap O(1) lookup |
| 13 | **Sort by Balance/Risk** | Bubble Sort on customer list — O(n²), demonstrates sorting algorithms |
| 14 | **Sample Data Auto-load** | On startup, 3 customers + 4 accounts + sample transactions are pre-loaded for demo |

---

## Data Structures Used

| Data Structure | Class / File | Operation | Why Used Here |
|---|---|---|---|
| **Array** | `Account.java` | O(1) index access | Fixed-size EMI schedule — size known at loan creation |
| **Singly Linked List** | `TransactionLinkedList.java` | Insert: O(1), Read: O(n) | Append-only transaction log; head insert = newest first |
| **Stack** | `UndoStack.java` | Push/Pop: O(1) | LIFO undo — last transaction is always reversed first |
| **Queue** | `ServiceRequestQueue.java` | Enqueue/Dequeue: O(1) | FIFO service requests — first raised = first processed |
| **Circular Queue** | `TellerTokenQueue.java` | Issue/Call: O(1) | Token slots reuse via modulo (%) — no wasted memory |
| **Priority Queue (Max-Heap)** | `FraudAlertQueue.java` | Add: O(log n), Poll: O(log n) | Highest-risk fraud alert always processed first |
| **HashMap** | `CustomerService`, `AccountService` | Get/Put: O(1) avg | Direct lookup of customer/account without linear scan |

---

## Project Structure

```
FinServe/
└── src/
    └── finserve/
        │
        ├── Main.java                        ← Entry point, menu-driven console
        │
        ├── model/                           ← Plain Java objects (data holders)
        │   ├── Customer.java                ← Customer details + List<Account>
        │   ├── Account.java                 ← Account type, balance, EMI Array
        │   ├── Transaction.java             ← Transaction record (type, amount, timestamp)
        │   ├── ServiceRequest.java          ← Service request entity
        │   └── FraudAlert.java              ← Implements Comparable for PriorityQueue ordering
        │
        ├── ds/                              ← Custom Data Structure implementations
        │   ├── TransactionNode.java         ← Linked List node (data + next pointer)
        │   ├── TransactionLinkedList.java   ← Singly Linked List for transaction history
        │   ├── UndoStack.java               ← Stack for undo + audit trail
        │   ├── ServiceRequestQueue.java     ← Standard FIFO Queue
        │   ├── TellerTokenQueue.java        ← Circular Queue with modulo wrap-around
        │   └── FraudAlertQueue.java         ← Priority Queue (Max-Heap) via java.util.PriorityQueue
        │
        ├── service/                         ← Business logic layer
        │   ├── CustomerService.java         ← HashMap cache, add/find/sort customers
        │   ├── AccountService.java          ← HashMap lookup, search comparison demo
        │   └── TransactionService.java      ← Orchestrates all DS; deposit/withdraw/transfer/fraud
        │
        └── util/
            └── SearchSortUtil.java          ← Bubble Sort + algorithm complexity reference table
```

---

## Class Design

### model/ — Data holders

| Class | Key Fields | Notable |
|---|---|---|
| `Customer` | `customerId`, `name`, `phone`, `kycVerified`, `riskScore`, `List<Account>` | `getTotalBalance()` sums all linked accounts |
| `Account` | `accountNumber`, `type` (enum), `balance`, `ownerId`, `double[] emiSchedule` | `setupEmiSchedule()` allocates the Array |
| `Transaction` | `transactionId`, `type` (enum), `amount`, `fromAccount`, `toAccount`, `reversed` | `reversed` flag used by UndoStack rollback |
| `ServiceRequest` | `requestId`, `customerId`, `requestType` (enum), `resolved` | `resolved` toggled when dequeued |
| `FraudAlert` | `alertId`, `transactionId`, `accountNumber`, `amount`, `riskScore` | Implements `Comparable<FraudAlert>` — descending by `riskScore` |

### ds/ — Data structures (written from scratch)

| Class | Data Structure | Key Methods |
|---|---|---|
| `TransactionLinkedList` | Singly Linked List | `addFirst()`, `printAll()`, `getLatest()` |
| `UndoStack` | Stack (ArrayList-backed) | `push()`, `pop()`, `peek()`, `printAuditTrail()` |
| `ServiceRequestQueue` | Queue (LinkedList-backed) | `enqueue()`, `dequeue()`, `peek()` |
| `TellerTokenQueue` | Circular Queue (Array) | `issueToken()`, `callNext()` — uses `(rear+1) % capacity` |
| `FraudAlertQueue` | Priority Queue (Max-Heap) | `addAlert()`, `processNext()`, `printAllAlerts()` |

### service/ — Business logic

| Class | Responsibility | DS Used |
|---|---|---|
| `CustomerService` | Add/find/list/sort customers | `HashMap<String, Customer>`, `ArrayList<Customer>` |
| `AccountService` | Create/find accounts, search demo | `HashMap<String, Account>` |
| `TransactionService` | All transactions, fraud, undo, tokens | All 6 DS classes + both HashMaps |

---

## How to Run

### Prerequisites
- Java JDK 8 or higher
- Any IDE (IntelliJ IDEA / Eclipse / VS Code) or terminal

### Compile and Run (Terminal)

```bash
# Navigate to the src directory
cd FinServe/src

# Compile all Java files
javac -d out $(find . -name "*.java")

# Run the application
java -cp out finserve.Main
```

### Run in IntelliJ IDEA
1. Open the `FinServe/src` folder as a project
2. Right-click `Main.java` → **Run 'Main.main()'**

### Run in VS Code
1. Install the **Extension Pack for Java**
2. Open `Main.java`
3. Click the **Run** button above `main()`

> **Note:** Sample data loads automatically on startup — 3 customers, 4 accounts, and sample transactions are ready to demo without any manual input.

---

## Sample Output

```
  ╔══════════════════════════════════════════════╗
  ║   Welcome to FinServe Banking System v1.0    ║
  ╚══════════════════════════════════════════════╝

  [System] Loading sample data...
  Customer added: [CUST001] Arjun Sharma | Phone: 9876543210 | KYC: Verified
  Customer added: [CUST002] Priya Nair   | Phone: 9123456789 | KYC: Verified
  Customer added: [CUST003] Rahul Gupta  | Phone: 9988776655 | KYC: Pending
  Account created: Acc# ACC1001 | Type: SAVINGS  | Balance: Rs. 50,000.00
  Account created: Acc# ACC1002 | Type: LOAN     | Balance: Rs. 0.00
  Account created: Acc# ACC1003 | Type: CURRENT  | Balance: Rs. 1,50,000.00
  Account created: Acc# ACC1004 | Type: SAVINGS  | Balance: Rs. 20,000.00
  Deposited Rs.25,000.00 to ACC1001. New Balance: Rs.75,000.00
  Deposited Rs.2,00,000.00 to ACC1003. New Balance: Rs.3,50,000.00
  ⚠  FRAUD ALERT raised: ALRT001 | Risk Score: 2.0
  [System] Sample data loaded successfully!

  Sample Account Numbers:
    Arjun Savings: ACC1001  |  Arjun Loan: ACC1002
    Priya Current: ACC1003  |  Rahul Savings: ACC1004
  Sample Customer IDs:
    Arjun: CUST001  |  Priya: CUST002  |  Rahul: CUST003

  ══════════════════════════════════
        FINSERVE MAIN MENU
  ══════════════════════════════════
  1. Customer Management
  2. Account Management
  3. Transactions
  4. Service Requests
  5. Fraud Alerts
  6. Teller Token System
  7. Admin Panel (Undo/Audit)
  8. Algorithm Complexity Reference
  0. Exit
  ══════════════════════════════════
```

### Transaction History (Linked List — newest first)
```
  Transaction History for ACC1001:
  1. [TXN0004] TRANSFER   | Rs.30,000.00 | ACC1003 -> ACC1001 | 15-03-2025 10:32:45
  2. [TXN0002] WITHDRAWAL | Rs.5,000.00  | ACC1001            | 15-03-2025 10:32:44
  3. [TXN0001] DEPOSIT    | Rs.25,000.00 | ACC1001            | 15-03-2025 10:32:44
```

### Admin Undo (Stack pop)
```
  [UNDO] Reversed TRANSFER of Rs.30,000.00 from ACC1003 to ACC1001
  ACC1001 balance restored to Rs.70,000.00
```

### Fraud Alert (Priority Queue — highest risk first)
```
  Pending Fraud Alerts (Highest Risk First):
  1. [ALERT ALRT001] TxnID: TXN0003 | Acc: ACC1003 | Rs.2,00,000.00 | Risk: 2.0
```

### Search Comparison
```
  Naive Search   (O(n)):  12,400 ns | Found: ACC1001
  HashMap Lookup (O(1)):     380 ns | Found: ACC1001
  HashMap lookup is significantly faster at scale.
```

### EMI Schedule (Array)
```
  EMI Schedule (12 months):
    Month  1: Rs. 44,060.28
    Month  2: Rs. 44,060.28
    ...
    Month 12: Rs. 44,060.28
  (Loan: Rs.5,00,000 | 12 months | 10.5% p.a.)
```

---

## Fraud Detection — How It Works

The fraud detection logic lives in `TransactionService.java` inside the `checkFraud()` method:

```java
private static final double FRAUD_THRESHOLD = 100000.0; // Rs. 1 Lakh

private void checkFraud(Transaction txn, Account acc) {
    if (txn.getAmount() >= FRAUD_THRESHOLD) {

        // Risk score: scales linearly, capped at 10.0
        double riskScore = Math.min(10.0, txn.getAmount() / 100000.0);

        // Build the alert object
        FraudAlert alert = new FraudAlert(
            "ALRT" + String.format("%03d", alertCounter++),
            txn.getTransactionId(),
            acc.getAccountNumber(),
            txn.getAmount(),
            riskScore,
            "Large transaction detected"
        );

        // Push into Max-Heap — highest risk processed first
        fraudQueue.addAlert(alert);

        // Update customer risk score — only ever increases
        Customer owner = customerService.findById(acc.getOwnerId());
        if (owner != null) {
            owner.setRiskScore(Math.max(owner.getRiskScore(), riskScore));
        }
    }
}
```

**Detection is threshold-based:**

| Transaction Amount | Risk Score |
|---|---|
| Rs. 1,00,000 | 1.0 |
| Rs. 2,50,000 | 2.5 |
| Rs. 5,00,000 | 5.0 |
| Rs. 10,00,000+ | 10.0 (capped) |

**Why `FraudAlert` implements `Comparable`:**

```java
@Override
public int compareTo(FraudAlert other) {
    return Double.compare(other.riskScore, this.riskScore); // descending
}
```

Java's `PriorityQueue` is a Min-Heap by default. By reversing the comparison (other - this instead of this - other), the highest risk score always sits at the top — making it behave as a Max-Heap. This is why `fraudQueue.processNext()` always returns the most dangerous alert first.

---

## Algorithm Complexity Reference

```
╔══════════════════════════════════════════════════════╗
║          Algorithm Complexity Reference              ║
╠══════════════════════════════════════════════════════╣
║ Operation              │ DS Used        │ Complexity  ║
╠══════════════════════════════════════════════════════╣
║ Customer lookup by ID  │ HashMap        │ O(1)        ║
║ Account lookup         │ HashMap        │ O(1)        ║
║ Search by name (naive) │ ArrayList      │ O(n)        ║
║ Sort by balance        │ Bubble Sort    │ O(n²)       ║
║ Add transaction        │ Linked List    │ O(1)        ║
║ Undo transaction       │ Stack pop      │ O(1)        ║
║ Process service req    │ Queue dequeue  │ O(1)        ║
║ Process fraud alert    │ PQ poll (Heap) │ O(log n)    ║
║ Issue teller token     │ Circular Queue │ O(1)        ║
║ EMI lookup by month    │ Array index    │ O(1)        ║
╚══════════════════════════════════════════════════════╝
```

---

## Technologies Used

| Category | Technology |
|---|---|
| Language | Java (JDK 8+) |
| Platform | Console / Terminal |
| IDE | IntelliJ IDEA / Eclipse / VS Code |
| Data Structures | Custom implementations + `java.util` (PriorityQueue, LinkedList, HashMap) |
| OOP Concepts | Encapsulation, Inheritance, Polymorphism, Interfaces (`Comparable`), Enums |
| Build Tool | `javac` (no Maven/Gradle — plain Java) |

---

## Viva Preparation

**Q: Why Linked List for transaction history instead of ArrayList?**
> Linked List allows O(1) head insertion — no shifting of elements. Since transactions are always added newest-first and we never need random index access, a Linked List is ideal. ArrayList would require O(n) shifting on every insert at position 0.

**Q: Why Stack for the undo feature?**
> Undo follows LIFO (Last In, First Out) — the most recent transaction must be reversed first. Every transaction is pushed onto the stack. When admin undoes, the top (most recent) is popped and its effect is reversed.

**Q: What is the difference between Queue and Circular Queue?**
> A normal Queue leaves empty slots at the front after dequeuing, wasting memory. A Circular Queue reuses those slots by wrapping `front` and `rear` using `% capacity`. In our token system, after token #10 is served, slot 0 becomes available again.

**Q: Why Priority Queue for Fraud Alerts instead of normal Queue?**
> In a normal Queue (FIFO), a Rs. 1,000 alert would be processed before a Rs. 50,00,000 alert if it arrived first. A Priority Queue (Max-Heap) always serves the highest-risk alert first regardless of arrival order.

**Q: How does HashMap give O(1) lookup?**
> HashMap computes `hashCode(key)` and maps it directly to a bucket index. No looping needed — the exact bucket is accessed in constant time on average.

**Q: Why Bubble Sort? Isn't it slow?**
> Bubble Sort is O(n²), which is slow at scale. However, our dataset is small (a college simulation). The purpose is to demonstrate sorting and explain its complexity. In production, `Collections.sort()` with TimSort O(n log n) would be used.

**Q: What OOP concepts are used?**
> Encapsulation (private fields + getters/setters), Polymorphism (TransactionType enum, Comparable interface), Composition (Customer has-a List\<Account\>), Abstraction (service classes hide DS details from Main).

**Q: How does fraud detection work?**
> It compares every transaction amount against `FRAUD_THRESHOLD = 100000.0`. If amount ≥ threshold, a risk score is computed as `Math.min(10.0, amount / 100000)` and a `FraudAlert` is added to the Max-Heap Priority Queue.

---

## Author

> **Project:** FinServe — Digital Banking & Transaction Management System
> **Course:** Data Structures and Algorithms
> **Year:** 1st Year B.Tech Computer Science Engineering
> **Academic Year:** 2024–25

---

*Built with plain Java. No frameworks. No shortcuts. Every data structure implemented with intention.*
