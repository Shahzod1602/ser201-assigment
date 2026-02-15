# Library Management System - UML Design Report

## 1. System Overview

The **Library Management System (LMS)** is a software system designed to automate and streamline the operations of a library. It manages the complete lifecycle of library resources — from cataloging books and registering members to tracking borrowing, returns, reservations, fines, and notifications.

The system serves multiple user types: **Members** who search and borrow books, **Librarians** who manage daily operations, **Administrators** who oversee the entire system, and **Automated System processes** that handle scheduled tasks like overdue notifications.

### Key Functional Areas:
- Book catalog management (add, remove, search, update)
- Member registration and account management
- Book borrowing and returning with due-date tracking
- Reservation system for unavailable books
- Fine calculation and payment processing
- Automated overdue notifications and report generation

---

## 2. Use Case Diagram

### 2.1 Actors Identified

| Actor | Description |
|-------|-------------|
| **Member** | A registered library user who searches, borrows, returns, and reserves books. Can view borrowing history and pay fines. |
| **Librarian** | Library staff responsible for managing books, processing borrows/returns, and assisting members. |
| **Admin** | System administrator with full access to user management, report generation, and system configuration. |
| **System (Automated)** | Represents automated processes such as sending overdue notifications and generating scheduled reports. |

### 2.2 Use Cases Identified

| # | Use Case | Primary Actor(s) |
|---|----------|-------------------|
| UC1 | Search Books | Member, Librarian |
| UC2 | Borrow Book | Member, Librarian |
| UC3 | Return Book | Member, Librarian |
| UC4 | Reserve Book | Member |
| UC5 | View Borrowing History | Member |
| UC6 | Register Account | Member |
| UC7 | Add New Book | Librarian |
| UC8 | Remove Book | Librarian |
| UC9 | Manage Members | Librarian, Admin |
| UC10 | Generate Reports | Admin, System |
| UC11 | Process Fine Payment | Member, Librarian |
| UC12 | Send Overdue Notification | System |
| UC13 | Catalog Management | Librarian, Admin |
| UC14 | Manage User Accounts | Admin |

### 2.3 Relationships Between Use Cases

- **<<include>>**: "Borrow Book" includes "Search Books" — a member must search before borrowing.
- **<<include>>**: "Reserve Book" includes "Search Books" — a member must find the book first.
- **<<extend>>**: "Return Book" may extend to "Process Fine Payment" — if the book is overdue.
- **<<extend>>**: "Send Overdue Notification" extends "Return Book" — triggered when return is late.

### 2.4 Diagram Description

The Use Case Diagram provides a high-level view of the system's functionality and shows which actors interact with which features. It captures **what** the system does from the user's perspective without detailing **how** it does it. This diagram is essential during the requirements gathering phase to ensure all stakeholders agree on system functionality.

---

## 3. Class Diagram

### 3.1 Key Classes and Attributes

#### User (Abstract Class)
- **Attributes**: userId, name, email, phone, address
- **Methods**: login(), logout(), updateProfile()
- **Role**: Base class for all system users; provides common authentication and profile features.

#### Member (inherits from User)
- **Attributes**: memberId, membershipDate, membershipType, maxBooksAllowed, currentBorrowedCount
- **Methods**: searchBook(), borrowBook(), returnBook(), reserveBook(), viewHistory(), payFine()
- **Role**: Represents library members who can borrow and return books.

#### Librarian (inherits from User)
- **Attributes**: employeeId, department, hireDate
- **Methods**: addBook(), removeBook(), manageMembers(), processReturn(), processBorrow()
- **Role**: Represents library staff who manage books and assist members.

#### Admin (inherits from User)
- **Attributes**: adminLevel
- **Methods**: manageUsers(), generateReport(), configureSystem(), viewStatistics()
- **Role**: System administrator with full control.

