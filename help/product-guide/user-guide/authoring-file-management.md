---
title: Dateien und Ordner verwalten
description: Erfahren Sie, wie Sie Dateien und Ordner in AEM Guides verwalten. Kopieren und Einfügen, Ziehen und Ablegen, Löschen, Verschieben von Dateien und Ordnern in großen Mengen und Suchen von DITA-Inhalten.
exl-id: e5b44286-7ac3-49e4-9e6f-7bc8ae2fc935
feature: Content Management
role: User
TQID: 'https://experienceleague.adobe.com/mI3V4UN3L9sHBCY89xOyOmR5UANb0Ko7Fg1CWi4Tkhc'
product_v2:
  - id: fae5e35a-80c9-4b94-9352-1a060a6aab1d
    internal-label: Experience Manager Guides
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: a3bd6397-2eb2-4908-a61c-226e26855dca
    internal-label: Publishing
  - id: ab01a588-7dea-43f2-a699-0b3f128465d6
    internal-label: Authoring
  - id: cb8c6a2a-3c38-4e40-867c-756f8c36bb0e
    internal-label: Configuration
  - id: 2afda568-c433-5cad-ab97-19b8847286b0
    internal-label: Content Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 042d1c46026ea8994a2b639f64b1dc2bde344cd4
workflow-type: tm+mt
source-wordcount: '3550'
ht-degree: 0%
---
# Dateien und Ordner verwalten {#id2116G0L08XA}

In diesem Abschnitt wird erläutert, wie Adobe Experience Manager Guides mit grundlegenden Dateivorgängen wie Kopieren, Einfügen, Drag-and-Drop und Löschen von Dateien umgeht. Die folgenden Szenarien sind möglich:

## Dateien kopieren und einfügen

**Wenn die Datei einen für Menschen lesbaren Dateinamen hat**

- *Wenn die Datei mit demselben Namen nicht im Zielordner vorhanden ist*: Es wird eine neue Kopie der Datei erstellt und ihr wird außerdem eine UUID zugewiesen. Hier entspricht der Dateiname dem ursprünglichen Dateinamen.
- *Wenn die Datei mit demselben Namen bereits im Zielordner vorhanden ist*: Eine neue Kopie der Datei wird mit dem Suffix \(wie filename0.extension\) erstellt. Der neu erstellten Datei wird auch eine UUID zugewiesen.


**Wenn der Dateiname auf einem UUID-Muster basiert**

- *Wenn die Datei mit demselben Namen nicht im Zielordner vorhanden ist*: Es wird eine neue Kopie der Datei erstellt und ihr wird außerdem eine neue UUID am neuen Speicherort zugewiesen. Hier ist der Dateiname mit der UUID identisch.
- *Wenn die Datei mit demselben Namen bereits im Zielordner vorhanden ist*: Es wird eine neue Kopie der Datei erstellt und ihr wird außerdem eine neue UUID zugewiesen. Der Dateiname ist mit der UUID identisch.

## Ordner kopieren und einfügen

**Ordner am selben Speicherort kopieren und einfügen**

- *Der Ordner enthält Dateien mit für Menschen lesbaren Dateinamen*: Eine neue Kopie des Ordners wird mit dem Suffix \(wie ordnername0\) erstellt. Eine neue UUID wird auch den Dateien im Ordner zugewiesen. Die Dateinamen ändern sich jedoch nicht.

- *Der Ordner enthält Dateien mit Dateinamen, die auf einem UUID-Muster basieren*: Eine neue Kopie des Ordners wird mit dem Suffix \(wie ordnername0\) erstellt. Eine neue UUID wird auch allen Dateien im neuen Ordner zugewiesen. Die Dateinamen werden ebenfalls geändert. Die Dateinamen entsprechen der neuen UUID.


**Kopieren und Einfügen des Ordners an einem anderen Speicherort**

- *Der Ordner enthält Dateien mit für Menschen lesbaren Dateinamen*: Es wird eine neue Kopie des Ordners erstellt und allen Dateien im Ordner am neuen Speicherort wird ebenfalls eine neue UUID zugewiesen. Hier gibt es keine Änderung am Ordner oder an den Dateinamen.

