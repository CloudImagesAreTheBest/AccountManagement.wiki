Die Datenspeicherung erfolgt über SQLite.
Es wird eine lokale Datenbank auf dem Applikationsverzeichnis erstellt, auf welcher die Daten für die verschiedenen Konten gespeichert werden.
Die Applikation und die Datenbank stehen in ständiger Verbindung, alle Transaktionen seitens des Programmes werden auf die Datenbank synchronisiert.

---

Die Datenbank beinhaltet zwei Tabellen:
Accounts
Spalten:
ID
Name
Number
Balance
IsDeleted
Type

NumberRange
Spalten:
NextNumber
Type