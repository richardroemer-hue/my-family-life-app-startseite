# my-family-life-app-startseite

Startseite der My Family Life App: der Blick auf einen Tag.

`index.html` ist die ganze Seite. Sie läuft als Artefakt in Claude und zeigt

- die wichtigsten Aufgaben des Tages aus allen Bereichen (aus der Datenbank des Artefakts, Sammlungen `tage` und `haken`),
- die Termine des Tages aus Google Kalender,
- das Wetter am gewählten Ort (Vorgabe Delbrück), das Claude im Web sucht und das in der Sammlung `wetter` zwischengespeichert wird,
- die fälligen Aufgaben aus Todoist,
- Links in die einzelnen Bereiche.

Oben rechts lässt sich die Farbwelt wählen: Standard, Beratung lokale KI (Elfenbein, Nachtblau, Kupfer) oder Dunkel. Ort und Farbwelt liegen in der Sammlung `einstellungen`.

Die Seite enthält keine Aufgaben, Termine oder Zugangsdaten. Alle Inhalte kommen erst beim Öffnen aus der Datenbank und über die Konnektoren des angemeldeten Kontos. Außerhalb von Claude bleibt sie deshalb leer.