#### Book
- **Attributes**: bookId, ISBN, title, author, publisher, publicationYear, genre, totalCopies, availableCopies
- **Methods**: getDetails(), isAvailable(), updateCopies()
- **Role**: Represents a physical book in the library catalog.

#### BorrowRecord
- **Attributes**: recordId, borrowDate, dueDate, returnDate, status
- **Methods**: calculateFine(), extendDueDate(), markReturned(), isOverdue()
- **Role**: Tracks each borrowing transaction between a member and a book.

#### Reservation
- **Attributes**: reservationId, reservationDate, expiryDate, status
- **Methods**: cancel(), notify(), isExpired()
- **Role**: Tracks book reservations when a book is unavailable.

#### Fine
- **Attributes**: fineId, amount, reason, dateIssued, isPaid
- **Methods**: processPayment(), waiveFine()
- **Role**: Represents fines charged for overdue returns.

#### Library
- **Attributes**: libraryId, name, location
- **Methods**: getBookCatalog(), searchBooks(), getTotalMembers()
- **Role**: Represents the library itself and its catalog.

#### Notification
- **Attributes**: notificationId, message, dateSent, type, isRead
- **Methods**: send(), markRead()
- **Role**: Handles automated messages sent to members.

### 3.2 Relationships Between Classes

| Relationship | Type | Description |
|-------------|------|-------------|
| User → Member | **Inheritance** | Member inherits common attributes from User |
| User → Librarian | **Inheritance** | Librarian inherits common attributes from User |
| User → Admin | **Inheritance** | Admin inherits common attributes from User |
| Library → Book | **Composition** (1 to many) | A library contains many books; books cannot exist without the library |
| Member → BorrowRecord | **Association** (1 to many) | A member has many borrow records |
| Book → BorrowRecord | **Association** (1 to many) | A book is referenced in many borrow records |
| Member → Reservation | **Association** (1 to many) | A member can make many reservations |
| Book → Reservation | **Association** (1 to many) | A book can have many reservations |
| BorrowRecord → Fine | **Association** (1 to 0..1) | A borrow record may generate a fine |
| Member → Notification | **Association** (1 to many) | A member receives many notifications |
| Member → Fine | **Association** (1 to many) | A member may owe multiple fines |

### 3.3 Diagram Description

The Class Diagram models the **static structure** of the system. It defines the entities (classes), their attributes and methods, and the relationships between them. This diagram is the blueprint for database design and object-oriented implementation. It answers the question: "What data does the system manage, and how are entities related?"

---

## 4. Sequence Diagrams

### 4.1 Book Borrowing Process

This sequence diagram models the complete flow when a member borrows a book:

1. **Authentication**: Member logs into the system; credentials are validated against the database.
2. **Search**: Member searches for a book; the system queries the catalog and returns matching results.
3. **Availability Check**: System checks if the selected book has available copies.
4. **Borrow Validation**:
   - Checks if the member is within their borrowing limit.
   - Checks for outstanding (unpaid) fines.
5. **Record Creation**: A new BorrowRecord is created with borrow date and due date (2 weeks).
6. **Availability Update**: The book's available copies count is decremented.
7. **Confirmation**: Member receives borrowing confirmation with the due date.
8. **Alternative Flow**: If the book is unavailable, the member can place a reservation.

### 4.2 Book Return Process

This sequence diagram models the complete flow when a member returns a book:

1. **Scan**: Librarian scans the returned book; the system finds the active borrow record.
2. **Overdue Check**: The system checks if the book is overdue.
   - If overdue, a fine is calculated (e.g., $0.50/day) and recorded.
3. **Return Processing**: The borrow record is marked as returned.
4. **Availability Update**: The book's available copies count is incremented.
5. **Reservation Check**: The system checks if anyone has reserved this book.
   - If yes, a notification is sent to the next person in the reservation queue.
6. **Confirmation**: The librarian provides a return receipt to the member.

### 4.3 Key Interactions

