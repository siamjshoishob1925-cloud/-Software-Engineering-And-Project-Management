
# Software Design — Questions and Model Answers

**Course:** Software Engineering Project Management  
**Course Code:** ICT_3107  
**Topic:** Software Design  
**Assessment:** OBE Practice Assessment — BNQF Level 7  
**Total Marks:** 40 | **Duration:** 1 Hour

---

## Question 1 — Design Fundamentals & Modularity (8 Marks)

### 1(a) Define abstraction and encapsulation / information hiding. (2)

**Abstraction:** A view of an object that focuses on information relevant to a particular purpose and ignores the remaining details.

**Encapsulation / Information Hiding:** Grouping and packaging the internal details of an abstraction and making those details inaccessible to external entities.

### 1(b) Architectural design, detailed design, and design rationale. (3)

- **Architectural design:** High-level design that describes how the software is organized into components.
- **Detailed design:** Specifies the desired internal behavior of those components.
- **Importance of design rationale:** Recording the reasons behind nontrivial design decisions helps future developers understand why a decision was made. It prevents intentional design choices from being changed blindly and improves long-term maintainability.

### 1(c) Classify the cohesion of the two modules. (3)

- **OrderPipeline — Sequential cohesion:** The output of one operation becomes the input of the next: `takeOrder()` → `calculateBill()` → `generateReceipt()`.
- **StuffModule — Coincidental cohesion:** It groups unrelated operations such as `playNotificationSound()`, `connectMySQL()`, and `formatStudentName()`.
- **Comparison:** Sequential cohesion is much stronger because its operations contribute to one connected task. Coincidental cohesion is the weakest type and makes a module harder to understand, test, and maintain.

---

## Question 2 — Software Design Quality & OO Metrics (8 Marks)

### 2(a) Define CBO and RFC, including exclusions. (2)

- **CBO (Coupling Between Object classes):** The number of other classes used by a class. In the course convention, inheritance relationships are typically excluded.
- **RFC (Response For a Class):** The number of local methods in a class plus the number of distinct methods called by those methods: `RFC(A) = M + R`. Standard API/library calls are normally excluded; the course convention counts same-project methods.

### 2(b) Calculate WMC and LCOM2 for SmartThermostat. (4)

Given:

- Methods counted: constructor, `setTargetTemp()`, and `regulate()`; therefore `m = 3`.
- Attributes: `currentTemp`, `targetTemp`, `heater`, and `fan`; therefore `a = 4`.

#### 1. McCabe's WMC

For each method, McCabe complexity = number of decision conditions + 1.

| Method | Decision conditions | Complexity |
|---|---:|---:|
| Constructor | 0 | 0 + 1 = 1 |
| `setTargetTemp()` | 0 | 0 + 1 = 1 |
| `regulate()` | 5 `if` statements | 5 + 1 = 6 |

**WMC = 1 + 1 + 6 = 8**

#### 2. LCOM2

Formula:

`LCOM2 = 1 - (Σ maᵢ / (m × a))`

Here, `maᵢ` is the number of methods that access attribute `i`.

| Attribute | Methods that access it | maᵢ |
|---|---|---:|
| `currentTemp` | Constructor, `regulate()` | 2 |
| `targetTemp` | Constructor, `setTargetTemp()`, `regulate()` | 3 |
| `heater` | Constructor, `regulate()` | 2 |
| `fan` | Constructor, `regulate()` | 2 |

- `Σ maᵢ = 2 + 3 + 2 + 2 = 9`
- `m = 3`, `a = 4`

`LCOM2 = 1 - (9 / (3 × 4))`  
`= 1 - (9 / 12)`  
`= 1 - 0.75`  
**LCOM2 = 0.25**

### 2(c) Interpret LCOM2 and explain LCOM3 > 1. (2)

- **LCOM2 = 0.25:** The score is close to 0. Since lower LCOM2 indicates better cohesion, this suggests that `SmartThermostat` has good cohesion.
- **Why LCOM3 > 1 indicates dead attributes:**  
  `LCOM3 = (m - (Σ maᵢ / a)) / (m - 1)`.  
  For LCOM3 to be greater than 1, the average number of methods accessing each attribute, `Σ maᵢ / a`, must be less than 1. This means at least one attribute is not accessed by any method (`maᵢ = 0`). Such an unused attribute is called a **dead attribute**.

---

## Question 3 — Software Architecture & Architectural Styles (8 Marks)

### 3(a) Define software architecture and name two architectural styles. (2)

**Software architecture:** The set of structures needed to reason about a system, comprising its software elements, the relations among them, and the properties of both.

Examples of architectural styles include:

1. Layered architecture
2. Event-Based architecture

Other acceptable examples from the course are MVC, Blackboard/Repository, and Pipes and Filters.

### 3(b) Explain Model, View, and Controller in MVC. (3)

For a University Course Registration Web App:

- **Model:** Manages domain data, application state, and rules, such as students, courses, enrollment rules, and available seats.
- **View:** Displays information to users, such as the course list, timetable, and registration form.
- **Controller:** Handles user input, such as a Register button click. It updates or manipulates the Model and causes the View to refresh.

**The View and Controller together form the User Interface (UI).**

### 3(c) Recommend an architecture for the AI Study-Assistant & Assignment Analyzer. (3)

**Recommended style: Blackboard / Repository architecture.**

- The five independent engines (`ks1`–`ks5`) act as knowledge sources.
- A central Blackboard/Repository stores shared documents and partial findings.
- Each engine independently reads relevant information from the central store, performs its analysis, and writes its results back.
- The engines do not need to call one another directly.

