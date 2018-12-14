Die Datenspeicherung erfolgt über SQLite.
Es wird eine lokale Datenbank auf dem Applikationsverzeichnis erstellt, auf welcher die Daten für die verschiedenen Konten gespeichert werden.
Die Applikation und die Datenbank stehen in ständiger Verbindung, alle Transaktionen seitens des Programmes werden auf die Datenbank synchronisiert.

---

Die Datenbank beinhaltet zwei Tabellen:
1. Accounts
1.1 Spalten:
ID
Name
Number
Balance
IsDeleted
Type

2. NumberRange
2.1 Spalten:
NextNumber
Type

