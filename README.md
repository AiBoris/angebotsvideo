# Angebotsvideo

Zwei Skills für KI-Agenten, beide bewusst schlank gehalten:

1. **angebotsvideo**: ein interaktiver HTML-Block mit Gruss, Video, Angebot, PDF und CTA, fertig für einen Sendr-HTML-Block.
2. **angebotsvideo-sendr**: Überschrift, Subtitel und ein interaktiver HTML-Block, der das Angebot wie ein nochmaliges Infogespräch aufbereitet. Das Video entsteht per Webcam in der Sendr Chrome Extension.

## angebotsvideo

Der Skill baut aus einem Angebot und einem Video-Link einen kompletten HTML-Block für [Sendr](https://sendr.cello.so/s0xjHXOogu0) (Custom Embed). Das Video nimmt der Nutzer in seinem eigenen Tool auf.

Läuft mit Claude (claude.ai, Claude Code), Codex, Cursor, Gemini CLI, Windsurf und anderen Agenten, die das SKILL.md-Format lesen.

## Was der Block enthält

1. Persönlicher Gruss, Subtitel und Video (YouTube, Vimeo, Loom oder Google Drive)
2. Schlanker Einstieg mit Kennzahlen, danach Ablauf, Nutzen, Leistungen, Varianten mit Preis-Umschalter und häufige Fragen, jeder Punkt in 2 bis 4 Sätzen erklärt
3. PDF zum Download mit Vorschau: per Link, Upload in Google Drive oder als Platzhalter
4. Call-to-Action: Anruf, E-Mail, Termin oder Link
5. Kontaktzeile, Impressum und Datenschutz des Absenders

Optional personalisiert der Skill den Block mit der Webseite des Kunden, einer Zusammenfassung des Angebotsmeetings oder dem Link zum Meeting-Protokoll (z. B. tl;dv). Der Code ist auf Sendr abgestimmt: nur ASCII, passt seine Höhe selbst an, unter 60 KB.

## Installation

Claude (claude.ai): Ordner `angebotsvideo` als ZIP packen und unter Einstellungen > Fähigkeiten > Skills hochladen.

Claude Code, Codex, Cursor, Gemini CLI, Windsurf:

```bash
npx skills add AiBoris/angebotsvideo --global --copy --all
```

## Voraussetzungen

1. Optional: Google-Drive-Verbindung im Agenten (für PDF, Logo und Profil-Datei)
2. Ein Konto bei [Sendr](https://sendr.cello.so/s0xjHXOogu0) zum Veröffentlichen

Beim ersten Einsatz legt der Skill die Datei `angebotsvideo-profil.md` im Drive-Ordner «Angebotsvideo» an. Darin stehen Name, Firma, Logo (URL oder hochgeladene Datei), Farben, Kontakt sowie die Links zu Impressum und Datenschutz. Danach fragt er nur noch die Angaben zum jeweiligen Angebot ab.

## angebotsvideo-sendr

Der Skill liefert drei Elemente für ein Sendr-Template:

1. Überschrift (persönlicher Gruss) als Text für die Video-Sektion
2. Subtitel (eine kurze Aussage) als Text für die Video-Sektion
3. Embedded Code für «Add section → Custom Embed»

Der HTML-Block ergänzt das Angebots-PDF, statt es zu kopieren: ein schlanker Einstieg mit Kennzahlen, darunter Ablauf, Nutzen, Leistungen, Varianten mit Preis-Umschalter, häufige Fragen und das PDF zum Download mit Vorschau. Jeder Punkt wird in 2 bis 4 Sätzen erklärt, wie in einem Infogespräch. Optional personalisiert der Skill den Block mit der Webseite des Kunden, einer Zusammenfassung des Angebotsmeetings oder dem Link zum Meeting-Protokoll (z. B. tl;dv). Der Code ist auf Sendr abgestimmt: nur ASCII, passt seine Höhe selbst an, unter 60 KB.

Ablauf:

1. Angebot (optional mit Webseite des Kunden, Meeting-Zusammenfassung oder Protokoll-Link) an die KI geben.
2. In der Sendr Chrome Extension ein Video mit der Webcam aufnehmen.
3. Überschrift und Subtitel in die Video-Sektion, den HTML-Block als Custom Embed einfügen. PDF-Platzhalter durch den Link ersetzen.
4. Die URL der Sendr-Seite in E-Mail oder Nachricht einfügen.

Nutzt dieselbe Profil-Datei wie «angebotsvideo».

Installation: wie oben, mit `AiBoris/angebotsvideo@angebotsvideo-sendr` bei `npx skills add`.

## Lizenz

[CC BY 4.0](LICENSE) · Skill präsentiert von [Boris Tomasi](https://boristomasi.com)