**Why it is better than Layered architecture here:** A Layered architecture organizes components in a more rigid vertical dependency structure. The Blackboard/Repository style better supports independent engines that work asynchronously and share results through central data.

---

## Question 4 — GoF & Enterprise Application Architecture Patterns (8 Marks)

### 4(a) List the three GoF categories and one example of each. (2)

| Category | Example |
|---|---|
| Creational | Factory Method |
| Structural | Adapter |
| Behavioral | Observer |

Other valid examples include Singleton or Prototype (Creational), Decorator or Composite (Structural), and Strategy, Command, or Template Method (Behavioral).

### 4(b) Compare Single Table Inheritance and Class Table Inheritance. (2)

| Mapping | Description | Advantage | Disadvantage |
|---|---|---|---|
| **Single Table Inheritance** | Stores the whole class hierarchy in one table, often with a type/discriminator column. | No joins are needed to load a subclass; fields can be moved up or down the hierarchy without changing the table structure. | Many columns may be irrelevant or `NULL` for particular subclasses, creating a large table and wasted space. |
| **Class Table Inheritance** | Creates a table for each class, linked by foreign keys. | Avoids irrelevant columns and gives a straightforward mapping between classes and tables. | Loading an object may require joins or multiple queries; changing the hierarchy can require database schema changes. |

### 4(c) Identify the patterns for the two engineering problems. (4)

#### Problem 1: Dynamically add SpellCheck, DarkBorder, and ScrollPane to TextView.

**Answer: Decorator Pattern.**

A Decorator implements the same Component interface as the object it wraps and holds a reference to that wrapped object. Concrete decorators add responsibilities and delegate to the wrapped component. Multiple decorators can be combined at runtime, avoiding a subclass for every feature combination.

#### Problem 2: Integrate ExternalPdfEngine without changing its code.

**Answer: Object Adapter Pattern.**

The Adapter implements the application's expected `DocumentRenderer` interface and holds an `ExternalPdfEngine` object. When the application calls `render()`, the Adapter translates that call into the third-party method `exportBytes(byte[])`. This makes the incompatible interface work with the application without modifying the third-party library.

---

## Question 5 — User Interface Design & Accessibility (8 Marks)

### 5(a) List four UI principles and two interaction modalities. (2)

**Any four UI design principles:**

1. Learnability
2. User familiarity
3. Consistency
4. Minimal surprise
5. Recoverability
6. User guidance
7. User diversity

**Any two interaction modalities:**

1. Question-answer
2. Direct manipulation
3. Menu selection
4. Form fill-in
5. Command language
6. Natural language

### 5(b) Explain why color alone should not communicate status. Give two guidelines. (3)

**Why not color alone:** Users with color blindness, color deficiency, or poor eyesight may not reliably distinguish a status communicated only through color.

**Guidelines:**

1. Avoid relying on red–green combinations. Use differences in brightness and saturation where appropriate.
2. Limit the number of colors and combine color coding with non-color cues, such as text labels, symbols, or icons.

### 5(c) Identify three UI violations and propose fixes. (3)

| Problem | Violated principle/guideline | Suggested fix |
|---|---|---|
| 35 ungrouped fields with cryptic codes such as `BK_STAT_CD` and `MBR_TYP` | User familiarity and Learnability | Use clear labels such as “Book Status” and “Member Type”; group related fields into meaningful sections. |
| Delete immediately removes a book with no confirmation or undo | Recoverability and Minimal surprise | Show a confirmation dialog and provide Undo or a soft-delete recovery option. |
| Overdue status is shown only by a tiny green/red dot | User diversity and accessible color presentation | Add a clear text label or icon, such as “OVERDUE”, and do not rely on color alone. |

---

## Quick Revision: Important Formulas and Facts

### OO Metrics

- **WMC (McCabe version):** Sum of the cyclomatic complexity of all methods; for each method in this assessment, complexity = number of decision conditions + 1.
- **CBO:** Number of other classes used by a class (course convention excludes inheritance relationships).
- **RFC:** `M + R`, where `M` is the number of local methods and `R` is the number of distinct methods called (using the course's counting convention).
- **LCOM2:** `1 - (Σ maᵢ / (m × a))`
- **LCOM3:** `(m - (Σ maᵢ / a)) / (m - 1)`

### Cohesion order

From weakest to strongest:

**Coincidental → Logical → Temporal → Procedural → Communicational → Sequential → Functional**

### Architectural styles

- Layered
- Event-Based
- MVC
- Blackboard/Repository
- Pipes and Filters

### GoF categories

- **Creational:** object creation
- **Structural:** object/class composition
- **Behavioral:** object interaction and responsibility

### Important pattern matches

- Add features dynamically without subclass explosion → **Decorator**
- Convert an incompatible interface → **Adapter**
- Independent analyzers share a central data store → **Blackboard/Repository**
- Separate domain data, display, and input handling → **MVC**

---

## Exam Preparation Checklist

- [ ] Review abstraction, encapsulation, information hiding, and design rationale.
- [ ] Memorize the cohesion order.
- [ ] Practice WMC, CBO, RFC, LCOM2, and LCOM3.
- [ ] Compare Layered, MVC, and Blackboard/Repository architectures.
- [ ] Memorize GoF categories and recognize Decorator and Adapter scenarios.
- [ ] Review inheritance mapping strategies.
- [ ] Memorize UI principles, interaction modalities, and accessibility guidelines.

**Study note:** These answers follow the terminology and model-answer conventions in the supplied Software Design practice assessment. For exam preparation, use the counting conventions stated in the question/course material.
