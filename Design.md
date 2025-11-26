## Design Patterns Used

### Factory Method Pattern - File Parsing

Used to load game data from CSV, JSON, and XML formats. The `QuestionParserFactory` decides which parser to instantiate at runtime based on file extension.

Justification: Allows extensibility (e.g., adding Excel File parser) without modifying client code.

Observer Method Pattern -
Strategy Method Pattern - 