| Interaction | From | To | Purpose |
|-------------|------|----|---------|
| login() | Member | System | Authentication |
| searchBook() | System | Book Catalog | Find matching books |
| checkAvailability() | System | Book Catalog | Verify copies available |
| checkBorrowLimit() | System | Member Account | Ensure member can borrow more |
| createBorrowRecord() | System | Borrow Record | Log the transaction |
| updateAvailability() | System | Book Catalog | Decrement available copies |
| calculateFine() | System | Fine Calculator | Compute overdue charges |
| sendNotification() | System | Notification Service | Alert reserved members |

---

## 5. Comparison: Use Case Diagram vs. Class Diagram

| Aspect | Use Case Diagram | Class Diagram |
|--------|-----------------|---------------|
| **Purpose** | Shows system functionality from the user's perspective | Shows the system's internal data structure |
| **Focus** | What the system **does** (behavior) | What the system **is** (structure) |
| **Elements** | Actors, use cases, relationships | Classes, attributes, methods, relationships |
| **Audience** | Stakeholders, clients, business analysts | Developers, database designers, architects |
| **Phase** | Requirements analysis (early phase) | System design (detailed phase) |
| **Abstraction** | High-level, non-technical | Detailed, technical |
| **Relationships** | Include, extend, generalization | Association, inheritance, composition, aggregation |

### When to Use Each:
- **Use Case Diagram**: During initial requirements gathering to define scope and agree on features with stakeholders. It answers: "What should the system do?"
- **Class Diagram**: During detailed design to plan the implementation. It answers: "How should the system be structured?"

### How They Complement Each Other:
- Use Cases identify the **actions** → Class Diagrams identify the **entities** needed to support those actions.
- Each use case typically maps to one or more methods in the class diagram.
- For example, the "Borrow Book" use case maps to `Member.borrowBook()`, `Librarian.processBorrow()`, and the creation of a `BorrowRecord` object.

---

## 6. UML Tool Experience

### Recommended Tool: draw.io (diagrams.net)

**Why draw.io?**
- Free and web-based (no installation required)
- Supports all UML diagram types
- Drag-and-drop interface for easy creation
- Export to PNG, SVG, PDF for submission
- Real-time collaboration for group work
- Offline mode available

### Alternative: PlantUML
- Text-based UML tool (code → diagram)
- Ideal for version control and reproducibility
- All diagrams in this project are provided in PlantUML format
- Can be rendered at [plantuml.com](http://www.plantuml.com/plantuml/uml/) or via VS Code extensions

### How to Render the PlantUML Diagrams:
1. Go to http://www.plantuml.com/plantuml/uml/
2. Paste the contents of each `.puml` file
3. Click "Submit" to generate the diagram
4. Right-click the image → "Save As" to download

---

## 7. How UML Contributes to Software Development

### Communication
- UML provides a **universal visual language** that bridges the gap between technical and non-technical stakeholders.
- Developers, clients, and managers can all understand use case diagrams without programming knowledge.

### Early Flaw Detection
- Modeling the system before coding reveals **missing requirements**, **ambiguous interactions**, and **redundant features**.
- For example, creating the sequence diagram for borrowing revealed the need for:
  - Fine checking before allowing new borrows
  - Reservation notifications when books are returned
  - Borrow limit enforcement

### Design Blueprint
- Class diagrams serve as a direct blueprint for **database schema** design and **object-oriented code** structure.
- Sequence diagrams guide the implementation of **API endpoints** and **service interactions**.

---

## 8. Conclusion

This project demonstrates how UML diagrams work together to model a Library Management System from multiple perspectives:
- **Use Case Diagram**: Captures the functional requirements and actor interactions.
- **Class Diagram**: Defines the data model and entity relationships.
- **Sequence Diagrams**: Show the dynamic behavior and message flow for key processes.

Together, these diagrams provide a complete picture of the system that can guide implementation, facilitate team communication, and serve as documentation throughout the software development lifecycle.
