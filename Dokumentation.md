# Systemdokumentation

Willkommen im Dokumentationsbereich von **PrescriptCheck**!  
Hier findest du alle relevanten technischen, organisatorischen und sicherheitsbezogenen Informationen rund um das System, seine Architektur, Abläufe und Integrationen.

---

## Inhaltsverzeichnis

1. [Systemarchitektur](#systemarchitektur)
2. [Datenstruktur & Datenflüsse](#datenstruktur--datenflüsse)
3. [Sicherheitskonzept](#sicherheitskonzept)
4. [Berechtigungen & Rollenmodell](#berechtigungen--rollenmodell)
5. [Schnittstellen & Integrationen](#schnittstellen--integrationen)
6. [Deployment & Betrieb](#deployment--betrieb)
7. [Datenschutz & Compliance](#datenschutz--compliance)
8. [Fehlerbehebung & Support](#fehlerbehebung--support)

---

## 1. Systemarchitektur

PrescriptCheck basiert auf einer modularen, skalierbaren Cloud-Architektur:

- **Frontend:** ReactJS, responsiv und mobile-ready
- **Backend:** Node.js/Express, RESTful APIs
- **Datenbank:** MongoDB Atlas (Cloud)
- **Sicherheit:** JWT/OAuth2, Zwei-Faktor-Authentifizierung, Audit-Logs, Gerätebindung
- **CI/CD:** Automatisiertes Deployment und Testing

### **Architekturdiagramm**  
*(Grafik hier einfügen oder verlinken)*

---

## 2. Datenstruktur & Datenflüsse

- **Kernobjekte:** Benutzer, Rezepte, Validierungstoken, Lizenzen, Audit-Logs
- **Datenflüsse:**  
  1. Erstellung und Speicherung eines neuen Rezepts  
  2. Generierung und Prüfung des Validierungs-Tokens  
  3. Statusänderungen (ausgestellt, eingelöst, gesperrt, abgelaufen)
  4. Protokollierung und Historie für jeden Vorgang

---

## 3. Sicherheitskonzept

PrescriptCheck setzt auf ein mehrstufiges Sicherheitskonzept:

- Fälschungssichere Formulare (Barcodes, Wasserzeichen, digitale Signatur)
- Gerätebindung & rollenbasierte Zugriffskontrolle (RBAC/ABAC)
- Audit-Trail, Compliance-Monitoring, automatisierte Warn- und Sperrmechanismen
- Konfigurierbare Sicherheitsstufen (bis „Gott-Modus“)
- DSGVO-, NIS2- und ISO-Konformität

---

## 4. Berechtigungen & Rollenmodell

Ein granular abgestuftes Rollenmodell (Administrator, Manager, Betreiber, User, Auditor, Supervisor, Controller) steuert Zugriffsrechte, Freigabeprozesse und die Sichtbarkeit sensibler Daten.  
Details siehe [Benutzerrollen](Benutzerrollen).

---

## 5. Schnittstellen & Integrationen

- **Externe APIs:**  
  - Zahlungsanbieter (Stripe, PayPal, Klarna)
  - Tiramizoo (Lieferdienst)
  - Schnittstellen zu Apothekensystemen und Ärztekammern
- **Interne Module:**  
  - QR/Barcode-Generator, Signaturdienst, Benachrichtigungen, Audit-Export

---

## 6. Deployment & Betrieb

- **Betrieb:** Linux-Server (Cloud/On-Prem), Docker/PM2-gestütztes Deployment
- **Monitoring:** Echtzeit-Dashboard, Health Checks, automatisierte Backups
- **Wartung:** Updates per CI/CD, rollenbasierte Zugriffssteuerung für Admin- und Supportteams

---

## 7. Datenschutz & Compliance

PrescriptCheck erfüllt alle Anforderungen an moderne MedTech-Software:

- Speicherung nur in europäischen, zertifizierten Rechenzentren
- Datenverschlüsselung bei Übertragung und im Ruhezustand
- Protokollierung aller Zugriffe und Änderungen
- Möglichkeit zur Datenlöschung, -portabilität und Auskunft gemäß DSGVO
- Dokumentation für Audit- und Behördenanfragen

---

## 8. Fehlerbehebung & Support

- Ausführliche Log-Dateien und Self-Service-FAQ im System
- Support per E-Mail und Ticketsystem (24/7-Option für Notfälle)
- Automatisierte Diagnose für gängige Fehlerquellen

---

> **Hinweis:**  
> Diese Dokumentation wird kontinuierlich erweitert und an neue Systemstände angepasst.  
> Für Entwickler, Integratoren oder externe Auditoren stehen weiterführende technische Dokumente auf Anfrage bereit.

---

*Letzte Aktualisierung: Mai 2025 – PrescriptCheck Team (AT Medical GmbH)*