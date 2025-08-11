Eine IBAN (International Bank Account Number) wird nach einem festgelegten internationalen Standard (ISO 13616) validiert.
Die Prüfung läuft in der Regel in vier Schritten:

1. Formale Länge prüfen
Jede IBAN hat je nach Land eine feste Länge (z. B. Deutschland immer 22 Zeichen, Schweiz 21 Zeichen, Niederlande 18 Zeichen).

Sie darf nur Großbuchstaben A–Z und Ziffern 0–9 enthalten.

Keine Leerzeichen oder Sonderzeichen (für Anzeige dürfen Leerzeichen eingefügt werden, aber zur Prüfung entfernt man sie).

2. Umstellung der Zeichenreihenfolge
Die ersten vier Zeichen (Ländercode + Prüfziffer) werden ans Ende verschoben.
Beispiel:

DE44 1234 1234 1234 1234 00
→ 123412341234123400DE44

3. Buchstaben in Zahlen umwandeln
A = 10, B = 11, …, Z = 35.
Beispiel: „DE“ → „13 14“.
Die Zeichenkette wird so zu einer reinen Ziffernfolge.

4. Modulo-97-Prüfung
Die entstandene lange Zahl wird als Integer interpretiert und durch 97 geteilt.

Ergebnis gültig, wenn Rest = 1.

💡 Beispiel-Validierung für DE44 1234 1234 1234 1234 00

Länge für DE = 22 → korrekt.

Umstellen: 123412341234123400DE44.

Buchstaben umwandeln: 123412341234123400131444.

Modulo 97: Rest = 1 → gültige IBAN.