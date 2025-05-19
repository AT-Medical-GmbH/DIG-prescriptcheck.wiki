# Benutzerrollen in PrescriptCheck

PrescriptCheck nutzt ein differenziertes Rollen- und Rechtekonzept, um maximale Sicherheit, Transparenz und Flexibilität für alle Akteure im System zu gewährleisten. Jede Rolle besitzt klar definierte Befugnisse und Verantwortlichkeiten.

---

## Übersicht der Rollen

| Rolle          | Beschreibung                                            | Hauptbefugnisse                          |
|----------------|--------------------------------------------------------|------------------------------------------|
| **Administrator** | Systemweite Steuerung und Verwaltung                  | Vollzugriff („Gott-Modus“), Benutzer- und Rechteverwaltung, Notfallzugriffe |
| **Manager**       | Leitungsebene in Praxis/Apotheke, Mandantensteuerung  | Anlage und Verwaltung von Usern, Lizenzen und Rollen innerhalb der eigenen Einrichtung |
| **Betreiber**     | Inhaber einer Lizenz (Arzt, Apotheker, MVZ)           | Einrichtungskonfiguration, Rezeptverwaltung, Usermanagement im eigenen Kontext |
| **User**          | Mitarbeitende/r in Praxis oder Apotheke               | Nutzung der Kernfunktionen gemäß zugewiesener Rechte, z.B. Rezepteinlösung, Dokumentation |
| **Auditor**       | Externer oder interner Prüfer                         | Lesezugriff auf Audit-Logs der Sicherheitsstufe 3 |
| **Supervisor**    | Kontrollinstanz mit erweiterter Leseberechtigung      | Lesezugriff auf Audit-Logs der Sicherheitsstufe 2 |
| **Controller**    | Basiskontrolle und Monitoring                         | Lesezugriff auf Audit-Logs der Sicherheitsstufe 1 |

---

## Details zu den Rollen

### **Administrator**
- Einziges Konto mit uneingeschränktem Vollzugriff (Gott-Modus)
- Kann sämtliche Benutzer, Rechte, Logs und Systemfunktionen einsehen, steuern und zurücksetzen
- Nicht löschbar, Zugang über verschiedene Wege wiederherstellbar

### **Manager**
- Leitung in Praxis, MVZ oder Apotheke
- Kann Nutzer innerhalb der eigenen Organisation anlegen, löschen, Rechte vergeben
- Verwaltung von Lizenzen und Bestellung von Rezeptformularen

### **Betreiber**
- Inhaber einer Systemlizenz (z. B. Praxisinhaber, Apothekenleitung)
- Eigenständige Verwaltung der zugehörigen Einrichtung und Benutzerstruktur
- Überblick über alle ausgestellten, eingelösten und archivierten Rezepte

### **User**
- Typische Mitarbeitende (MFA, PTA, Filialapotheker)
- Nutzung der relevanten Module, eingeschränkte Sicht auf Daten gemäß Rechtevergabe
- Zugang zu Rezeptprüfung, Dokumentation und Support

### **Auditor**
- Externer oder interner Prüfer (z. B. im Rahmen von Audits oder Behördenanfragen)
- Lesender Zugriff auf Protokolle und Logs mit sensiblen, aber anonymisierten Daten
- Kein Eingriffs- oder Änderungsrecht

### **Supervisor**
- Kontrolle und Monitoring auf Ebene der Abteilung/Einrichtung
- Lesender Zugriff auf Protokolle mittlerer Sicherheitsstufen

### **Controller**
- Einfache Überwachung und Monitoring von Basisdaten und Logs
- Ideal für Compliance-Checks und grundlegendes Monitoring

---

## Rechteverwaltung und Sicherheitsstufen

Das System nutzt ein abgestuftes Berechtigungskonzept (Sicherheitsstufe 0–3), das Zugriffe auf besonders sensible Bereiche nur unter strengen Bedingungen (z. B. Vier-Augen-Prinzip, gegensignierte Zugriffe, temporäre Freigabefenster) ermöglicht.

Weitere Informationen zu Sicherheitsstufen und Rechtekonzept finden sich in der [Systemdokumentation](Dokumentation).

---

*Für individuelle Rechteanpassungen, Multi-Rollen oder neue Rollen kannst du dich an den Systemadministrator oder das Support-Team wenden.*