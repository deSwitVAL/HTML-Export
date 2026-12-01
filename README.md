#Seite als HTML speichern

Ein Bookmarklet, das die gerade geöffnete Webseite mit einem Klick als .html-Datei herunterlädt. Die Bilder werden dabei direkt in die Datei eingebettet, sodass sie auch ohne Internetverbindung angezeigt werden.

Ein Bookmarklet ist ein Lesezeichen, das statt einer Adresse ein kleines JavaScript enthält. Es läuft in jedem gängigen Browser (Chrome, Brave, Edge, Firefox, Safari) und braucht keine Erweiterung und keine Installation.

Funktionen
Ein Klick genügt: Die Seite landet als .html-Datei im Download-Ordner.
Bilder werden eingebettet: Jedes Bild wird heruntergeladen und als Data-URL in die Datei geschrieben.
Zweiter Versuch bei Problemen: Klappt der Download eines Bildes nicht, liest das Skript es aus der bereits angezeigten Seite aus (über ein Canvas).
Gespeichert wird, was du siehst: Gesichert wird der aktuelle Stand der Seite, also auch Inhalte, die nachträglich per JavaScript geladen wurden.
Eindeutige Bildquelle: Andere Bildgrößen und Formate (srcset, <picture>) und Lazy-Loading-Attribute werden entfernt, damit immer das eingebettete Bild angezeigt wird.
Links und Styles funktionieren weiter: Ein <base>-Eintrag mit der Original-Adresse sorgt dafür, dass relative Links und Stylesheets weiter auf die Originalseite zeigen.
Sinnvoller Dateiname: Der Name kommt vom Seitentitel. Zeichen, die in Dateinamen nicht erlaubt sind, werden durch _ ersetzt.
Rückmeldung bei Fehlern: Konnten Bilder nicht eingebettet werden, zeigt eine Meldung, wie viele es waren.
Installation
Blende die Lesezeichenleiste ein: Strg + Umschalt + B (Mac: Cmd + Umschalt + B).
Leg ein neues Lesezeichen an, z. B. über den Lesezeichen-Manager (Strg + Umschalt + O) → ⋮ → Neues Lesezeichen hinzufügen.
Name: Als HTML speichern
- Füge als URL den folgenden Code ein.
- Speichern. Das Lesezeichen erscheint in der Lesezeichenleiste.
Hinweis: Den Code nicht in die Adressleiste einfügen. Viele Browser entfernen dort beim Einfügen das javascript: am Anfang. Er gehört ins URL-Feld des Lesezeichens.

Benutzung
Öffne die Webseite, die du speichern möchtest.
Am besten scrollst du einmal ganz nach unten, damit Bilder, die erst beim Scrollen laden, auch wirklich geladen sind.
Klicke auf das Lesezeichen. Solange das Skript arbeitet, steht im Tab-Titel „Speichere Bilder ...“.
Die Datei liegt danach in deinem Download-Ordner.
Alternative: Entwicklerkonsole
Auf Seiten, die Bookmarklets blockieren, kannst du den Code auch direkt ausführen. Öffne die Konsole (F12 → Konsole) und füge den Code ohne das javascript: am Anfang ein. Chrome und Brave verlangen beim ersten Mal, dass du vorher allow pasting eintippst.

Einschränkungen
Bilder von fremden Servern ohne CORS-Freigabe lassen sich aus Sicherheitsgründen nicht einbetten. Sie verweisen weiter auf ihre Original-Adresse und fehlen offline.
CSS, Schriftarten und Hintergrundbilder werden nicht eingebettet. Sie werden über die Original-Adresse nachgeladen und fehlen offline.
Skripte der Originalseite bleiben in der Datei und laufen beim Öffnen erneut. Das kann die gespeicherte Seite verändern.
Manche Seiten blockieren Bookmarklets durch ihre Content Security Policy (z. B. GitHub). Dann passiert beim Klick nichts.
Videos, iframes und Inhalte im Shadow DOM werden nicht mitgespeichert.
Für vollständig eigenständige Offline-Kopien eignet sich die Browser-Erweiterung SingleFile. Als Erweiterung hat sie mehr Rechte als ein Bookmarklet.

Datenschutz
Das Skript läuft vollständig lokal im Browser. Es sendet keine Daten an fremde Server. Es lädt nur die Bilder der Seite erneut, die der Browser ohnehin schon angezeigt hat.

