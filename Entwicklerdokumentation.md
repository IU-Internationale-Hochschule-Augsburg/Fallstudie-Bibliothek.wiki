# 1. Modulbeschreibung
## Module
### Datenbank (MySQL)
* Host: freesqldatabase.com
### Open Library Book API
* API: https://openlibrary.org/dev/docs/api/books
### Login
### Book
### Book Copies
### Member
### User
### Loan Process

## Datei-Struktur

| File                      | Funktion                                       |
| ------------------------- | ---------------------------------------------- |
| be_db_conn.php            | Verbindung zur Datenbank                       |
| fe_styles.css             | CSS Styles aller Files                         |
| fe_scripts.js             | JS für alle Filles                             |
| index.php                 | Login Form                                     |
| be_login.php              | Login Form                                     |
| be_login.html             | Login Form                                     |
| be_logout.php             | Logout Button (auf jeder Seite)                |
| dashboard.php             | Dashboard                                      |
| fe_booklist.php           | Abruf der Buchliste aus der Datenbank          |
| book_add.php              | Hinzufügen eines Buches, Verknüpfung API       |
| bookaddbe.php             | Hinzufügen eines Buches, Verknüpfung Datenbank |
| book_copies.php           | Liste aller Buch Exemplare eines Buches        |
| book_delete.php           | Löschvorgang eines Buchexemplares              |
| book_edit.php             | Bearbeitung der Details eines Buches           |
| book_search_restults.php  | Suchergebnisse bei Eingabe in die Suchleiste   |
| be_loan_list.php          |                                                |
| fe_loans.php              |                                                |
| be_loan_book.php          |                                                |
| fe_loan_book.php          |                                                |
| be_overdue_list.php       |                                                |
| be_overdue_status.php     |                                                |
| fe_overduebooks.php       |                                                |
| be_return_book.php        |                                                |
| fe_return_book.php        |                                                |
| fe_memberlist.php         |                                                |
| fe_add_member.php         |                                                |
| member_delete.php         |                                                |
| member_details.php        |                                                |
| member_edit.php           |                                                |
| member_search_results.php |                                                |



# 2. Systemarchitektur
# 3. Inbetriebnahme
## Für Teammitglieder:
1) Software herunterladen:
	- VSC from https://code.visualstudio.com/
	- XAMPP from https://www.apachefriends.org/de/index.html
2) Software gemäß den Anweisungen des Installationsprogramms installieren:
	- für VCS siecherstellen, dass das Kontrollkästchen "add to PATH" aktiviert ist
	- XAMPP muss im Verzeichnis C:\xampp installiert sein
3) In VCS Repository aus https://github.com/IU-Internationale-Hochschule-Augsburg/Fallstudie-Bibliothek zum C:\xampp\htdocs klonen.
4) XAMPP Control Panel mit Administratorrechten ausführen und die Module "Apache" und "MySQL" starten.
5) Libriofact im Browser unter http://localhost/Fallstudie-Bibliothek/Code%20Backend/ öffnen und sich mit dem Benutzernamen "extra" und dem Passwort "123" anmelden.

## Für externe user:
1) Software herunterladen:
	- XAMPP from https://www.apachefriends.org/de/index.html
2) Software gemäß den Anweisungen des Installationsprogramms installieren:
	- XAMPP auf Laufwerk C:\ installieren.
3) Git Repository in C:\xampp\htdocs entpacken.
4) XAMPP Control Panel mit Administratorrechten ausführen und die Module "Apache" und "MySQL" starten.
5) Libriofact im Browser unter http://localhost/Fallstudie-Bibliothek-main/Code%20Backend/ öffnen.
6) Mit dem Benutzernamen "extra" und dem Passwort "123" anmelden.