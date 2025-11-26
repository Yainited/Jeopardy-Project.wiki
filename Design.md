## Design Patterns Used

### Factory Method Pattern - File Parsing

Used to load game data from CSV, JSON, and XML formats. 

Factory Class (QuestionParserFactory) - responsible for deciding which parser to create based on the file extension and returns a QuestionParser implementation 

Parser Interface (QuestionParser) - defines the common parsing method used by all concrete parsers

Concrete Parsers - different implementations of the QuestionParser interface
-CSVQuestionParser – handles .csv Jeopardy data files

-JSONQuestionParser – handles .json Jeopardy data files

-XMLQuestionParser – handles .xml Jeopardy data files

**Justification**: 
* Allows extensibility (e.g., adding Excel File parser) without modifying client code.
* Promotes loose coupling between the game engine and data format implementations.
* Remove large if/switch blocks and keeps parsing logic encapsulated

### Observer Method Pattern -

Used to capture and react to gameplay events using a subject/observer structure.

**Subject (EventManager)** - stores a list of observers(GameObservers) and notifies all observers with a game event occurs

**Observer Interface (GameObserver)** - interface the defines the update method

**Concrete Observer (GameLogger)** - receives game events and store them and generates a full event log at end of the game

**Justification**: 

### Strategy Method Pattern - 
