---
name: angebotsvideo-sendr
description: Baut aus einem Angebot einen HTML-Block, der das Angebot visuell aufbereitet, für eine Sendr-Seite mit Webcam-Video aus der Sendr Chrome Extension.
---

# Angebotsvideo für Sendr

Dieser Skill macht aus einem Angebot (PDF, Text oder Stichworte) EINEN HTML-Block, der das Angebot übersichtlich darstellt. Das Video nimmt der Nutzer selbst mit der Sendr Chrome Extension per Webcam auf. Der HTML-Block kommt in das HTML-Feld derselben Extension. Es gibt nur diese eine Variante, keine Rückfragen zu Layout oder Varianten.

Schreibe auf Deutsch in Schweizer Schreibweise (ss statt ß), auf Augenhöhe. Antworten an den Nutzer kurz, Listen immer nummeriert.

## Ablauf für den Nutzer

1. Angebot an die KI geben. Die KI baut den HTML-Block.
2. In der Sendr Chrome Extension ein Video mit der Webcam aufnehmen.
3. Den HTML-Block in das HTML-Feld der Extension einfügen.
4. Die URL der Sendr-Seite kopieren und in E-Mail oder Nachricht einfügen.

Kein Sendr-Konto? Empfehlung: https://sendr.cello.so/s0xjHXOogu0

## 0. Absender-Profil laden oder anlegen

Gleiche Profil-Datei wie im Skill «angebotsvideo»: `angebotsvideo-profil.md` im Google-Drive-Ordner «Angebotsvideo» (in Claude Code alternativ im Arbeitsordner).

1. Gibt es die Datei, lies sie und verwende die Werte ohne Rückfrage.
2. Gibt es sie nicht, frage die Werte einmal ab (nummeriert) und biete an, die Datei anzulegen. Ohne Drive-Verbindung: Werte nur für dieses Angebot verwenden.

```markdown
# Angebotsvideo-Profil

- Name: 
- Firma: 
- Logo-URL: 
- Akzentfarbe: #2563EB
- Telefon: 
- E-Mail: 
- Impressum-URL: 
- Datenschutz-URL: 
- vidlyz-Embed-Code (optional, ein allgemeiner Bot): 
```

Name oder Firma muss vorhanden sein. Impressum- und Datenschutz-URL sind Pflicht, nur als Links.

## 1. Angebot lesen

Nimm das Angebot so, wie der Nutzer es liefert. Frage nur nach, was fehlt, in EINER nummerierten Nachricht:

1. Name des Empfängers (Person und Firma)
2. Das Angebot selbst, falls noch nicht geliefert

Ziehe daraus, soweit vorhanden: Titel, Ausgangslage, Ziel, Leistungen, Ablauf mit Zeitrahmen, Investition, Optionen, nächster Schritt. Erfinde nichts: Was im Angebot nicht steht, bleibt weg.

## 2. Texte schreiben

1. Kurz und konkret, Zahlen und Daten aus dem Angebot übernehmen.
2. Keine Befehle an den Empfänger (kein «Schauen Sie …», «Testen Sie …»). Stattdessen Nutzenaussagen oder Fragen. Ausnahme: reine Button-Labels.
3. Keine negativen Unterstellungen über den Empfänger. Ausgangslage sachlich und abgeschwächt («oft», «kann»), nie absolut.
4. Anrede so, wie das Angebot sie verwendet (Sie oder du).

## 3. HTML-Block erzeugen

Regeln:

1. Ein einziger Block ohne `<html>`, `<head>` oder `<body>`: er wird in eine bestehende Sendr-Seite eingefügt.
2. Alles CSS im `<style>` am Anfang, jede Regel mit `.avs` als Präfix, damit nichts auf der Sendr-Seite verrutscht.
3. Kein JavaScript ausser dem vidlyz-Embed.
4. Abschnitte ohne Inhalt ganz weglassen.
5. vidlyz-Embed nur, wenn er im Profil steht, unverändert einsetzen.
6. Der Footer bleibt immer vollständig drin.

Vorlage:

