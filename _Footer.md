# Multi-Player Jeopardy Game
## Group Members

Tyreece

Eamon Cornilliac

Israel De La Mothe – 816037345 — izDeLaMo

This project is a Java‑based Multi‑Player Jeopardy Game developed he game supports 1–4 players, loads quiz data from CSV/JSON/XML files, manages turn‑based gameplay, generates summary reports, and produces a full Process Mining event log capturing every interaction.

The system emphasizes Object-Oriented Design, SOLID principles, design patterns, JUnit testing and Maven structure.

# Design Documentation
## Design Patterns Used

1. Factory Method Pattern — File Parsing

The Factory Method pattern is used to select the correct parser at runtime.

Classes:

QuestionParserFactory

CsvParser

JsonParser

XmlParser

How it works:
The factory inspects the file extension and returns the appropriate parser instance.

Justification:

Extensible (e.g., add ExcelParser without modifying client code)

Clean separation of concerns

Follows OCP (Open/Closed Principle)

2. Strategy Pattern
3. Observer Pattern

## Application of SOLID Principles

# Class Diagram

# Implementation Details

# Test Summary

# Demo Video

# Reflection Video 