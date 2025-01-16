Dokumentation der Applikation
Beschreibung
Diese Applikation ist ein digitales Ticketing-System für den Zoo Zürich. Besucher können Tickets kaufen und personalisierte Tickets mit QR-Codes generieren. Das Backend speichert die Ticketdaten, und ein QR-Code führt zu einer öffentlichen URL, die die Ticketinformationen anzeigt.

Struktur der Applikation
Die Applikation besteht aus zwei Hauptkomponenten:

Frontend: Erstellt mit React, zeigt das Benutzerinterface an und generiert QR-Codes.
Backend: Erstellt mit Node.js und Express, speichert und verwaltet Ticketinformationen.
Frontend
Das Frontend befindet sich in React und enthält mehrere Seiten und Komponenten:

TicketPage.jsx
Funktion:
Ermöglicht es dem Benutzer, persönliche Daten (Name, Adresse, Alter) einzugeben, ein Ticket zu kaufen und einen QR-Code für das Ticket zu generieren.
Sendet die eingegebenen Daten an das Backend, um sie zu speichern.
Wichtige Funktionen:
generateTicket:
Generiert ein Ticket mit einer zufälligen Ticket-ID.
Sendet die Ticketdaten an das Backend.
Erstellt eine URL für den QR-Code.
QRCodeCanvas: Generiert einen QR-Code basierend auf der Ticket-URL.
WelcomePage.jsx
Funktion:
Startseite der Anwendung mit einer Begrüßung und Links zu anderen Seiten (z. B. "Über uns" und "Tiere").
Der Footer enthält Navigationslinks zu "Home" und "Ticket".
Footer:
Verwendet Flexbox für die Anordnung von Links (responsive Design).
Dynamische Klassen wie .active, um den aktuellen Link hervorzuheben.
CSS
Footer-Icons:
Die Elemente "Home" und "Ticket" sind mit Flexbox zentriert und verteilt.
Das Design ist responsiv und passt sich an unterschiedliche Bildschirmgrößen an.
Responsives Design:
Media Queries für kleinere Bildschirme (z. B. Smartphones).
Elemente wie der Footer ändern ihre Ausrichtung (horizontal zu vertikal).
Backend
Das Backend ist eine REST-API, die mit Node.js und Express erstellt wurde.

server.js
Funktionen:
POST /save-ticket:
Speichert die Ticketdaten, die vom Frontend gesendet werden.
Nutzt fs.writeFileSync, um die Daten in einer ticket.json-Datei zu speichern.
GET /ticket/:id:
Gibt die Ticketdaten basierend auf der Ticket-ID zurück.
Wenn keine Daten für die ID gefunden werden, wird ein Fehler zurückgegeben.
Middleware:
cors: Ermöglicht Cross-Origin-Anfragen zwischen Frontend und Backend.
express.json(): Erlaubt das Parsen von JSON-Daten im Body von Anfragen.
QR-Code und öffentliche URL
Was macht der QR-Code?
Der QR-Code zeigt auf eine URL, die die Ticket-ID enthält (z. B. https://<ngrok-url>/ticket/<ticketID>).
Beim Scannen des QR-Codes wird die URL geöffnet, die die Ticketdaten anzeigt.
ngrok:
Wird verwendet, um das Backend öffentlich verfügbar zu machen.
Erstellt eine temporäre URL (z. B. https://abc123.ngrok.io), die weltweit zugänglich ist.
Technologien
Frontend: React, HTML, CSS
Backend: Node.js, Express
Zusätzliche Bibliotheken:
qrcode.react: Zum Generieren der QR-Codes.
cors: Für Cross-Origin-Ressourcenfreigabe.
fs: Zum Speichern der Ticketdaten in einer JSON-Datei.
ngrok: Für den Zugriff auf das lokale Backend über das Internet.
Ablauf
Benutzer öffnet die Applikation und navigiert zur Ticket-Seite.
Benutzer gibt seine Daten ein und klickt auf "Ticket kaufen".
React:
Generiert ein Ticket mit einer ID und erstellt eine QR-Code-URL.
Sendet die Daten an das Backend zur Speicherung.
Backend:
Speichert die Ticketdaten in einer JSON-Datei.
Gibt die Daten bei einer GET-Anfrage basierend auf der Ticket-ID zurück.
QR-Code:
Der QR-Code führt zu einer öffentlichen URL, die die Ticketdaten anzeigt.
Warum funktioniert was wie?
Frontend-Backend-Kommunikation:
fetch-API im Frontend sendet Daten an das Backend (z. B. Ticketinformationen).
Das Backend speichert die Daten und gibt sie bei Bedarf zurück.
QR-Code:
Verlinkt auf die öffentliche URL, sodass Benutzer auf ihre Ticketinformationen zugreifen können.
ngrok:
Macht das lokale Backend öffentlich zugänglich, ohne einen Server dauerhaft zu hosten.
Responsive Design:
Media Queries sorgen dafür, dass die Anwendung auch auf kleineren Bildschirmen gut aussieht.
Nutzungshinweise
Lokales Setup:
Stelle sicher, dass ngrok läuft und die URL im QR-Code aktualisiert ist.
Deployment:
Für ein Produktionssystem sollte ngrok durch eine permanente Hosting-Lösung ersetzt werden.




