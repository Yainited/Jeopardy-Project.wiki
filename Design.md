## Design Patterns Used

### Factory Method Pattern - File Parsing

Used to load game data from CSV, JSON, and XML formats. 

**Factory Class (QuestionParserFactory) **- responsible for deciding which parser to create based on the file extension and returns a QuestionParser implementation 

**Parser Interface (QuestionParser)** - defines the common parsing method used by all concrete parsers

**Concrete Parsers (CSVQuestionParser, JSONQuestionParser, XMLQuestionParser)** - different implementations of the QuestionParser interface 

**Justification**: 
* Allows extensibility (e.g. adding Excel File parser) without modifying client code.
* Promotes loose coupling between the game engine and data format implementations.
* Remove large if/switch blocks and keeps parsing logic encapsulated

### Observer Method Pattern - Event Logging

Used to capture and react to gameplay events using a subject/observer structure.

**Subject (EventManager)** - stores a list of observers(GameObservers) and notifies all observers with a game event occurs

**Observer Interface (GameObserver)** - interface the defines the update method

**Concrete Observer (GameLogger)** - receives game events and store them and generates a full event log at end of the game

**Justification**: 
* Allows the system to log, analyze or visualize events without modifying the game engine.

* Additional observers can be added easily.

* Clean separation between gameplay and game data.

### Strategy Method Pattern - Report Generation

Used to generate different types of game summary reports using interchangeable strategies.

**Strategy Interface (ReportStrategy)** - defines the method generateReport that all report strategies must implement.

**Context (ReportContext)** - stores the currently selected reporting strategy and delegates the report generation to it.

**Concrete Strategies (CSVReportStrategy, JSONReportStrategy, TextReportStrategy)** - different implementations of ReportStrategy interface

 ** Justification**:
* Allows multiple report formats without modifying gameplay logic

* Strategies can be swapped at runtime

* Makes the system easy to extend with new report types
