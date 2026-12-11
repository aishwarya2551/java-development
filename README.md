# Library Management System

A Java 17 in-memory library management example demonstrating OOP, SOLID principles, Java collections, logging, and design patterns. It uses no database or external service.

## Features

- Add, update, remove, search, and list books by title, author, or ISBN.
- Register patrons, update contact details, and view borrowing history.
- Check out and return books while tracking availability and dated records.
- Reserve checked-out titles in FIFO order and create an in-app notice when returned.
- Recommend unread books using author affinity from borrowing history.
- Log important operations with SLF4J and Logback.

## Requirements and run

Requires JDK 17+ and Maven 3.8+.

```bash
mvn clean package
mvn exec:java -Dexec.mainClass=edu.library.Main
```

Alternatively, import the Maven project into an IDE and run `edu.library.Main`.

## Example

```java
LibraryManagementSystem system = new LibraryManagementSystem();
system.library().addPatron(new Patron("P-1", "Sam", "sam@example.com"));
system.library().addBook(new Book("Dune", "Frank Herbert", "9780441013593", 1965));
system.library().checkout("9780441013593", "P-1");
```

`LibraryService` is the use-case API. Invalid IDs, duplicate IDs or ISBNs, invalid values, and illegal checkout/return operations produce clear exceptions. Reserve using `system.library().reserve(isbn, patronId)`; retrieve a ready notice with `system.reservations().takeNotice(patronId)`.

## Design and class diagram

```mermaid
classDiagram
    class CatalogItem { <<abstract>>; -String isbn; -String title }
    class Book { -String author; -int publicationYear }
    class Patron { -String id; -String name; -String email; -List~BorrowingRecord~ borrowingHistory }
    class BorrowingRecord { <<record>>; +String isbn; +LocalDate checkoutDate; +LocalDate returnDate }
    class LibraryService
    class BookRepository
    class PatronRepository
    class NotificationService
    class LibraryEventListener { <<interface>> }
    class ReservationService
    class RecommendationStrategy { <<interface>> }
    class SameAuthorRecommendationStrategy
    CatalogItem <|-- Book
    Patron "1" *-- "0..*" BorrowingRecord : history
    LibraryService --> BookRepository
    LibraryService --> PatronRepository
    LibraryService --> NotificationService
    LibraryService --> RecommendationStrategy
    NotificationService --> LibraryEventListener : notifies
    LibraryEventListener <|.. ReservationService
    RecommendationStrategy <|.. SameAuthorRecommendationStrategy
```

## OOP, SOLID, and patterns

- **Encapsulation:** private model fields and validated update methods; patron history is exposed as an unmodifiable view.
- **Abstraction and inheritance:** abstract `CatalogItem` defines shared catalogue identity; `Book` specializes it.
- **Polymorphism:** `LibraryService` uses the `RecommendationStrategy` interface.
- **Single Responsibility:** repositories store/search; services coordinate use cases; notification and recommendation components own their policies.
- **Open/Closed and Dependency Inversion:** new recommendation algorithms implement an interface without changing checkout logic.
- **Observer:** `NotificationService` publishes availability events to listeners; `ReservationService` notifies the next patron in a FIFO queue.
- **Strategy:** `SameAuthorRecommendationStrategy` ranks unread books by authors the patron has borrowed; alternative algorithms can be injected.

## Project structure

`src/main/java/edu/library/` contains the composition root and runnable example, plus `model/`, `repository/`, `service/`, `notification/`, `recommendation/`, and `exception/` packages. Console logging is configured in `src/main/resources/logback.xml`.

## Scope and assumptions

The sample tracks one physical copy per ISBN, uses local dates, and stores data only in memory for the process lifetime. Reservations are FIFO per ISBN and a ready notice is made available to the next patron. It does not model due dates, fines, multiple copies, branches/transfers, email or SMS delivery, persistence, or authentication.
