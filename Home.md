# Accounting Service

## Funktionsbeschreibung

Dieser Service ist für die interne Finanzbuchhaltung zuständig. Dafür bietet er folgende Funktionen an:
- Rechnungen und Mahnungen (ein und ausgehende)
  - erstellen
  - begleichen / buchen
  - stornieren
- Bilanz über beliebigen Zeitraum ausgeben

*Weiterführende Gedanken:*
- Mahnungen sind immer einer Rechnung zugewiesen
- Es können sowohl externe Rechnungen von anderen Firmen an uns, als auch von uns an eigene Kunden hinterlegt werden.
- Rechnungen können **nicht** bearbeitet werden, müssen also immer storniert werden bei einem Fehler.  

## Schnittstellen

Befindet sich in der Subdomäne *Zahlungsverkehr* und kommuniziert mit der Subdomäne *Business-Logik*.

Rechnungen werden über den Bounded Context "Payment" gebucht (Push-Prinzip).

**#TODO: Welche Schnittstellen sollen beschrieben werden??**
- zwischen den Services
- zu Nutzergruppen (Kunde, Mitarbeiter, Admin, ...)
- REST Schnittstelle?

## #TODO: Datenmodell