```html
<style>
  .avs { --accent: {{FARBE}}; --ink: #1a1a1a; --muted: #6b7280; --line: #e5e7eb; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; color: var(--ink); max-width: 880px; margin: 0 auto; padding: 8px 0 24px; line-height: 1.55; }
  .avs * { box-sizing: border-box; }
  .avs-head { display: flex; align-items: center; gap: 16px; margin-bottom: 24px; }
  .avs-head img { height: 44px; width: auto; }
  .avs h2 { font-size: 26px; margin: 0; }
  .avs .avs-sub { color: var(--muted); margin: 4px 0 0; }
  .avs h3 { font-size: 18px; margin: 32px 0 12px; }
  .avs-card { background: #fff; border: 1px solid var(--line); border-radius: 12px; padding: 20px; }
  .avs-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 16px; }
  .avs-grid .avs-card h4 { margin: 0 0 6px; font-size: 16px; }
  .avs-grid .avs-card p { margin: 0; color: var(--muted); font-size: 15px; }
  .avs-steps { list-style: none; padding: 0; margin: 0; counter-reset: s; }
  .avs-steps li { counter-increment: s; position: relative; padding: 0 0 16px 48px; }
  .avs-steps li::before { content: counter(s); position: absolute; left: 0; top: 0; width: 32px; height: 32px; border-radius: 50%; background: var(--accent); color: #fff; font-weight: 600; display: flex; align-items: center; justify-content: center; }
  .avs-steps li span { display: block; color: var(--muted); font-size: 14px; }
  .avs-price { border: 2px solid var(--accent); }
  .avs-price .avs-amount { font-size: 28px; font-weight: 700; margin: 4px 0; }
  .avs-cta { display: inline-block; background: var(--accent); color: #fff; text-decoration: none; font-weight: 600; padding: 14px 24px; border-radius: 10px; margin-top: 8px; }
  .avs-contact { margin-top: 24px; font-size: 15px; }
  .avs-contact a { color: var(--ink); }
  .avs-foot { text-align: center; color: var(--muted); font-size: 13px; margin-top: 40px; line-height: 1.8; }
  .avs-foot a { color: var(--muted); }
  .avs-foot .avs-credit { font-size: 11px; opacity: 0.8; }
</style>
<div class="avs">
  <div class="avs-head">
    <img src="{{LOGO_URL}}" alt="{{FIRMA}}">
    <div>
      <h2>{{TITEL}}</h2>
      <p class="avs-sub">Für {{EMPFAENGER}} · von {{ABSENDER_UND_ODER_FIRMA}}</p>
    </div>
  </div>

  <h3>Ausgangslage und Ziel</h3>
  <div class="avs-card"><p>{{AUSGANGSLAGE_UND_ZIEL}}</p></div>

  <h3>Leistungen</h3>
  <div class="avs-grid">
    <div class="avs-card"><h4>{{LEISTUNG_1}}</h4><p>{{LEISTUNG_1_TEXT}}</p></div>
    <!-- eine Karte pro Leistung -->
  </div>

  <h3>Ablauf</h3>
  <ol class="avs-steps">
    <li><strong>{{SCHRITT_1}}</strong><span>{{SCHRITT_1_ZEIT}}</span></li>
    <!-- ein Eintrag pro Schritt -->
  </ol>

  <h3>Investition</h3>
  <div class="avs-card avs-price">
    <div>{{PAKET_NAME}}</div>
    <div class="avs-amount">{{BETRAG}}</div>
    <p>{{PREIS_DETAILS}}</p>
  </div>

  <h3>Nächster Schritt</h3>
  <p>{{NAECHSTER_SCHRITT}}</p>
  <a class="avs-cta" href="{{CTA_ZIEL}}">{{CTA_TEXT}}</a>

  <div class="avs-contact">{{ABSENDER_UND_ODER_FIRMA}}<br><a href="tel:{{TELEFON}}">{{TELEFON}}</a> · <a href="mailto:{{EMAIL}}">{{EMAIL}}</a></div>

  <!-- vidlyz Embed-Code hier unverändert einsetzen, nur wenn im Profil vorhanden -->
  {{VIDLYZ_EMBED}}

  <div class="avs-foot">
    <a href="{{IMPRESSUM_URL}}" target="_blank" rel="noopener">Impressum</a> · <a href="{{DATENSCHUTZ_URL}}" target="_blank" rel="noopener">Datenschutz</a><br>
    Chatbot von <a href="https://vidlyz.com/" target="_blank" rel="noopener">vidlyz</a> · Seite veröffentlicht mit <a href="https://sendr.cello.so/s0xjHXOogu0" target="_blank" rel="noopener">Sendr</a><br>
    <span class="avs-credit">Skill präsentiert von <a href="https://boristomasi.com" target="_blank" rel="noopener">Boris Tomasi</a></span>
  </div>
</div>
```

Ist kein vidlyz-Embed im Profil, fällt «Chatbot von vidlyz» im Footer weg.

CTA-Ziel: Telefon `tel:+41...`, E-Mail `mailto:adresse?subject=<Titel URL-kodiert>`, sonst Link. Fehlt ein CTA im Angebot, verwende die E-Mail aus dem Profil mit dem Label «Rückmeldung geben».

## 4. Übergabe

1. Den vollständigen HTML-Block in EINEM Codeblock ausgeben und zusätzlich als Datei `angebot-<empfaenger>.html` speichern.
2. Danach nur diese nummerierte Kurzanleitung:
    1. In der Sendr Chrome Extension das Video mit der Webcam aufnehmen.
    2. Den HTML-Block in das HTML-Feld der Extension einfügen.
    3. Die URL der Sendr-Seite kopieren und in E-Mail oder Nachricht einfügen.

## Was der Skill nicht macht

1. Kein Video einbetten oder aufnehmen: das Video kommt aus der Sendr Extension.
2. Keinen vidlyz-Chatbot bauen: nur den Embed-Code aus dem Profil verwenden.
3. Keine Varianten oder Rückfragen zum Layout.