- *Der Ordner enthält Dateien mit Dateinamen, die auf einem UUID-Muster basieren*: Es wird eine neue Kopie des Ordners mit demselben Namen wie der ursprüngliche Ordner erstellt. Eine neue UUID wird auch allen Dateien im neuen Ordner zugewiesen. Die Dateinamen werden ebenfalls geändert. Die Dateinamen entsprechen der neuen UUID.

**Erfolgsmeldung und Benachrichtigung**

Der Kopiervorgang zum Einfügen von Ordnern in der Assets-Benutzeroberfläche wird asynchron im Hintergrund ausgeführt, sodass Sie weiterarbeiten können, während das System die Anfrage verarbeitet. Es wird eine Popup-Meldung angezeigt, die angibt, dass der Prozess gestartet wurde.

![](images/copy-folders-success-popup.png){width="350"}

Nach Abschluss des Vorgangs wird eine Erfolgs- oder Fehlerbenachrichtigung ausgelöst, die angibt, ob der Vorgang erfolgreich war oder fehlgeschlagen ist.

![](images/copy-folders-success-notification.png){width="650"}


## Drag-and-Drop-Dateien

**Drag-and-Drop mit menschenlesbaren Dateinamen**

- *Am selben Speicherort ziehen und ablegen*: Sie haben die Möglichkeit, **vorhandene Datei(en) zu überschreiben**, **Beide Dateien beibehalten\(s)**.

  ![](images/uuid-human-readable-drag-drop-same-location.PNG){width="650" align="center"}

  Wenn Sie die Option **Vorhandene Datei(en) überschreiben\(s)** auswählen, ersetzt die hochgeladene Datei die aktuelle Arbeitsversion der vorhandenen Datei am ursprünglichen Speicherort. Die UUID wird nicht erstellt oder geändert.

  Wenn Sie die Option **Beide Dateien beibehalten\(s)** wählen, wird eine neue Kopie der Datei mit dem Suffix \(wie filename0.extension\) erstellt. Der neu kopierten Datei wird auch eine neue UUID zugewiesen.

  >[!NOTE]
  >
  ><i>Hinweis: Für die hochgeladene Datei wird eine neue Version erstellt.</i> Diese Meldung wird angezeigt, wenn Ihr Administrator die Funktion **Neue Version für hochgeladene Datei erstellen (create.ver.new.content)** aktiviert. Wenn diese Funktion aktiviert ist, wird eine neue Version für die hochgeladene Datei erstellt. Weitere Informationen finden Sie im Abschnitt [Neue Version für hochgeladene Datei erstellen](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) im Artikel zur Versionsverwaltung.


  Wenn eine Datei bereits von einem anderen Benutzer auf Bearbeitungen überprüft wurde und Sie versuchen, die vorhandene Datei hochzuladen und zu überschreiben, schlägt dies fehl und zeigt einen Fehler an.

  >[!NOTE]
  >
  >Die Funktion **Ausgecheckte Datei beim Hochladen überschreiben** muss von Ihrem Administrator deaktiviert werden. Wenn diese Funktion aktiviert ist, können Sie ausgecheckte Dateien überschreiben. Wenn die Funktion nicht aktiviert ist, wird verhindert, dass eine ausgecheckte Datei überschrieben wird. Weitere Details finden Sie im Abschnitt [Ausgecheckte Datei beim Hochladen überschreiben](../install-conf-guide/version-management.md#overwrite-checked-out-file-on-upload) im Artikel zur Versionsverwaltung.


- *Dateien per Drag-and-Drop an einen anderen Speicherort verschieben*: Es wird eine neue Kopie der Datei erstellt und ihr wird außerdem am neuen Speicherort eine neue UUID zugewiesen. Hier entspricht der Dateiname dem ursprünglichen Dateinamen.


**Drag-and-Drop mit Dateinamen basierend auf einem UUID-Muster**

*Datei per Drag-and-Drop am selben Speicherort ablegen*: Sie haben die Möglichkeit, **vorhandene Datei(en) zu überschreiben**.

![](images/uuid-drag-drop-same-location.PNG){width="650" align="center"}

Wenn die Datei überschrieben wird, gibt es keine Änderung am Dateinamen oder an der UUID.

><i>Hinweis: Für die hochgeladene Datei wird eine neue Version erstellt.</i> Diese Meldung wird angezeigt, wenn Ihr Administrator die Funktion **Neue Version für hochgeladene Datei erstellen (create.ver.new.content)** aktiviert. Wenn diese Funktion aktiviert ist, wird eine neue Version für die hochgeladene Datei erstellt. Weitere Informationen finden Sie im Abschnitt [Neue Version für hochgeladene Datei erstellen](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) im Artikel zur Versionsverwaltung.


*Datei per Drag-and-Drop an einem anderen Speicherort ablegen*: Sie haben die Möglichkeit, **vorhandene Datei(en) zu überschreiben**, **Datei(en) an einen neuen Speicherort zu verschieben**.

![](images/uuid-drag-drop-different-location.PNG){width="650" align="center"}

Wenn Sie die Option **Vorhandene Datei(en) überschreiben\(s)** auswählen, ersetzt die hochgeladene Datei die vorhandene Datei am ursprünglichen Speicherort. Die UUID wird nicht erstellt oder geändert.

Wenn Sie die Option **Datei(en) an einen neuen Speicherort** verschieben wählen, wird die vorhandene Datei an den aktuellen Speicherort verschoben und dann mit der hochgeladenen Datei überschrieben. Durch das Verschieben einer Datei an den neuen Speicherort werden keine vorhandenen Verweise von oder auf die Datei beschädigt.

><i>Hinweis: Für die hochgeladene Datei wird eine neue Version erstellt.</i> Diese Meldung wird angezeigt, wenn Ihr Administrator die Funktion **Neue Version für hochgeladene Datei erstellen (create.ver.new.content)** aktiviert. Wenn diese Funktion aktiviert ist, wird eine neue Version für die hochgeladene Datei erstellt. Weitere Informationen finden Sie im Abschnitt [Neue Version für hochgeladene Datei erstellen](../install-conf-guide/version-management.md#create-new-version-for-uploaded-file) im Artikel zur Versionsverwaltung.

## Dateien stapelweise verschieben {#move-files-bulk}

Experience Manager Guides verfügt über das Tool zum Massenverschieben , mit dem ein Administrator einen Ordner mit einer großen Anzahl von Dateien von einem Speicherort an einen anderen verschieben kann. Mit diesem Tool können Dateien innerhalb eines oder mehrerer Ordner einfach in einen anderen Ordner in Ihrem Adobe Experience Manager-Repository verschoben werden. Eines der Hauptmerkmale dieses Tools ist, dass es nicht nur eine große Anzahl von Dateien verschiebt, sondern auch die Verweise auf und von den Dateien, die verschoben werden. Sie können die Anzahl der Dateien, die Sie in Stapeln verschieben können, anpassen, ohne die Authoring- und Publishing-Aufgaben zu beeinträchtigen.

>[!NOTE]
>
> Das Tool zum Massenverschieben funktioniert nur auf Ordnerebene. Wenn Sie einzelne Themen- oder Zuordnungsdateien verschieben möchten, verwenden Sie das reguläre Verschiebe-Tool von der Assets-Benutzeroberfläche von Adobe Experience Manager aus.

Im Folgenden finden Sie einige der Funktionen, die das Tool für die Massenverschiebung bereitstellt:

- Sie können die Anzahl der Dateien anpassen, die in jedem Batch verarbeitet werden sollen. Dazu müssen Sie möglicherweise einige Tests durchführen, bevor Sie eine optimale Zahl erhalten, die Ihr System problemlos verarbeiten kann.
- Autoren- und Veröffentlichungs-Services funktionieren problemlos und ohne Unterbrechung des Verschiebevorgangs.
- Vollständige Kontrolle über das Zeitintervall zwischen nachfolgenden \(Ausführung von\) Batch-Prozessen. Dieses Zeitintervall stellt sicher, dass der Nachbearbeitungsvorgang abgeschlossen ist, bevor der nächste Dateistapel gestartet wird.

- Automatische Verarbeitung von Ordnern mit demselben Namen. Mit dieser Funktion wird sichergestellt, dass Ordner mit demselben Namen, die verschoben werden, nicht überschrieben werden.

- Automatische Handhabung von Verweisen auf und von den Dateien, die verschoben werden.


Beachten Sie die folgenden Punkte, bevor Sie den Batch-Prozess ausführen:

- Wenn Sie Themen verschieben möchten, die derzeit überprüft werden, müssen Sie den Überprüfungsprozess für alle diese Themen schließen, bevor Sie sie verschieben können. Wenn Sie die Prüfungsaufgabe nicht schließen, wird der Überprüfungsprozess unterbrochen.
- Sie dürfen auf dem System immer nur einen Massenverschiebevorgang ausführen. Dadurch wird eine ordnungsgemäße Handhabung von Verweisen auf und von den verschobenen Themen sichergestellt.


Um Dateien stapelweise zu verschieben, führen Sie die folgenden Schritte aus:

1. Klicken Sie oben auf das Adobe Experience Manager-Logo in Select und wählen Sie **Tools**.
1. Select **Handbücher** aus der Liste der Tools.
1. Select die Kachel **Tool für Massenverschiebungen**.
1. Die Seite mit dem Tool für die Massenverschiebung wird je nach Einrichtung angezeigt. Geben Sie die folgenden Details auf der Seite **Tool für die Massenverschiebung** an:

   <details>

   <summary> Cloud Services und On-Premise-UUID-basiertes Dateisystem </summary>

   ![](images/bulk-move-tool-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > Auswahl <img src="images/info-icon.svg" width="25"> in der Nähe eines beliebigen Felds, um weitere Details anzuzeigen.


   - **Suffix zu doppelten Ordnern hinzufügen**: Wenn Sie Ordner mit demselben Namen verschieben, müssen Sie diese Option auswählen. Im vorherigen Screenshot enthält beispielsweise der **Source-Pfad** den Namen der zu verschiebenden Ordner. Der Ordner mit dem Namen „Topic“ ist an zwei verschiedenen Stellen vorhanden - Test-A und Test-B. Wenn Sie diese Option auswählen, werden die Ordner erfolgreich verschoben. Der erste verschobene Ordner erhält den Namen „topic“, der zweite den Namen „topic0“. Der Verschiebungsvorgang fügt den Ordnern mit demselben Namen ein Suffix in der sequenziellen Reihe \(0, 1, 2 usw.) hinzu.

     Wenn Sie Ordner mit demselben Namen verschieben, ohne diese Option auszuwählen, wird der Vorgang mit einer Nachricht abgebrochen.

   - **Source-Pfad(e)**: Geben Sie den Speicherort der Ordner an, die Sie verschieben möchten.

     - Select **Ordner durchsuchen**  <img src="images/browse-folder-icon.svg" width="25">, um das Dialogfeld **Select-Pfad** zu öffnen. Select : Die Ordner, die Sie verschieben möchten, und **Select** auswählen, um den Vorgang abzuschließen. Sie können mehrere Ordner auswählen, die sich an verschiedenen Stellen im Pfad-Browser befinden. Der Pfad der ausgewählten Ordner wird beibehalten, sodass Sie sie beim erneuten Öffnen des Dialogfelds einfach überprüfen oder ändern können.

     - Sie können auch den Quellspeicherort eingeben oder kopieren und einfügen. Drücken Sie die Eingabetaste , um den Ordner zur Liste hinzuzufügen.

       Die ausgewählten Ordner werden zusammen mit ihrem Pfad aufgelistet. Bewegen Sie den Mauszeiger über das Ordner-Tag, um den vollständigen Pfad anzuzeigen.
     - Sie können auch einen beliebigen Ordner entfernen, indem Sie **Entfernen** auswählen <img src="images/remove-folder.svg" width="25"> neben dem Ordner.


   - **Zielpfad**: Geben Sie den Speicherort an, an den Sie die Quellordner verschieben möchten.

     - Select **Ordner durchsuchen** <img src="images/browse-folder-icon.svg" width="25">, um das Dialogfeld „Datei durchsuchen“ zu öffnen. Select : Der Speicherort, an den Sie die Quellordner verschieben möchten. und Select auswählen, um den Vorgang abzuschließen.
     - Sie können den Zielpfad auch eingeben oder kopieren und einfügen.

     Der ausgewählte Ordner wird zusammen mit seinem Pfad im Textfeld angezeigt.


   - Select **Massenverschiebung**.

     Das System beginnt mit dem Verschieben von Dateien vom Quell- zum Zielspeicherort. Nach Abschluss des Vorgangs wird rechts auf der Seite eine Zusammenfassung des Verschiebevorgangs angezeigt.

     ![](images/bulk-move-summary-uuid.png){width="650" align="center"}

   </details>

   <details>

   <summary> On-Premise, nicht-UUID-basiertes Dateisystem </summary>

   ![](images/bulk-move-tool-non-uuid.png){width="650" align="center"}

   >[!TIP]
   >
   > Auswahl <img src="images/info-icon.svg" width="25"> in der Nähe eines beliebigen Felds, um weitere Details anzuzeigen.

   - **Batch-Größe**: Geben Sie die Anzahl der Dateien an, die in einen einzelnen Batch verschoben werden sollen. Die Standardwerte von 50 Dateien.
   - **Ruheintervall (Sekunden)**: Geben Sie die Zeit in Sekunden an, die der Prozess warten soll, bevor der nächste Batch gestartet wird. Während dieses Ruhezeitintervalls werden die Verweise auf und von den verschobenen Dateien vom System korrigiert. Das standardmäßige Schlafintervall beträgt 60 Sekunden.


   - **Suffix zu doppelten Ordnern hinzufügen**: Wenn Sie Ordner mit demselben Namen verschieben, müssen Sie diese Option auswählen. Im vorherigen Screenshot enthält beispielsweise der **Source-Pfad** den Namen der zu verschiebenden Ordner. Der Ordner mit dem Namen „Topic“ ist an zwei verschiedenen Stellen vorhanden - Test-A und Test-B. Wenn Sie diese Option auswählen, werden die Ordner erfolgreich verschoben. Der erste verschobene Ordner erhält den Namen „topic“, der zweite den Namen „topic0“. Der Verschiebungsvorgang fügt den Ordnern mit demselben Namen ein Suffix in der sequenziellen Reihe \(0, 1, 2 usw.) hinzu.

     Wenn Sie Ordner mit demselben Namen verschieben, ohne diese Option auszuwählen, wird der Vorgang mit einer Nachricht abgebrochen.

   - **Verweise ausgecheckter Dateien aktualisieren**: Wenn Sie Ordner verschieben, die ausgecheckte Dateien enthalten, wird empfohlen, diese Option auszuwählen. Wenn Sie diese Option auswählen, werden alle Dateien, die ausgecheckt wurden, gespeichert und mit einer neuen Revision eingecheckt. Diese neue Revision wird dann an den Zielspeicherort verschoben.

     Wenn Sie diese Option nicht auswählen, werden die ausgecheckten Dateien im selben ausgecheckten Status in den Zielordner verschoben. In diesem sich bewegenden Prozess kann es jedoch zu Datenverlust kommen.


   - **Source-Pfad(e)**: Geben Sie den Speicherort der Ordner an, die Sie verschieben möchten.

     - Select **Ordner durchsuchen**  <img src="images/browse-folder-icon.svg" width="25">, um das Dialogfeld **Select-Pfad** zu öffnen. Select : Die Ordner, die Sie verschieben möchten, und **Select** auswählen, um den Vorgang abzuschließen. Sie können mehrere Ordner auswählen, die sich an verschiedenen Stellen im Pfad-Browser befinden. Der Pfad der ausgewählten Ordner wird beibehalten, sodass Sie sie beim erneuten Öffnen des Dialogfelds einfach überprüfen oder ändern können.

     - Sie können auch den Quellspeicherort eingeben oder kopieren und einfügen. Drücken Sie die Eingabetaste , um den Ordner zur Liste hinzuzufügen.

       Die ausgewählten Ordner werden zusammen mit ihrem Pfad aufgelistet. Bewegen Sie den Mauszeiger über das Ordner-Tag, um den vollständigen Pfad anzuzeigen.
     - Sie können auch einen beliebigen Ordner entfernen, indem Sie **Entfernen** auswählen <img src="images/remove-folder.svg" width="25"> neben dem Ordner.


   - **Zielpfad**: Geben Sie den Speicherort an, an den Sie die Quellordner verschieben möchten.

     - Select **Ordner durchsuchen** <img src="images/browse-folder-icon.svg" width="25">, um das Dialogfeld „Datei durchsuchen“ zu öffnen. Select : Der Speicherort, an den Sie die Quellordner verschieben möchten. und Select auswählen, um den Vorgang abzuschließen.
     - Sie können den Zielpfad auch eingeben oder kopieren und einfügen.

       Der ausgewählte Ordner wird zusammen mit seinem Pfad im Textfeld angezeigt.

   - Select **Massenverschiebung**.

     Das System beginnt mit dem Verschieben von Dateien vom Quell- zum Zielspeicherort. Nach Abschluss des Vorgangs wird rechts auf der Seite eine Zusammenfassung des Verschiebevorgangs angezeigt.
     ![](images/bulk-move-summary-non-uuid.png){width="650" align="center"}
</details>

## DITA-Inhalt durchsuchen

Standardmäßig erkennt Adobe Experience Manager keine DITA-Inhalte und bietet daher keinen Mechanismus zum Durchsuchen von DITA-Inhalten in seinem Repository. Experience Manager Guides fügt zusätzlich zu Adobe Experience Manager eine Ebene hinzu, mit der Adobe Experience Manager DITA-Inhalte verstehen und verarbeiten kann. Mit der DITA-Inhaltssuchfunktion in Experience Manager Guides können Sie im Adobe Experience Manager-Repository nach DITA-Inhalten suchen.

>[!NOTE]
>
>Ihr Systemadministrator kann die Suchkomponente **DITA-Element** konfigurieren und dann die Funktion in der Adobe Experience Manager Assets-Benutzeroberfläche verwenden. Weitere Einzelheiten finden Sie im Abschnitt *DITA-Elementsuchkomponente in der Assets-Benutzeroberfläche hinzufügen* unter Installieren und Konfigurieren von Adobe Experience Manager Guides as a Cloud Service.

Mit der Suchfunktion haben Sie folgende Möglichkeiten:

- Suche nach DITA-Inhalten basierend auf einem Elementwert, z. B. `author`= xml
- Suchen nach DITA-Inhalten basierend auf einem Attributwert, z. B. `@platform`= Windows
- Verwenden Sie eine Kombination aus DITA-Element und -Attributwert, z. B. `author`= xml `AND` `@platform`= windows

Führen Sie die folgenden Schritte aus, um im Adobe Experience Manager-Repository nach DITA-Inhalten zu suchen:

1. Öffnen Sie die Assets-Benutzeroberfläche.

1. Wählen Sie in der linken Leiste **Filter** aus.

   ![](images/left-rail-filter.png){width="450" align="center"}

   Die Optionen zum Filtern von Inhalten werden in der linken Leiste angezeigt. Außerdem finden Sie die Filteroption DITA-Element , mit der DITA-Inhalte gefiltert werden können.

   ![](images/dita-element-search.png){width="450" align="center"}

1. *\(Optional\)* Suchen Sie im Feld **Select-Suchordner** nach dem Speicherort, an dem Sie suchen möchten.

1. Geben Sie im Filter **DITA-Element** den **Elementnamen**, das **Attribut** und einen Wert an, nach dem Sie suchen möchten. Um beispielsweise nach Dokumenten zu suchen, die ein `author`-Element von `@type`-Ersteller enthalten, müssen Sie die Informationen angeben, wie im folgenden Screenshot gezeigt:

   ![](images/search-params.png){width="650" align="center"}

   Die im Filter **DITA-Element** eingegebenen Suchkriterien werden oben in der Suchleiste angezeigt. Die Dateien, die den Suchkriterien entsprechen, werden im Bereich **Suchergebnisse** angezeigt.

   Beachten Sie beim Festlegen der Suchkriterien die folgenden Punkte:

   - Um nach einer exakten Phrase zu suchen, geben Sie die Phrase in das Feld Wert innerhalb der Suche nach Anführungszeichen `"`Phrasen`"` ein.
   - Sie können bis zu 3 DITA-Element-Suchkriterien hinzufügen.
   - Wenn Sie mehrere Suchkriterien angeben, werden alle mit der Logik UND kombiniert.
   - Sie können in Ihren Suchkriterien kein Platzhalterzeichen verwenden. Um beispielsweise nach Plattform \(attribute\) mit dem Wert Windows zu suchen, können Sie weder **form noch Fenster angeben.

**Checkout-Statusfilter bei der Suche**

Zusätzlich zum DITA-Elementfilter können Sie mit Experience Manager Guides auch anhand des Checkout-Status nach Inhalten suchen. Dies ist hilfreich, wenn Sie Dateien, die derzeit von Ihnen ausgecheckt sind, schnell herausfiltern und wieder einchecken möchten.

Führen Sie die folgenden Schritte aus, um nach Dateien auf der Grundlage ihres Checkout-Status zu suchen:

1. Öffnen Sie die Assets-Benutzeroberfläche.

1. Select **Filter** in der linken Leiste.
1. Geben Sie Ihren Suchbegriff in die Suchleiste ein.
1. Wenden Sie die erforderlichen Filter über die linke Leiste an.

   Sie können beispielsweise den Filter **Checkout-Status** anwenden, um die ausgecheckten oder eingecheckten Themen anzuzeigen. Sie können diese Liste weiter verfeinern, indem Sie die Person oder Gruppe aus der Liste Ausgecheckt von auswählen.

   Ihr Suchergebnis wird angezeigt.


## Dateien löschen

Das Löschen von Dateien aus dem Adobe Experience Manager-Repository ist eine eingeschränkte Funktion, die von Ihrem Systemadministrator gesteuert wird. Abhängig von den Konfigurationen kann das Löschen von Dateien eingeschränkt sein, wenn sie:

- Ausgecheckt
- Eingehende oder ausgehende Referenzen haben

Sie können Dateien auch nur löschen, wenn Sie zu einer bestimmten Benutzergruppe gehören, die über die Berechtigung zum Löschen von Dateien verfügt.

>[!NOTE]
>
> Weitere Informationen zu den Konfigurationsoptionen zur Dateiverwaltung finden Sie in den Abschnitten *Löschen von ausgecheckten Dateien verhindern* und *Löschen referenzierter Dateien verhindern* in der Adobe Experience Manager Guides as a Cloud Service installieren und konfigurieren.

Wenn Ihr Administrator allen Benutzern die Berechtigung zum Löschen von Dateien erteilt hat, wird beim Löschen von Dateien mit Verweisen die folgende Meldung angezeigt:

![](images/allow_unsafe_delete-force-delete.PNG){width="650" align="center"}

In diesem Szenario können Sie Dateien erzwingen, ohne die eingehenden oder ausgehenden Verweise aus den Dateien zu entfernen.

Wenn die Löschberechtigungen einer bestimmten Benutzergruppe zugewiesen sind, wird auch die obige Meldung für Benutzer angezeigt, die dieser Gruppe angehören. Für andere Benutzer wird jedoch die folgende Meldung angezeigt:

![](images/allow_unsafe_delete_for_delete_assets_group.PNG){width="650" align="center"}

In diesem Szenario dürfen Benutzer keine Dateien löschen, bis alle eingehenden und ausgehenden Verweise entfernt wurden.

## Arbeiten mit Medien und anderen Nicht-DITA-Dateien

Nicht-DITA-Dateien wie Bilder, Multimedia-Dateien, ZIP-Dateien, PDFs und DOCX-Dateien sind ein integraler Bestandteil Ihres Inhalts. Beim Hochladen und Verwalten Ihrer Inhalte müssen Sie möglicherweise auch auf die vorherigen Versionen dieser Dateien verweisen.

Mit Adobe Experience Manager Guides können Sie Nicht-DITA-Dateien in der Vorschau anzeigen, ihren Versionsverlauf anzeigen und Versionsbezeichnungen verwalten. Sie können Versionsbezeichnungen verwenden, um bestimmte Versionen von Dateien für Inhaltsveröffentlichungen und die allgemeine Verwaltung zu identifizieren.

Sie können die Versionen von Nicht-DITA-Dateien über die Assets-Benutzeroberfläche oder direkt über den Editor verwalten.

### Verwenden des Editors

Sie können Nicht-DITA-Dateien direkt im Editor öffnen, um eine Vorschau ihres Inhalts anzuzeigen und ihre Versionen zu verwalten, ohne zur Assets-Benutzeroberfläche zu navigieren.

>[!NOTE]
>
> Nicht-DITA-Dateien wie Bilder, Multimedia-Dateien, ZIP-Dateien, PDFs und DOCX-Dateien werden im Editor in einem nicht bearbeitbaren Modus geöffnet. Sie können ihre Versionen anzeigen und Versionsbezeichnungen verwalten, ihren Inhalt jedoch nicht direkt im Editor ändern.


Führen Sie die folgenden Schritte aus, um den Versionsverlauf und die Kennzeichnungen einer Nicht-DITA-Datei anzuzeigen und zu verwalten:

1. Öffnen Sie den **Editor** und navigieren Sie im Explorer zur erforderlichen Nicht-DITA-Datei.
2. Doppelklicken Sie auf die Datei, um sie im Editor zu öffnen.

   Die Datei wird in einer neuen Registerkarte geöffnet und zeigt die zugehörige Vorschau an.

   >[!NOTE]
   >
   > Für Dateien, die nicht gerendert werden können, wird eine verfügbare Miniaturansicht oder Ausgabedarstellung im Editor angezeigt. Wenn keine Vorschau verfügbar ist, wird eine entsprechende Platzhaltermeldung angezeigt.

   Die aktuellen Versionsinformationen für die ausgewählte Datei werden in der [Symbolleiste](./web-editor-toolbar.md) angezeigt.

   ![](images/version-management-non-dita-files-editor.png){width="650" align="center"}

3. Wählen Sie in der Symbolleiste das Dropdown-Menü **Menü** aus und wählen Sie eine der folgenden Optionen aus:

   - **Versionsverlauf**: Öffnet das Dialogfeld Versionsverlauf, in dem Sie die verfügbaren Versionen der Datei zusammen mit den zugehörigen Beschriftungen und Kommentaren anzeigen können. Sie können Versionen vergleichen und zu einer früheren Version zurückkehren.

   - **Versionsbezeichnung**: Öffnet das Dialogfeld Versionsbezeichnung , in dem Sie eine Version aus der Dropdown-Liste auswählen und die zugehörigen Bezeichnungen anzeigen können. Sie können Versionsbezeichnungen mithilfe der verfügbaren Optionen hinzufügen oder aktualisieren. Das Dialogfeld zeigt auch eine Vorschau der ausgewählten Dateiversion an, sofern verfügbar.

   Weitere Informationen finden Sie in der [Symbolleiste im Editor](./web-editor-toolbar.md#menu-dropdown) in den Abschnitten Versionsverlauf und Versionsbezeichnungen.

4. Nehmen Sie die erforderlichen Änderungen an den Versionskennzeichnungen vor oder überprüfen Sie die Versionsinformationen.

### Verwenden der Assets-Benutzeroberfläche

Führen Sie die folgenden Schritte aus, um den Versionsverlauf einer Nicht-DITA-Datei anzuzeigen:

1. Greifen Sie in der **Assets-Benutzeroberfläche** auf die Datei zu.
1. Select : Die Datei, für die Sie den Versionsverlauf anzeigen möchten.
1. Wählen Sie in der linken Leiste **Versionsverlauf** und wählen Sie eine Version aus.
1. Sie können auch die Miniaturansichten der verschiedenen Versionen unter Versionsverlauf anzeigen.

   Beispielsweise wird die für eine Bilddatei verfügbare Versionsverwaltungsoption wie folgt angezeigt:

   ![](images/media-version-history-icon.png){align="center"}

   Ebenso wird die Versionsverwaltungsoption für eine PDF-Datei wie folgt angezeigt:

   ![](images/pdf-version-management.png){align="center"}

1. Wählen Sie aus den aufgelisteten Versionen die Version aus, die Sie als Basisversion verwenden möchten, und wählen Sie **Vorschauversion** aus. Die Vorschau der ausgewählten Version wird im Fenster Versionsvorschau angezeigt.

   ![](images/media-version-preview.png){width="650" align="center"}

Sie können die Versionsbeschriftungen der Datei auch über das Bedienfeld Versionsverlauf verwalten.





**Übergeordnetes Thema:**&#x200B;[&#x200B; Inhalt verwalten](authoring.md)
