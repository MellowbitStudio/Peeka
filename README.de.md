# Peeka

**Ultimate Quick Look App**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · Deutsch · [Français](README.fr.md) · [Español](README.es.md)

Peeka ist eine native macOS-App für entwicklerfreundliche Dateivorschauen im Finder. Wähle eine unterstützte Datei und drücke die **Leertaste**, um App-Pakete, hervorgehobenen Quellcode, strukturierte Daten, SQLite-Schemata und Archivlisten anzusehen.

[Im App Store laden](https://apps.apple.com/app/peeka-ultimate-quicklook-app/id6813012289) · [Website](https://mellowbit.studio/peeka) · [Problem melden](https://github.com/MellowbitStudio/Peeka/issues) · [Datenschutz](https://mellowbit.studio/peeka/privacy/)

Erfordert **macOS 14 oder neuer**; die Darstellung von Mermaid-Diagrammen erfordert **macOS 14.4+** und Pro. Verfügbar auf **Englisch, vereinfachtem und traditionellem Chinesisch, Japanisch, Koreanisch, Deutsch, Französisch und Spanisch**.

**Peeka 0.2.3 hat die Prüfung für den Mac App Store bestanden.**

**Peeka 0.2.2 ist die zuletzt für TestFlight freigegebene Version.** [An TestFlight teilnehmen](https://testflight.apple.com/join/5jM8yxDB).

## Funktionen

Diese Funktionen sind in Version 0.2.3 verfügbar. Die Änderungen seit 0.2.1 stehen unter [Neu in 0.2.3](#neu-in-023).

- Kompatible MP3-, M4A-, WAV-, FLAC-, Ogg- und andere gängige Audiodateien direkt im Finder abspielen, mit Positionswahl, Lautstärke und Stummschaltung. Peeka Pro ergänzt kompatibles WMA und DTS-Core-Rohdaten.
- Peeka Video Decoder unterstützt neben HEVC (hev1) jetzt auch H.264 (avc3) und 8-Bit-FFV1 mit 4:2:0 in kompatiblen MP4-Dateien. Die kostenlose Medienerweiterung lässt sich ab macOS 15 aktivieren.
- Die Videowiedergabe bevorzugt verfügbare Hardware-Dekodierung und wechselt bei Bedarf zur Software. Rückwärtssprünge in bestimmten avc3-Videos wurden korrigiert.
- Das Audio-Layout und der Wechsel zwischen Mediendateien wurden verbessert. Lokalisierte Bedienungshilfen und die Aktualisierung des Pro-Kaufstatus wurden überarbeitet.
- **Mermaid:** Eigenständige Diagramme und Diagramme in Markdown mit Quellansicht sowie Vektorzoom und Schwenken anzeigen. Die grafische Darstellung erfordert Pro und macOS 14.4+; eingezäunter Mermaid-Quelltext in Markdown bleibt kostenlos.
- **Logs und Absturzberichte:** Hervorgehobener Quelltext von Logs, Android Logcat und Absturzberichten ist kostenlos. Pro ergänzt Zusammenfassungen und strukturierte Details erkannter Inhalte innerhalb festgelegter Grenzen.
- **DMG und flache PKG:** Metadaten sowie Namen und Symbole eingebetteter Apps innerhalb festgelegter Prüfgrenzen ansehen, ohne Images einzubinden oder Pakete zu installieren.
- **Strukturierte Daten:** Für JSON, YAML, TOML und INI zwischen Quelle, Gliederung und Mindmap wechseln. Strukturen auf- und zuklappen, Mindmaps per Trackpad verschieben und zoomen.
- **SQLite:** Datenbankübersichten und Tabellenstrukturen kostenlos ansehen. Pro ergänzt schreibgeschützte Datensatzseiten und Vorschauen des BLOB-Anfangs.
- **Archive:** Unterstützte Archivlisten ohne Entpacken auf die Festplatte durchsuchen; Listen- und Spaltenansicht zur Ordnernavigation.
- **Lokale Verarbeitung:** Dateiinhalte und Metadaten werden auf deinem Mac verarbeitet. Ein Peeka-Konto ist nicht erforderlich.

## Unterstützte Formate

| Kategorie | Kostenlose Vorschauen | Zusätzliche Funktionen mit Peeka Pro |
| --- | --- | --- |
| Android-Pakete | APK und AAR-Übersicht im APK-Stil | AAB, APKS, XAPK, APKM; begrenzte Zusammenfassungen von Berechtigungen, Signierung und Manifestdaten, soweit verfügbar |
| Apple-Pakete | IPA, APP, APPEX; Metadaten von DMG / flachen PKG und begrenzte Informationen zu eingebetteten Apps | XCArchive, XCFramework, Framework, dSYM, Bereitstellungsprofile, dylib, verfügbare Signierungsmetadaten, Komponenten, verknüpfte Abhängigkeiten und Datenschutzdeklarationen |
| Xcode / Swift Package | Basisübersichten und Source für eigenständige Textdateien | verfügbare deklarierte Build-Einstellungen, Abhängigkeiten und Scheme-Parameter |
| Quellcode | 205 Offline-Lexikprofile für Sprachen, Vorlagen, Shader, Buildskripte und Konfigurationen; SQL, Diff / Patch, Protobuf, GraphQL | — |
| Dokumente und Konfiguration | Markdown, JSON / JSONL / NDJSON, XML, YAML, TOML, INI, properties, EditorConfig, plist und verwandte Apple-Konfigurationen, CSV / TSV, TXT / TEXT als Klartext; dotenv nur mit Schlüsselnamen | — |
| Medien | Wiedergabe gängiger Audioformate. Kostenlose MP4-Zusatzdecodierung ab macOS 15 | Wiedergabe kompatibler WMA-Dateien, DTS-Core-Rohdaten und lokaler Videos wie MKV, WebM und AVI |
| Mermaid | Hervorgehobener Mermaid-Quelltext in Markdown-Codeblöcken | Eigenständige `.mmd` / `.mermaid` und Diagramme in Markdown (macOS 14.4+) |
| Logs und Berichte | Hervorgehobener Quelltext von `.log` / `.out` / `.trace`, `.crash`, `.ips` und erkannten JSONL-/NDJSON-Logs | Begrenzte Zusammenfassungen und strukturierte Details, einschließlich Android-Logcat-/Android-Studio-Layouts |
| Datenbanken | SQLite-Übersichten und Tabellenstrukturen (`.sqlite`, `.sqlite3`, `.db`, `.db3`, `.s3db`, `.sdb`) | Schreibgeschützte Datensatzseiten und BLOB-Anfangsvorschauen |
| Archive | Apple Archive, ZIP / `.skill`, TAR, TAR.GZ / TGZ, GZ-Metadaten, JAR-/WAR-Dateilisten | Unterstützte 7z-Listen und JAR-/WAR-Manifestdetails |

Die Verfügbarkeit hängt vom Inhalt und davon ab, ob macOS Peekas Erweiterung auswählt. Für TypeScript `.ts` / `.mts`, dotenv, AAR, TXT / TEXT, IPS und manche plist-/CSV-Dateien gelten bekannte Einschränkungen bei Anbieterwahl oder Zuordnung. Die Strukturansichten für YAML und TOML unterstützen begrenzte Syntaxteilmengen. TXT / TEXT bleibt Klartext ohne automatische Log- oder Dokumenterkennung.

## Neu in 0.2.3

- Peeka Pro spielt kompatible lokale MKV-, WebM-, AVI- und weitere Videos mit Steuerung für Position, Lautstärke und Stummschaltung ab. Das Leertastenfenster spielt automatisch, die Spaltenvorschau beginnt beim ersten Bild in Pause.
- Kostenlose zusätzliche HEVC-Dekodierung (hev1) für kompatible MP4-Dateien ab macOS 15, aktivierbar unter Medienerweiterungen.
- Vorschauformate lassen sich gruppenweise ein- oder ausschalten. Der Medienbereich zeigt Codec-Beispiele und die Hilfe erläutert Einrichtung und Kompatibilität.
- Mermaid-Diagramme werden beim Einpassen zentriert. TypeScript-Hervorhebung für .ts und .mts bleibt kostenlos.

[Versionshinweise zum Mac App Store](https://mellowbit.studio/de/peeka/release-notes/)

## Erste Schritte

1. Peeka aus dem [Mac App Store](https://apps.apple.com/app/peeka-ultimate-quicklook-app/id6813012289) laden oder auf der [Website](https://mellowbit.studio/peeka) mehr erfahren.
2. Peeka nach der Installation starten und der Einrichtung folgen. Bei Bedarf die Quick-Look-Erweiterung in den **Systemeinstellungen** aktivieren.
3. Prüfen, ob das gewünschte Format in Peekas Formatliste aktiviert ist.
4. Im **Finder** eine unterstützte Datei wählen und die **Leertaste** drücken.

Nach Änderungen an Formatschaltern oder dem Freischalten von Pro die Quick-Look-Vorschau schließen und erneut öffnen. Die Haupt-App bietet Einrichtungshilfe, Formatschalter, Einstellungen und Kaufoptionen; Dateivorschauen erscheinen im Finder.

Die Haupt-App bietet Formatsuche und separate Schalter für Quellsprachen. Siehe die [Funktionsreferenz (Englisch)](skills/peeka/references/features-and-plans.md) und die [Fehlerbehebung (Englisch)](skills/peeka/references/troubleshooting.md).

## Peeka Pro

Vorschauen für gängige Formate sind kostenlos. **Peeka Pro** ist ein optionaler **einmaliger In-App-Kauf**, **ohne Abonnement oder Kosten pro Vorschau**, der die oben aufgeführten zusätzlichen Formate und Details freischaltet.

Kaufe Pro oder stelle den Kauf unter **Einstellungen → Peeka Pro** wieder her. Maßgeblich ist der lokale Preis, den Apple StoreKit in der App anzeigt.

Für einige Vorschauen gelten Grenzen:

- SQLite zeigt maximal **100 Zeilen** pro Seite bei einem Anzeigebudget von **1 MiB**. BLOB-Vorschauen lesen höchstens die ersten **4 KiB**. Peeka bearbeitet oder wartet keine Datenbanken.
- Signierungsmetadaten beschreiben verfügbare Informationen und bestätigen keine Signaturgültigkeit.
- Log- und Berichtsquellen sowie Details sind begrenzt; Statistiken beziehen sich auf den eingelesenen Vorschauabschnitt. Strukturierte IPS-Unterstützung gilt für Standard-Absturzberichte (309), ohne Symbolikation.
- Der integrierte Offline-Renderer Pele unterstützt 20 Mermaid-Diagrammfamilien. Nicht unterstützte Syntax, Direktiven oder Ressourcenüberschreitungen führen zu hervorgehobenem Quelltext mit Begründung.
- Pro kann unterstützte Solid-7z-Layouts mit einem Coder auflisten. Verschlüsselte Header, Filterketten oder nicht unterstützte Varianten können scheitern. Archivlisten sind begrenzt und bei großen Archiven möglicherweise unvollständig.

Ressourcen- und Kompatibilitätsgrenzen gelten für kostenlose und Pro-Vorschauen.

## KI-Agenten-Skill

Der öffentliche [`peeka`-Skill (Englisch)](skills/peeka/SKILL.md), Version **0.2.3**, hilft Codex, Claude Code und anderen kompatiblen Agenten bei Installation, unterstützten Formaten, kostenlosen und Pro-Funktionen, Vorschauschaltern und Fehlerbehebung.

Nach der Veröffentlichung im Standardbranch dieses Repositorys installieren mit:

```sh
npx skills add MellowbitStudio/Peeka --skill peeka
```

Der Skill enthält [Preview Doctor](skills/peeka/references/preview-doctor.md) für Python 3.9+: Dateitypdiagnose, mögliche Vorschauanbieter, zeitlich begrenzte Protokollanalyse und rückgängig machbare Erweiterungsänderungen. Bei unterstützten Formaten bevorzugt der Agent Peeka und aktiviert den passenden Formatschalter direkt. Er erklärt erforderliche Pro-Funktionen; die endgültige Kaufbestätigung erfolgt durch dich. Für andere Formate recherchiert die KI Lösungen. Ungelöste Probleme erhalten einen bereinigten GitHub-Entwurf, der erst nach Bestätigung eingereicht wird. Ohne ausreichende Belege bleibt der tatsächliche Anbieter unbestätigt.

Das installiert den Agenten-Skill; die App separat aus dem Mac App Store laden. Agentenauswahl, globale Installation und lokale Tests beschreibt die [Installationsanleitung (Englisch)](skills/README.md). Desktopaktionen benötigen lokale Werkzeuge; Apple-Account-Anmeldung und Kaufbestätigung übernimmst du selbst. Agenten antworten in deiner Sprache.

## Feedback und Support

Für Fehler oder Funktionswünsche ein [Issue öffnen](https://github.com/MellowbitStudio/Peeka/issues). Bitte macOS- und Peeka-Version, Dateiformat, Schritte zur Reproduktion und erwartetes Verhalten angeben. Ein Screenshot oder eine kleine Beispieldatei ohne vertrauliche Daten hilft bei der Diagnose.

E-Mail: [support@mellowbit.studio](mailto:support@mellowbit.studio).

## Über dieses Repository

Dieses öffentliche Produkt- und Feedback-Repository für Peeka wird von [Mellowbit Studio](https://mellowbit.studio/peeka) gepflegt und enthält Produktinformationen und öffentliche Dokumentation. **Der Quellcode der App ist nicht enthalten.**
