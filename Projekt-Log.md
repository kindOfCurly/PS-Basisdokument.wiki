_Kurs: Praxisseminar (Medieninformatik M.Sc.) im Sommersemester 2021_ --- _Kursleitung: Christian Wolff, Jakob Fehle_

_Projektteam: Sebastian Hahn, Isabell Röhr, Marie Sautmann_

# Prototypische Umsetzung des digitalen "Basisdokuments"

Die Arbeitsgruppe „Modernisierung des Zivilprozesses“ hat "umfassend untersucht, wie neue technische Möglichkeiten im Zivilprozess sinnvoll nutzbar gemacht werden können, um Gerichtsverfahren bürgerfreundlicher, effizienter und ressourcenschonender zu gestalten" ([Diskussionspapier](https://brak.de/zur-rechtspolitik/newsletter/nachrichten-aus-berlin/2021/ausgabe-2-2021-v-2712021/modernisierung-des-zivilprozesses-diskussionspapier-der-olg-praesidenten/)). Der Vorschlag der Arbeitgruppe ist ein digitales "Basisdokument", das der Strukturierung des Parteivortrags dient. Ziel der Strukturierung ist es, dass die Parteien und das Gericht den entscheidungserheblichen Sachverhalt gemeinsam nach bestimmten Vorgaben erarbeiten und so den Zivilprozess insgesamt effektiver, schneller und qualitativ besser führen können ([Diskussionspapier](https://brak.de/zur-rechtspolitik/newsletter/nachrichten-aus-berlin/2021/ausgabe-2-2021-v-2712021/modernisierung-des-zivilprozesses-diskussionspapier-der-olg-praesidenten/)).

Im Rahmen des Praxisseminars soll ein Prototyp für das digitale "Basisdokument" erarbeitet werden.
Hintergrund und Projektablauf werden im Folgenden dokumentiert und während des Projektphase laufend aktualisiert.

## Hintergrund und Motivation

Dem [Diskussionspapier](https://brak.de/zur-rechtspolitik/newsletter/nachrichten-aus-berlin/2021/ausgabe-2-2021-v-2712021/modernisierung-des-zivilprozesses-diskussionspapier-der-olg-praesidenten/) der Arbeitsgruppe "Modernisierung des Zivilprozesses" lässt sich folgender einführender Hintergrund entnehmen:

"Ein wesentlicher Teil der richterlichen Entscheidungsfindung ist die Erarbeitung des Sachverhalts. Bisher ist diese Arbeit davon geprägt, aus den Schriftsätzen der Parteien die relevanten Tatsachen herauszufiltern und das Streitige vom Unstreitigen zu trennen. Auch wenn die Anwälte hierbei unschätzbare Vorarbeit leisten, ist nicht zu verkennen, dass diese Art der Sachverhaltsaufbereitung erhebliche Nachteile hat: Zum einen besteht die Gefahr, dass die Richterin oder der Richter relevanten Vortrag unbeachtet lässt; diese Gefahr steigt mit der Komplexität des Geschehens, der Zahl der Schriftsätze und der Wiederholungsrate beim Parteivortrag. Zum anderen ist diese Art der Sachverhaltsaufbereitung zeitaufwändig und damit ressourcenhungrig. [...]

Im Zuge der anhaltenden und vordringenden Digitalisierung des Zivilprozesses bedarf es der Überprüfung dieser zivilprozessrechtlichen Strukturen. Schriftsätze in derzeitiger Form sind digital kaum verwertbar. Eine schlichte Abbildung der Papierakte in elektronischer Form mit Einführung der elektronischen Verfahrensakte ist aber nicht wünschenswert, da sie die Möglichkeiten einer digitalen Unterstützung des Prozesses ungenutzt verstreichen lassen würde. Nur durch die Entwicklung von Standards für den Parteivortrag kann das digitale Potential genutzt werden. [...]

Der Parteivortrag im Zivilprozess sollte unter den Bedingungen elektronischer Aktenführung in einem gemeinsamen elektronischen Dokument ("Basisdokument") abgebildet werden."

Der Vorschlag zum digitalen "Basisdokument" wird folgendermaßen grob zusammengefasst:

"Das Basisdokument umfasst das vollständige Parteivorbringen in tatsächlicher und rechtlicher Hinsicht einschließlich der Sachanträge. Der Kläger- und Beklagtenvortrag zum Lebenssachverhalt wird im Sinne einer Relationstabelle nebeneinander dargestellt. Er ist nach einzelnen Lebenssachverhaltselementen – i.d.R. chronologisch – und nicht nach Anspruchsgrundlagen gegliedert. Ergänzungen des Vortrags durch die Parteien werden unter Kennzeichnung der Nachträglichkeit an der sachlich passenden Stelle eingefügt.
Das Gericht überwacht die zutreffende Einordnung des Lebenssachverhalts in die Relationstabelle und gibt rechtzeitig Hinweise zur sachgerechten Strukturierung des Vortrags in Teilabschnitten; nur ausnahmsweise greift es selbst in die Struktur ein.
Der im Basisdokument enthaltene wechselseitige Sachvortrag wird im Laufe des Verfahrens durch Erklärung der Parteien oder mit Schluss der mündlichen Verhandlung verbindlich. Er bildet die Entscheidungsgrundlage und übernimmt so die Funktion des Tatbestands im Urteil. An dessen Stelle kann deshalb eine knappe Zusammenfassung des wesentlichen Sachverhalts treten, die die Entscheidungsgründe verständlich macht."

Detaillierte Ausführungen sind dem [Diskussionspapier](https://brak.de/zur-rechtspolitik/newsletter/nachrichten-aus-berlin/2021/ausgabe-2-2021-v-2712021/modernisierung-des-zivilprozesses-diskussionspapier-der-olg-praesidenten/) zu entnehmen.

Neben der Motivation der Richter:innen der Arbeitsgruppe bestehen jedoch durchaus auch Bedenken - vor allem aus der Anwaltschaft. Diese Bedenken beziehen sich (soweit bekannt) hauptsächlich auf die Einschränkung der Vortragsmöglichkeiten und die Vorgabe der Struktur durch die Klagepartei. Diese Bedenken sind [hier](https://github.com/kindOfCurly/PS-Basisdokument/wiki/Bedenken-aus-der-Anwaltschaft) festgehalten.


## Vorgehen im Forschungsprojekt

Das Forschungsprojekt "LegalTech im Zivilprozess: Parteivortrag im Basisdokument" dient der Erprobung und Fortentwicklung des von der durch die Präsident:innen eingesetzte Arbeitsgruppe "Modernisierung des Zivilprozesses" entwickelten sogenannten Basisdokuments als Instrument zur Strukturierung von Parteivortrag im Zivilprozess.
Hierzu soll ein Prototyp geschaffen werden, in dem dann anhand mehrerer Musterakten die Praxistauglichkeit eines nach Sachverhaltselementen strukturierten Parteivortrags überprüft wird.

Zur Erreichung dieses Ziels arbeiten Rechtswissenschaftler:innen der Universität Regensburg (Lehrstuhl Prof. Dr. Althammer) und des Oberlandesgerichts Nürnberg, sowie Medieninformatiker:innen der Universität Regensburg (Lehrstuhl Prof. Dr. Wolff) zusammen.

_Diese Projektgruppe (Isabell Röhr, Sebastian Hahn, Marie Sautmann) beschäftigt sich dabei besonders mit der Nutzung des Basisdokuments auf richterlicher Seite._

Folgende **Meilensteine** sind für das Forschungsprojekt auf Seiten der Medieninformatik geplant:

- Sammlung der Anforderungen aus den Besprechungen und Dokumenten
- Fokusgruppe/User Research
  - Anforderungen werden mit der jeweiligen Nutzer:innen-Gruppe erhoben (Interviews oder Fokusgruppe)
- Anforderungspräsentation
  - Vorbereitung: Gesammelte Anforderungen werden konsolidiert (nach Rolle und Themen gliedern)
  - Treffen: Anforderungen werden durchgesprochen und priorisiert, das weitere Vorgehen wird festgelegt
- Designphase/Prototyping
  - Anforderungen werden in Sketches umgesetzte und durch Feedback verfeinert
- Präsentation erster Lösungen
  - Prototypen-Sketches werden präsentiert
  - Dikussion/Festlegung, was ausgearbeitet werden soll
- Präsentation des finalen Prototypen
  - nach längerer Phase der Implementierung/weiteren Ausarbeitung

**Verständnis der Thematik**

Zu Beginn der Projektphase stand für die beteiligten Medieninformatiker:innen die Einarbeitung in die fachfremde Thematik.

In einem KickOff-Meeting wurden Grundlagen des Zivilprozesses, insbesondere die Einführung in die Funktion des Tatbestands und die richterlichen Aufgaben bei dessen Abfassung, sowie der Vorschlag des Basisdokuments vorgestellt.

Zur weiteren Einarbeitung beschäftigten sich interdisziplinäre Kleingruppen mit jeweils einer Musterakte. So konnten die Medieninformatiker:innen einen Einblick in den Ablauf des Zivilprozess und die richterliche Arbeit innerhalb des Prozesses gewinnen.

## Anforderungserhebung

Zur Erhebung der Anforderungen wurden (wie im Meilensteinplan ersichtlich) verschiedene Quellen und Methoden genutzt.

**Anforderungen aus verfügbarer Literatur**

In einem ersten Schritt wurden mögliche Anforderungen aus dem [Diskussionspapier](https://brak.de/zur-rechtspolitik/newsletter/nachrichten-aus-berlin/2021/ausgabe-2-2021-v-2712021/modernisierung-des-zivilprozesses-diskussionspapier-der-olg-praesidenten/) der Arbeitsgruppe zusammengetragen. Diese Sammlung ist [hier](https://github.com/kindOfCurly/PS-Basisdokument/wiki/Anforderungen-aus-dem-Diskussionspapier) hinterlegt.

Auch aus weiteren Quellen wurden mögliche Anforderungen gesammelt ([hier](https://github.com/kindOfCurly/PS-Basisdokument/wiki/Anforderungen-und-Ideen-aus-weiterer-Literatur) festgehalten).

**Anforderungen aus Besprechungen**

Aus Besprechungsnotizen (KickOff- und Musterakten-Besprechung) konnten ebenfalls einige Anforderungen gewonnen werden. Diese Anforderungen sind nicht seperat festgehalten, fließen aber in die finale Sammlung von Anforderungen ein.

**Anforderungen aus Interviews**

Um die Arbeitsweise und Anforderungen der Richter:innen (zentrale Nutzer:innen-Gruppe) genauer zu verstehen, wurden mit X beteiligten Richter:innen semi-strukturierte Interviews geführt.

TODO: Interviewleitfaden und -protokolle sind [hier]() hinterlegt.

Eine Fokusgruppe wäre womöglich interaktiver und kreativer verlaufen als Interviews. Da eine Fokusgruppe online jedoch schwieriger umzusetzen und Termine mit mehreren beschäftigten Menschen schwer zu kooridnieren sind, fiel die Wahl auf Interviews.

**Aufbereitung der gesammelten Anforderungen**

TODO: in welcher Form? wichtigste Anforderungen hier aufführen?


**Technische Inspirationen**

Neben den Anforderungen an das Basisdokument wurden auch technische Inspirationen bzw. bestehende Tools, die als Inspiration für verschiedene Aspekte des Basisdokuments dienen können, gesammelt. Diese Sammlung ist [hier](https://github.com/kindOfCurly/PS-Basisdokument/wiki/Technische-Inspirationen) hinterlegt.


## Erster Prototyp

## Evaluation des Prototyp
