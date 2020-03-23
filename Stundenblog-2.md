# Stundenblog- Informatik-Tagebuch
## Inhaltsverzeichnis
<details>
<summary> Dezember </summary> 

  * [04.12.2019](#04.12)
  * [05.12.2019](#05.12)
  * [07.12.2019](#07.12)
  * [10.12.2019](#10.12)
  * [11.12.2019](#11.12)
  * [12.12.2019](#12.12) 
  * [18.12.2019](#18.12)
  * [19.12.2019](#19.12)
  
 </details>  <hr>

<details>
<summary> Januar </summary> 

 * [14.01.2020](#14.01) 
 * [15.01.2020](#15.01) 
 * [16.01.2020](#16.01) 
 * [22.01.2020](#22.01) 
 * [23.01.2020](#23.01) 
 * [28.01.2020](#28.01) 
 * [29.01.2020](#29.01) 
 * [30.01.2020](#30.01) 

 </details>  <hr>

<details>
<summary> Februar </summary> 

 * [06.02.2020](#06.02)
 * [12.02.2020](#12.02)
 * [13.02.2020](#13.02)
 * [14.02.2020](#14.02)
 * [19.02.2020](#19.02)
 * [20.02.2020](#20.02)
 * [21.02.2020](#21.02)
 * [26.02.2020](#26.02)
 * [27.02.2020](#27.02)
 * [28.02.2020](#28.02)
 </details>  <hr>

<details>
<summary> März </summary> 

 * [04.03.2020](#04.03)
 * [05.03.2020](#05.03)
 * [06.03.2020](#06.03)
 * [11.03.2020](#11.03)
 * [12.03.2020](#12.03)
 * [13.03.2020](#13.03)
 * [16.03.2020](#16.03)
 * [20.03.2020](#20.03)
 * [23.03.2020](#23.03)

</details>  <hr>

***

### Mittwoch, 04.12.2019<a name="04.12"></a>

Heute haben wir überlegt, was für ein Projekt wir als nächstes machen möchten. Eine Idee von unserem ersten Brainstorming ist uns in Erinnerung geblieben. Wir hätten Lust ein ganz neues und anderes Projekt anzufangen. Dabei haben wir uns überlegt eine Anwesenheitskontrolle zu simulieren. Im genaueren möchten wir QR-Codes nutzen, wo die Namen der Schüler stehen.  Diese QR-Codes lesen wir mit einem Lesegerät ab und stellen sie graphisch auf einer Webseite dar. Die Webseite zeigt dann an, wer anwesend und wer nicht anwesend ist.

### Donnerstag, 05.12.2019<a name="05.12"></a>

Wir haben weitere Recherchen und Überlegungen über unser neues Projekt angestellt. Um unsere Idee einer Anwesenheitskontrolle zu realisieren brauchen wir eine App, die die QR-Codes abliest. Als nächstes müssen die Daten der App (die Namen) auf eine Datenbank übertragen werden, von wo aus wir jederzeit die Daten abrufen können und auf unsere Webseite bildlich darstellen können. Jetzt müssen wir nur noch klären ob es möglich ist die Daten der App auf eine Datenbank zu übertragen und wie unsere Webseite die Daten aus der Datenbank holen kann. ( https://administrator.de/forum/qr-code-scannen-ergebnis-html-formular-weiter-verarbeiten-274827.html)

Auf Isurfstormarn gibt es die Möglichkeit eine Webseite zu hosten. Unter den Dateien gibt es unter Homepage die index.html , wo die Inhalte der Webseite stehen. Mit Herunterladen der index.html kann man im Code Veränderungen vornehmen und mit HTML und CSS die Webseite gestalten.

Wir brauchen:
* Datenbank
* Webseite

Plan B:
* eigene App erstellen und so Daten übertragen und verarbeiten: Android Studios

### Samstag, 07.12.2019<a name="07.12"></a>

Bei weiteren Recherchen haben wir herausgefunden, dass wir für die Datenbank mindestens einen Webserver benötigen, an dem die Datenbank hängt. Dieser könnte genutzt werden, um über HTTP die Daten zu schreiben und zu lesen. Für die Darstellung der Anwesenheit brauchen wir zudem eine Webseite, bei der wir mit beispielsweise mit Javascript die Daten vom Datenserver ermitteln können. Isurf eignet sich hierfür nicht, da hier Javascript geblockt wird. Da wir selbst keinen Zugang zu einer Hosting Firma haben und uns ein Webserver Geld kosten würde haben wir uns gegen diese Idee entschieden.`

---

Deshalb würden wir zu Plan B zurückkehren und eine App zu bauen, als ganz neues Projekt und unabhängig von der Anwesenheitskontrolle. Wir haben beide noch nie eine App gebaut und hätten Lust uns an ein ganz neues Projekt zu wagen.

Ideen für die App:
* Memory
* To Do List

### Dienstag, 10.12.2019<a name="10.12"></a>

Heute haben wir Andriod Studios auf unseren Rechner heruntergeladen. Als nächstes wollen wir uns mit dem Programm auseinandersetzen, kennenlernen und dann ein eigenes Projekt starten. 
https://praxistipps.chip.de/android-studio-eigene-app-erstellen-so-gehts_50634

### Mittwoch, 11.12.2019<a name="11.12"></a>

Wir haben unser erstes Projekt erstellt und angefangen uns einzuarbeiten. Da wir leider Internetschwierigkeiten hatten, waren wir ein wenig eingeschränkt.

### Donnerstag, 12.12.2019<a name="12.12"></a>

Heute hatten wir Schwierigkeiten mit der Designfunktion von Andriodstudio. Uns war es nicht möglich Layouts oder Buttons in der Layout main.activity einzubinden bzw. einzuführen. Ein Problem was uns angezeigt wurde hieß "render problem" . Im Internet gab es leider keine hilfreiche Informationen, um unser Problem schnell zu lösen.

### Mittwoch, 18.12.2019<a name="18.12"></a>

Die Designfunktion hat durch weitere Versuche nicht wieder funktioniert. Es könnte daran liegen, dass der Rechner über Linux Ubuntu läuft. Nachdem wir Android Studio auf einen anderen Rechner, der auf Windows läuft, heruntergeladen haben, hat Android Studio besser funktioniert, einschließlich der Designfunktion. Somit können wir jetzt wieder an unserem Projekt weiterarbeiten.

### Donnerstag, 19.12.2019<a name="19.12"></a>

Wir probieren unterschiedliche Sachen aus, um das Programm Android Studio kennenzulernen, so wie ein Button und unterschiedliche Layouts einzufügen. Mit dem Ziel ein gutes Layout zu finden für eine To Do Liste.

### Dienstag, 14.01.2020<a name="14.01"></a>

In den Ferien haben wir das Programm Android Studio neu heruntergeladen, da es beim ersten herunterladen einen Fehler gab und wir z.B Buttons immer noch nicht im Layout Modus auf den Bildschirm ziehen konnten. In der Stunde haben wir uns dann mit den ersten Code abschnitten für eine To-Do-Liste beschäftigt. Am Ende der stunde konnten wir schonaml eine  Grundstruktur aufweisen.

![image](https://user-images.githubusercontent.com/54152589/76626855-33d00200-653a-11ea-93eb-099e78930c83.png)


### Mittwoch, 15.01.2020<a name="15.01"></a>

Heute haben wir uns mit Java im Generellen und dem strukturellen Aufbau von Android Studio beschäftigt. Wir haben uns mit den Bedeutungen von verschiedenen Fachbegriffen, wie zum Beispiel die verschiedenen Attributes beschäftigt und uns mit diesen Vertraut gemacht.
https://www.programmierenlernenhq.de/tutorial-android-struktur-des-android-studio-projekts/
 
### Donnerstag, 16.01.2020<a name="16.01"></a>

Heute haben wir verschiedene Wege gesucht, um eine To-Do Listen App zu programmieren. Wir wollten uns inspririeren lassen, wie eine App strukturell aufgebaut ist und wo wir was definieren. Wir haben mit dem ersten Tutorial angefangen. Jedoch bekamen wir relativ schnell Fehlermeldungen angezeigt, bei denen wir davon ausgehen konnten, dass es einen Fehler im Text gibt und wir entweder alles aus dem Tutorial abschreiben müssen, damit wir keine Fehlermeldungen mehr angezeigt bekommen.
https://guides.codepath.com/android/Basic-Todo-App-Tutorial

### Mittwoch, 22.01.2020<a name="22.01"></a>

Nach unseren Schwierigkeiten letzte Woche haben wir weiter recherchiert. Außerdem haben wir uns speziell mit der Erstellung eines Layouts beschäftigt. Bei Android Studio besteht die Möglichkeit das Layout im Quellcode oder in einem Editor zu verändern. Uns ist es wichtig, nicht "nur" einen Button im Editor auf das Bild zuziehen, sondern unser Ziel ist es die Komplexität des Programmes zu erkennen und zu verstehen.

### Donnerstag, 23.01.2020<a name="23.01"></a>

Wir haben es geschafft eine Liste graphisch zu erstellen. Unser nächstes Ziel wird es jetzt sein eine Funktion zu erstellen, damit wir Items hinzufügen und wieder löschen können. Hier lösen wir uns von der graphischen Ebene und müssen uns vermehrt mit der Funktion hinter der App beschäftigen und in der Main Activity arbeiten.

### Dienstag, 28.01.2019<a name="28.01"></a>

Wir haben mehrere Webseiten gefunden als Hilfestellung für unsere Liste. Sodass wir später Sachen zu unserer Liste hinzufügen und löschen können. Allerdings erschienen mehrere Fehlermeldungen, die wir noch lösen müssen. 
https://www.heise.de/tipps-tricks/Android-ListView-fuer-Einsteiger-4264160.html

### Mittwoch, 29.01.2020<a name="29.01"></a>

Die Webseite erklärt manche Funktionen eher mangelhaft und deshalb ist es schwierig der Webseite zu folgen. Zudem haben Wir diese Stunde  eine neue Java class erstellt, um unserer App auch mehr vorgeben zu können.

### Donnerstag, 30.01.2020<a name="30.01"></a>

Es ist immer schwieriger der Website zu folgen und wir suchen uns neue Tutorials, bei denen mehr erklärt wird.


### Mittwoch, 05.02.2020<a name="05.02"></a>

https://www.youtube.com/watch?v=YmRPIGFftp0

Nach den letzten Stunden wollten wir heute anfangen eine einfache To Do Liste mithilfe eines Youtube Videos zu erstellen. Wir wechseln von Webseiten auf Youtube Videos, damit wir ein besseres Verständnis für das Programm und die Programmiersprache bekommen (learning by doing - statt nur etwas darüber zu lesen) .Bisher haben wir nur das Layout geschafft zu programmieren. Nächste Stunde kommt dann die MainActivity dran. Danach wollen wir diese App als Baustein nehmen, um die App noch komplexer zu machen. 

![image](https://user-images.githubusercontent.com/54152589/76627138-bd7fcf80-653a-11ea-8b20-37a500d7acca.png)


### Donnerstag, 06.02.2020<a name="06.02"></a>

Wir haben an unserer MainActivity weiter gearbeitet und angefangen die Funktionen, die hinter dem Layout ablaufen zu programmieren. Außerdem haben wir gleichzeitig versucht die Fehler, die uns angezeigt wurden zu beheben, was aber nur teilweise funktioniert hat.

### Mittwoch, 12.02.2020<a name="12.02"></a>

Wir haben jetzt soweit unseren Code fertig, aber trotzdem noch viele Errors (Fehlermeldungen). Um diese zu beheben werden wir noch die nächsten Stunden brauchen. Um die Fehlermeldungen zu beheben war die Webseite (stackoverflow) besonders hilfreich.

### Donnerstag, 13.02.2020<a name="13.02"></a>
Wir haben unseren Fehler gefunden, warum unser File Helper nicht gefunden werden konnte. Außerdem haben wir alle Fehlermeldungen behoben und konnten die App bauen.  Einmal mussten wir ein Button umbenennen und unter string.xml definieren. Außerdem haben wir den ERROR Input type gelöst. Dabei sind aber wieder drei Fehlermeldungen aufgetaucht. Alle befinden sich im Layout.
(mithilfe: https://stackoverflow.com/questions/16970172/this-text-field-does-not-specify-an-inputtype-or-a-hint/20220960)

### Freitag, 14.02.2020<a name="14.02"></a>
Wir haben heute noch einmal den Versuch gestartet unsere App zu bauen. Wie erwartet haben wir neue Fehlermeldungen bekommen. Unter anderem kann wieder unsere File Helper Klasse nicht von unserer MainActivity gefunden werden.
Wir hatten in der letzen Stunde eine Klasse gelöscht, weil wir dachten, dass diese nicht wichtig ist. Heute haben wir versucht den Text wiederherzustellen und haben es auch in der Local History gefunden. Jetzt versuchen wir Unterschiede zu finden zwischen dem jetzigen Code und dem Damaligen.

### Mittwoch, 19.02.2020<a name="19.02"></a>
Wir konnten heute unsere App das erste mal komplett bauen und auch ausprobieren. Wir haben uns eine Basis geschaffen. Ziel ist es von hier aus, uns mehr mit den Strukturen von Java zu beschäftigen, um unserer App mehr Features hinzuzufügen.
![image](https://user-images.githubusercontent.com/54152589/76627814-fff5dc00-653b-11ea-87eb-9c2c30fd06e9.png)


### Donnerstag, 20.02.2020<a name="20.02"></a>
Ab heute versuchen wir eine sogenannte Check-Box hinzuzufügen. Es soll möglich sein seine erledigenden ToDos anzuhaken.
Außerdem haben wir eine Sicherheitskopie unserer App erstellt, falls wir in den nächsten Stunden aus Versehen Elemente in der Grundstruktur verändern oder löschen :-)

### Freitag, 21.02.2020<a name="21.02"></a>
In der heutigen Stunde haben wir an unseren Check-Boxen weitergearbeitet. Wir haben uns aus verschiedenen Webseiten, etwas über die Checkboxen durchgelesen. Wir haben verschiedene Wege ausprobiert bei den es aber immer wieder Fehlermeldungen gab.
* https://developer.android.com/guide/topics/ui/controls/checkbox
* https://www.youtube.com/watch?v=5Sx1d3Mtpw8 
* https://developer.android.com/guide/topics/ui/controls/checkbox
* https://www.youtube.com/watch?v=5Sx1d3Mtpw8

### Mittwoch, 26.02.2020<a name="26.02"></a>

Wir haben in dieser Stunde versucht den Code auf der Android Webseite bei uns einzufügen. Wir haben Fehlermeldungen in unserem Layout bekommen, die wir aber beheben konnten, als wir unter string.xml die Checkboxen definiert haben.
https://developer.android.com/guide/topics/ui/controls/checkbox
Als nächstes bereitete uns der Code für die MainActivity Kopfschmerzen, da da wiederum Fehlermeldungen auftraten. Desweiteren war beim genaueren Hinschauen auch zu sehen, dass die Checkboxen auf der falschen Seite und unter den To Do Einträgen liegt.
 ![image](https://user-images.githubusercontent.com/54152589/76541617-29533100-6484-11ea-8faf-4d02221d61c6.png)

Wir haben versucht die Layouts sowie die Reihenfolge Layout Items zu verändern, aber ohne Erfolg.

### Donnerstag, 27.02.2020<a name="27.02"></a>

Wir haben herausgefunden, dass wir für das Einbinden der Checkboxen den Aufbau der graphischen Elemente der Liste verändern müssen. 
Daher haben wir heute ein neues Layout Rescource File neben unserem schon vorhandenen activity_main erstellt. Das neu erstellte Layout Rescource File namens list_item_layout, definiert eine Checkbox. 
Die "list_item_layout.xml" beschreibt den Aufbau eines Listenelements der TODO-Liste. In einem relationalem Layout wird beschrieben, dass ein Eintrag aus einer Checkbox und einem Textfeld besteht. Durch das relationale Layout ist es möglich zu definieren, dass eine Checkbox ganz links angezeigt wird und direkt daneben der Text der Aufgabe.
https://abhiandroid.com/ui/listview

![image](https://user-images.githubusercontent.com/54152589/76628944-db026880-653d-11ea-93e4-27f8022dd659.png)


### Freitag, 28.02.2020<a name="28.02"></a>

Bei unseren Recherchen haben wir herausgefunden, dass wir neben unserer Layout Rescource File list_item_layout eine neue ListItem Java Class benötigen. In der neuen Java Class werden wir dann die Funktion der Checkbox beschreiben. Die Funktion definiert wann ein Haken und wann nicht (True, False) gesetzt wird. Dazu haben wir eine neue Java Class erstellt und mit der Definition angefangen.
https://abhiandroid.com/ui/listview


### Mittwoch, 04.03.2020<a name="04.03"></a>

Mit der Definition im List_Item Java Class haben wir weiterbearbeitet/gemacht und sind fast fertig geworden, sodass wir in der nächsten Stunde noch ein bisschen daran arbeiten müssen, sollten es dann aber auch fertigstellen können.

https://abhiandroid.com/ui/checkbox

### Donnerstag, 05.03.2020<a name="05.03"></a>
Wir haben es geschafft die Java Class list_item fertig zu stellen. Als Nächstes planen wir einen List Array Adapter mit einzuführen wie es auf der Webseite beschrieben ist, um die Daten in einem ListView zu füllen. Listenelemente werden automatisch in eine Liste eingefügt, wobei ein Adapter verwendet wird, der den Inhalt aus einer Quelle wie einer Arrayliste, einem Array oder einer Datenbank bezieht.
 Dafür muss die Funktion definiert werden wofür wir wiederum eine Java Klasse namen List Array Adapter erstellt haben.
(https://abhiandroid.com/ui/listview)

### Freitag, 06.03.2020<a name="06.03"></a>
Zu dem List Array Adapter haben wir herausgefunden, dass Android einen Adapter zur Verfügung stellt, mit dem man in einer Liste eigens definierte Strukturen anzeigen kann. Der Adapter ermöglicht  eine Steuerung des "ListViews". (https://developer.android.com/reference/android/widget/BaseAdapter) Der Adapter wird in der Klasse "BaseAdapter" von Android definiert. Wir müssen daher diese Klasse nutzen und erweitern, um eine Liste von Einträgen mit CheckBoxen und Texten zu definieren.
Wir haben weiter an unserem  List Array Adapter gearbeitet. Dabei haben wir gesehen, dass wir den FileHelper gar nicht mehr benötigen und haben diesen gelöscht.

### Mittwoch, 11.03.2020<a name="11.03"></a>
In der heutigen Stunde haben wir den List Array Adapter fertiggestellt. Im Anschluss haben wir unsere neuen Veränderungen gleich ausprobiert mit dem Emulator. Zunächst einmal hat alles funktioniert. Wir konnten To Dos schreiben und abhaken. Als wir danach aber ein neues Item (To do) hinzugefügt haben, sind die Haken verschwunden. Die Haken löschen sich also selbständig sobald man ein neues To Do hinzufügt. Desweiteren können wir unsere Items auch nicht mehr mit einem Klick löschen.
https://abhiandroid.com/ui/listview
Es gibt also noch diese zwei Fehler wiederherzustellen.
Wir haben uns vorgenommen in der nächsten Stunde zu recherchieren und Lösungen zu finden.

### Donnerstag, 12.03.2020<a name="12.03"></a>
Wir haben heute die ganze Stunde versucht im Internet eine Lösung zu unserem "Häckchen-Problem" zu finden, aber leider ziemlich erfolgslos. Wir haben uns vorgenommen nächste Stunde ein wenig weiter zu Recherchieren und ansonsten einige Ansätze, die wir gefunden haben auszuprobieren.

### Freitag, 13.03.2020<a name="13.03"></a>

Wir haben keine Lösung zum Erhalten der Checkboxen gefunden. In der Zwischenzeit haben wir unsere App graphisch verschönert, indem wir mit ein wenig Farbe gespielt haben.
Zwischen den Items haben wir sie farblich abgegrenzt. Genauso haben wir das erste Item farblich abgehoben vom Rest. Die Farbe können wir nach unseren belieben jederzeit ändern.
https://abhiandroid.com/ui/listview

![image](https://user-images.githubusercontent.com/54152589/76630992-37b35280-6541-11ea-8ef5-67e8b0dbae84.png)

### Montag, 16.03.2020<a name="16.03"></a>

Heute haben wir eine Lösung zu unserem „Lösch“-Problem gefunden. Es war uns ja leider nicht mehr möglich mit einem Klick ein Item zu löschen, als wir mit dem Emulator die App gestartet haben. Am Ende fehlte nur ein Attribut im list_item_layout. Eine große Hilfe beim Lösen des Problems war stackoverlow.com . 

(http://stackoverflow.com/questions/7645880/listview-with-onitemclicklistener)

### Freitag, 20.03.2020<a name="20.03"></a>

Um Lösungen zu unserem "Häckchen-Problem zu finden, haben wir uns mit unserem Code auseinandergesetzt. Von der MainActivity zum listitem Layout zum List Array Adapter und checkbox.xml. Dabei ist uns aufgefallen, dass wir die checkbox.xml Layout File und checkboxx.xml layout File, die wir zuvor erstellt haben, um eine Checkbox zu definieren, gar nicht mehr brauchen. 
Desweiteren haben wir unserem Code gesehen, dass wir in der Java Klasse eine Checkbox definiert haben, wann ein Haken und wann nicht (True, False) gesetzt wird. Da haben wir uns gedacht, dass dies aber nicht eingehalten wird, wenn wir ein neues Item hinzufügen. Daher glauben wir, dass wir ein Callback in unseren Code hinzuzufügen müssen.

https://www.tutlane.com/tutorial/android/android-checkbox-with-examples

### Montag, 23.03.2020<a name="23.03"></a>

Da wir den Blog morgen abgeben müssen und wir somit unsere weiteren Fortschritte nicht weiter in dieser Form dokumentieren werden, haben wir uns vorgenommen uns ein Ziel zu setzen, was wir bis zur Abgabe unserer To-Do-Liste App noch machen möchten.
Unser Plan für die nächsten Wochen ist unser "Häckchen-Problem" zu lösen, sodass das fertig angezeigte Item auch nicht verschwindet, sobald man ein neues Items hinzufügt.





## Quellen
* https://www.uni-trier.de/fileadmin/urt/doku/android/android.pdf
* https://scotch.io/tutorials/how-to-build-a-memory-matching-game-in-javascript 
* https://www.instructables.com/id/How-To-Create-An-Android-App-With-Android-Studio/
* https://google-developer-training.github.io/android-developer-fundamentals-course-concepts/en/android-developer-fundamentals-course-concepts-en.pdf
* https://developer.android.com/studio/run
* https://www.heise.de/tipps-tricks/Android-ListView-fuer-Einsteiger-4264160.html#listview_androidstudio
* http://dandroiddeveloper.github.io/list
*https://www.dev-insider.de/was-ist-android-studio-a-605428/