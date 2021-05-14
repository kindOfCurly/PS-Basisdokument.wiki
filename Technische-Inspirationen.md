## Bestehende Tools als Inspiration für verschiedene Aspekte des Basisdokuments

 

### Software zur Versionskontrolle 

z.B. github

- netzbasierter Dienst zur Versionsverwaltung für Software-Entwicklungsprojekte
- Grundideen:  
  - der entwickelte Code wird in einem Repository verwaltet
  - Beteiligte können das Repository lokal auf ihren Rechner klonen, Änderungen vornehmen und diese Änderungen sichern (commit) und abschicken (push) 
  - Die Änderungen können dann in den Hauptzweig (branch) des zentralen Repository integriert werden 
  - Es ist klar, wer wann welche Änderungen am Text gemacht hat 
  - Verschiedene Versionen können wieder hergestellt werden 
  - Kollaboratives, asynchrones Arbeiten wird unterstützt 


### Projektmanagement-Software 

z.B. asana oder JIRA

- Tools zur Projektplanung und -durchführung 
- Mögliche Features: 
  - Anlegen und Zuweisen von Aufgaben 
  - Priorisierung von Aufgaben 
  - Status und Fortschritt von Aufgaben erfassen 
  - Festlegen von Workflows 

 
### (Online)-IDE 

IDE: Integrated Development Environment / Integrierte Entwicklungsumgebung 

z.B. replit 

- IDEs werden zum Schreiben von Programmcode genutzt 
- Kann man sich vorstellen wie einen sehr mächtigen Text-Editor 
- Aspekte, die für das Basisdokument interessant sein könnten: 
  - Kollaboratives Arbeiten an Text 
  - Auto-Vervollständigung und intelligente Vorschläge
  - Verbindung zu Versionsverwaltung (wie github) integriert 
  - Textstrukturierung: Textformatierung (fett/kursiv/unterstrichen) und Farben 

 
### Lösen eines Merge-Konflikts 

Ein Nebeneffekt der kollaborativen und asynchronen Arbeitens: es kann zu Konflikten zwischen verschiedenen Versionen kommen, wenn Person A und Person B gleichzeitig Änderungen an einem Dokument vorgenommen haben => das nennt man “Merge-Konflikt” 

Sowohl Software zur Versionskontrolle (wie github) als auch zur Entwicklung (IDE) geben Hilfestellungen zum Lösen dieser Konflikte => long story short: dieses Interface könnte auch für das Basisdokument Anregungen geben 

Es gibt verschiedene Arten, wie diese Konflikte dargestellt werden können und wie die Software Hilfestellung zur Lösung des Konflikts gibt. Das Grundschema ist aber folgendes: 

Die Änderungen von Person A (=ich) werden den Änderungen von Person B gegenübergestellt 
Ich kann entscheiden, ob ich meine Änderungen übernehme oder die Änderungen von Person B oder beide Änderungen. Ich kann den Text außerdem auch frei bearbeiten, sodass am Ende die Lösung dasteht, die ich haben will. 

In Visual Studio Code sieht das zum Beispiel so aus:  

![Merge-Konflikt in VS Code.](https://blog.xoxzo.com/images/arthur-media/Screenshot_8_vscode.png)

In einer anderen IDE werden die Änderungen noch klarer gegeneinander gestellt und das Ergebnis der Zusammenführung ebenfalls dargestellt: 

![Merge-Konflikt](https://user-images.githubusercontent.com/1470309/32250860-c677e4ce-bec0-11e7-82b5-0196d981cc28.png)

- Aspekte, die für das Basisdokument interessant sein könnten 
  - Textstrukturierung: Textformatierung (fett/kursiv/unterstrichen) und Farben 
  - Manuelles Zusammenfügen verschiedener Inhalte 
  - Gegenüberstellung der Textabsätze von Person A und Person B 


### Textformatierung 

Es gibt einige simple Möglichkeiten Fließtext auch im Schreibfluss lesbar und strukturierend zu formatieren. 

z.B. Markdown 

- vereinfachte Auszeichnungssprache 
- Die Syntax wird hier erklärt: [https://www.markdownguide.org/basic-syntax](https://www.markdownguide.org/basic-syntax)
- Formatierungsmöglichkeiten: fett, kursiv, Überschrift (verschiedene Ebenen), Verlinkungen, Listen (bullet point), Zitate, … 
- In diesem Online-Editor kann man Markdown ausprobieren: [https://stackedit.io/app](https://stackedit.io/app) 

_(hinzugefügt von MS, 14.05.21)_
 