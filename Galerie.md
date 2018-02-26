Dieses Feature ist ein sogenannter Shortcode. Es ermöglicht das einfache Einfügen einer Galerie.

# Anwendung

Zuerst ist ein Ordner in `/site/static/img/gallery/` zu erstellen. Es empfiehlt sich einen aussagekräftigen Namen zu verwenden, der ohne Umlaute auskommt.  
In diesen können nun alle Bilder für die Galerie gespeichert werden.

An der Stelle, an der sich die Galerie später befinden soll, ist dieser Code einzufügen (funktioniert in `*.md` und `*.html`):
```
{{< gallery ordner >}}
```
"ordner" ist durch den Namen des angelegten Ordners (wie oben beschrieben) zu ersetzen.

## Beschriftung

Optional können Bildbeschreibungen hinzugefügt werden. Der Text wird in der Datei `/site/data/gallery.yml` abgespeichert.
```yaml
ordner:
  - bild: "foo.jpg"
    desc: "Das ist die Beschreibung"
  - bild: "bar.jpg"
    desc: "Das ist eine weitere"
```
"ordner" ist der Name der Galerie bzw. des Ordners, in dem die Bilder liegen. "foo.jpg" und "bar.jpg" sind die Namen der Bilddateien, die mit dem Text in der folgenden Zeile beschriftet werden sollen.  
Wird eine weitere Galerie beschriftet, verwendet man dieselbe Vorgehensweise und man fügt die neue Liste darunter oder darüber ein. z.B.:
```yaml
ordner:
  - bild: "foo.jpg"
    ...

ordner2:
  - bild: "foo2.jpg"
    ...
```