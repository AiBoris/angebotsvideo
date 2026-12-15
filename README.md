# Angebotsvideo

Der Skill baut aus einem Angebot und einem Video-Link einen kompletten HTML-Block für [Sendr](https://sendr.cello.so/s0xjHXOogu0) (Custom Embed). Das Video nimmt der Nutzer in seinem eigenen Tool auf.

Läuft mit Claude (claude.ai, Claude Code), Codex, Cursor, Gemini CLI, Windsurf und anderen Agenten, die das SKILL.md-Format lesen.

## Was der Block enthält

1. Logo (optional), persönlicher Gruss, Subtitel und Video (YouTube, Vimeo, Loom oder Google Drive)
2. Schlanker Einstieg mit Kennzahlen, danach Ablauf, Nutzen, Leistungen, Varianten mit Preis-Umschalter und häufige Fragen, jeder Punkt in 2 bis 4 Sätzen erklärt
3. PDF zum Download mit Vorschau: per öffentlichem Link (z. B. Dropbox, OneDrive, iCloud, eigene Webseite oder Google Drive) oder als Platzhalter
4. Call-to-Action: Anruf, E-Mail, Termin oder Link
5. Kontaktzeile, Impressum und Datenschutz des Absenders

Optional personalisiert der Skill den Block mit der Webseite des Kunden, einer Zusammenfassung des Angebotsmeetings oder dem Link zum Meeting-Protokoll (z. B. tl;dv). Der Code ist auf Sendr abgestimmt: nur ASCII, passt seine Höhe selbst an, unter 60 KB.

## Was du erwarten kannst

Du bekommst einen fertigen HTML-Block, den du in Sendr einfügst. Dein Angebot steht damit nicht nur im PDF, sondern ist mit Video, Ablauf, Nutzen und Preisen übersichtlich auf einer Seite. Die Entscheidung bleibt beim Empfänger, er hat aber alle Infos an einem Ort und hört deine Erklärung dazu.

| | Schnelle Variante | Beste Variante |
| --- | --- | --- |
| Video | spontan mit Webcam oder Handy | mit gutem Licht, Mikrofon und kurzem Stichwortzettel |
| Angebot | Text oder Stichworte | fertiges PDF als Link |
| Personalisierung | ohne | Webseite des Empfängers und Zusammenfassung des Angebotsmeetings |
| Auftritt | Standardfarben | Logo und Markenfarben im Profil |

## Installation

Claude (claude.ai): [angebotsvideo.zip](https://github.com/AiBoris/angebotsvideo/raw/download/angebotsvideo.zip) herunterladen und unverändert auf der Skills-Seite von claude.ai hochladen (vorher unter Einstellungen > Funktionen «Artefakte» und «Dateien erstellen und bearbeiten» einschalten). Bitte nicht «Code > Download ZIP» verwenden: Dieses Paket enthält das ganze Repo und lässt sich nicht als Skill hochladen.

Claude Code, Codex, Cursor, Gemini CLI, Windsurf:

```bash
npx skills add AiBoris/angebotsvideo --global --copy --all
```

## Voraussetzungen

1. Ein Konto bei [Sendr](https://sendr.cello.so/s0xjHXOogu0) zum Veröffentlichen

Google Drive brauchst du nicht. Beim ersten Einsatz legt der Skill die Datei `angebotsvideo-profil.md` an: mit Google Drive im Ordner «Angebotsvideo», in Claude Code im Arbeitsordner, in einem claude.ai-Projekt als Projektdatei. Ohne das gibt er dir den Profiltext zum Kopieren aus, den du beim nächsten Mal einfügst. Darin stehen Name, Firma, Logo (URL oder hochgeladene Datei), Farben, Kontakt sowie die Links zu Impressum und Datenschutz. Danach fragt er nur noch die Angaben zum jeweiligen Angebot ab.

## Variante mit Webcam-Video aus Sendr

Du nimmst das Video lieber direkt in der Sendr Chrome Extension auf? Dafür gibt es den Skill [Angebotsvideo via Sendr DE](https://github.com/AiBoris/angebotsvideo-sendr).

## Lizenz

[CC BY 4.0](LICENSE) · Skill präsentiert von [Boris Tomasi](https://boristomasi.com)

## Brauchst du Unterstützung?

Im [Videoselling Club](https://askboristomasi.com/skool-de) gibt es:

- 1:1-Support bei der Einrichtung
- weitere Skills und Tipps
- einen Done-for-You-Service

Du kannst kostenlos Mitglied werden.
