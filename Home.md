Welcome to the digi-gt wiki!

Die folgenden Hinweise beschreiben den Umgang mit Ergebnissen aus eScriptorium an der Universitätsbibliothek Mannheim.

## PAGE-Export aus eScriptorium für Ground Truth

Die in eScriptorium manuell erzeugten bzw. korrigierten Volltexte können von dort im PAGE XML-Format in einer ZIP-Datei exportiert werden.
Diese ZIP-Datei holt man z. B. mit `wget` oder `curl` und entpackt sie.
Die Namenskonvention für die einzelnen Dateien, die eCriptorium verwendet, entspricht nicht unserem gewünschten Namensschema, bei dem PAGE-Dateien den gleichen Basisnamen wie die zugehörigen Bilddateien haben sollen.
Deshalb ist eine Umbenennung notwendig:

```
# Leerzeilen entfernen.
perl -i -ne "tr|\r||d; next if /^\s*$/;print" *.xml
# PPN wählen (Beispiel, anzupassen).
ppn=477366015
# Dateien umbenennen.
for i in $(ls *.xml | sort -n | sed "s/_.*//"); do mv -v ${i}_*xml ${ppn}_$(printf %04u $(expr $i + 1)).xml; done
# Links zu Bilddateien korrigieren.
for f in *.xml; do i=$(echo $f|sed 's/.*_//'|sed s/.xml//); perl -pi -e "s,externalRef=.*jpg.,externalRef=\"https://digi.bib.uni-mannheim.de/fileadmin/digi/${ppn}/default/${ppn}_${i}.jpg\"," $f; done
# Namen der Bilddateien korrigieren.
for f in *.xml; do i=$(echo $f|sed 's/.*_//'|sed s/.xml//); perl -pi -e "s,imageFilename=.*jpg.,imageFilename=\"${ppn}_${i}.jpg\"," $f; done                
```

## ALTO-Export aus eScriptorium und Verwendung für Präsentation

Die in eScriptorium automatisiert erzeugten Volltexte können von dort im ALTO XML-Format in einer ZIP-Datei exportiert werden.
Diese ZIP-Datei holt man z. B. mit `wget` oder `curl` auf den Digitalisierungsserver und entpackt sie dort.
Alt Verzeichnisname wählen wir `kraken` (für die OCR-Software, mit der die Volltexte erzeugt wurden).
Beispiel: https://digi.bib.uni-mannheim.de/fileadmin/digi/477366015/kraken/.

Ein eventuell bereits vorhandenes Verzeichnis `alto` mit Volltexten von ABBYY Finereader verschieben wir nach `abbyy/alto`.
Beispiel: https://digi.bib.uni-mannheim.de/fileadmin/digi/477366015/abbyy/alto/.

Jetzt kann ein neues Verzeichnis `alto` angelegt und befüllt werden.
Wichtig ist auch, die ALTO-Dateien lesbar zu machen.
Außerdem entfernen wir überflüssige Leerzeilen in den ALTO-Dateien:

```
ppn=477366015
mkdir alto
cd alto
for i in $(ls ../kraken | sort -n | sed s/_.*//); do ln -svf ../kraken/${i}_*xml ${ppn}_$(printf %04u $(expr $i + 1)).xml; done
chmod +r ../kraken/*.xml
perl -i -ne "tr|\r||d; next if /^\s*$/;print" *.xml
```

Das Ergebnis ist dann mit den neu installierten Volltexten abrufbar, für das Beispiel unter http://digi.bib.uni-mannheim.de/urn/urn:nbn:de:bsz:180-digad-22717.