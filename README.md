# Angebotsvideo

Zwei Skills für KI-Agenten:

1. **angebotsvideo**: komplette Angebotsseite mit eingebettetem Video, PDF, Chatbot und CTA.
2. **angebotsvideo-sendr**: HTML-Block, der das Angebot visuell aufbereitet. Das Video entsteht per Webcam in der Sendr Chrome Extension, der Block kommt ins HTML-Feld derselben Extension.

## angebotsvideo

Ein Skill für KI-Agenten, der aus einem Angebot eine eigene Angebotsseite baut: Video oben, das Angebot als PDF direkt im Browser darunter, ein Chatbot für Fragen zum Angebot daneben und ein frei belegbarer Call-to-Action-Button. Das Ergebnis ist ein vollständiger HTML-Code, bereit für einen HTML-Block in [Sendr](https://sendr.cello.so/s0xjHXOogu0).

Läuft mit Claude (claude.ai, Claude Code), Codex, Cursor, Gemini CLI, Windsurf und anderen Agenten, die das SKILL.md-Format lesen.

## Was die Seite enthält

1. Video aus YouTube, Vimeo, Loom oder Google Drive
2. Angebot als PDF, im Browser lesbar und herunterladbar
3. Chatbot von [vidlyz](https://vidlyz.com/) für Fragen zum Angebot
4. Call-to-Action: Anruf, E-Mail, Termin oder Link
5. Kontaktzeile, Impressum und Datenschutz des Absenders

## Installation

Claude (claude.ai): Ordner `angebotsvideo` als ZIP packen und unter Einstellungen > Fähigkeiten > Skills hochladen.

Claude Code, Codex, Cursor, Gemini CLI, Windsurf:

```bash
npx skills add AiBoris/angebotsvideo --global --copy --all
```

## Voraussetzungen

1. Google-Drive-Verbindung im Agenten (für das PDF und die Profil-Datei)
2. Ein Chatbot in [vidlyz](https://vidlyz.com/) und dessen Embed-Code
3. Ein Konto bei [Sendr](https://sendr.cello.so/s0xjHXOogu0) zum Veröffentlichen

Beim ersten Einsatz legt der Skill die Datei `angebotsvideo-profil.md` im Drive-Ordner «Angebotsvideo» an. Darin stehen Name, Firma, Logo, Farbe, Kontakt sowie die Links zu Impressum und Datenschutz. Danach fragt er nur noch die Angaben zum jeweiligen Angebot ab.

## angebotsvideo-sendr

Ablauf:

1. Angebot an die KI geben, sie baut den HTML-Block.
2. In der Sendr Chrome Extension ein Video mit der Webcam aufnehmen.
3. Den HTML-Block in das HTML-Feld der Extension einfügen.
4. Die URL der Sendr-Seite in E-Mail oder Nachricht einfügen.

Nutzt dieselbe Profil-Datei wie «angebotsvideo». vidlyz ist optional (ein allgemeiner Bot, Embed-Code im Profil).

Installation: wie oben, mit `AiBoris/angebotsvideo@angebotsvideo-sendr` bei `npx skills add`.

## Lizenz

[CC BY 4.0](LICENSE) · Skill präsentiert von [Boris Tomasi](https://boristomasi.com)
