Das ConstructrCMS Cache-System beschleunigt die Auslieferung Ihrer Internetseiten. Es wird eine komplette statische HTML-Kopie Ihrer Internetseiten vorgehalten. Diese werden anstelle einer dynamischen Internetseite mit einem Geschwindigkeitsvorteil angezeigt.

Das Cache-System funktioniert vollkommen automatisch - beim Anlegen einer neuen Seite/Inhaltes (oder bearbeiten) wird der Cache vollkommen automatisch aktualisiert. Selbstverständlich können Sie das Cache-System auch vollkommen abstellen. Hierzu müssen Sie die Datei index.php in der zentralen Serverstruktur editieren.

<img src="http://blog.phaziz.com/wp-content/uploads/2015/08/Bildschirmfoto-2015-08-07-um-12.58.36.png" alt="ConstructrCMS - index.php" width="378" height="191" class="aligncenter size-full wp-image-824" />

Diese Funktion abzustellen, macht aber wenig Sinn, weil Ihre Internetseiten dadurch merklich langsamer im Webbrowser angezeigt werden.

Möchten Sie das automatische Cache-System dennoch ausschalten, editieren Sie bitte Zeile 25 (Achtung dieser Wert kann sich verändern) - dort finden Sie den Eintrag <em><strong>"$APP->set('CONSTRUCTR_CACHE',true);"</strong></em>. Ändern Sie den Wert "true" auf "false", ist das Caching deaktiviert.

<img src="http://blog.phaziz.com/wp-content/uploads/2015/08/Bildschirmfoto-2015-08-07-um-12.59.53.png" alt="ConstructrCMS - Cache deaktivieren" width="1015" height="499" class="aligncenter size-full wp-image-825" />

<em><strong>ACHTUNG: Bitte tun Sie dies nur, wenn Sie mit einem Editor und FTP sicher umgehen können - ein Fehler in dieser Datei und die gesamten Internetseiten können nicht mehr fehlerfrei dargestellt werden - auch sollten Sie von weiteren Änderungen an dieser Datei "index.php" unbedingt absehen!</strong></em>