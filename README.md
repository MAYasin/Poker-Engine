# 🃏 Poker Engine

A robust, extensible Java-based poker engine designed with **Clean Architecture** and the **Strategy Pattern**. This project serves as a demonstration of modern Java 22 features, comprehensive unit testing, and decoupled object-oriented design.

---

## 🚀 Key Features

* **Pluggable Game Variants**: Easily implement new rules (Texas Hold'em, Omaha) by extending the `variants` package.
* **Strategy-Based Shuffling**: Swap between different shuffling algorithms (Fisher-Yates, Cryptographic Secure, etc.) at runtime.
* **Modern Java Stack**: Leverages Java 22, including sophisticated use of Records or Pattern Matching where applicable.
* **Zero Boilerplate**: Full **Lombok** integration for clean, readable Data objects.
* **Bulletproof Logic**: High test coverage using **JUnit 5** and **Mockito** to ensure hand evaluation and deck integrity.

---

## 🏗 System Architecture

The project follows a modular structure to ensure that game rules are decoupled from the core deck mechanics.

### Package Breakdown

* `org.poker.deck`: The core domain entities (Card, Suit, Rank, Deck).
* `org.poker.shuffler`: Implementation of the **Strategy Pattern** for card randomization.
* `org.poker.variants`: Game-specific logic (e.g., Five Card Draw hand evaluation).
* `org.poker.utils`: Shared helper methods and constants.

---

## 🛠 Installation & Usage

### Prerequisites

* **JDK 22** or higher
* **Maven 3.6+**

### Quick Start

Clone the repository and run the application immediately using the provided shell script:

```bash
git clone https://github.com/MAYasin/Poker-Engine.git
cd Poker-Engine
chmod +x run.sh
./run.sh
```

### Manual Build

If you prefer using Maven directly:

| Task | Command |
| --- | --- |
| **Compile** | `mvn clean compile` |
| **Run Tests** | `mvn test` |
| **Execute** | `mvn exec:java -Dexec.mainClass="org.poker.Main"` |

---

## 🧪 Testing

We use a TDD-friendly approach. To generate a test report:

```bash
mvn test

```

The suite includes:

* **Unit Tests**: Validating card distribution and shuffling randomness.
* **Mocking**: Using Mockito to isolate game logic from the deck state.

---

## 🤝 Contributing

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📚 Resources & Credits

* **Logic Reference**: Based on the [Standard Deck of Cards](https://www.thoughtco.com/standard-deck-of-cards-3126599) rules.
* **Inspiration**: [dwdyer/poker](https://github.com/dwdyer/poker) project.
