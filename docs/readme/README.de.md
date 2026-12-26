# Octoffice (Deutsch)

[English](../../README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · [Português (Brasil)](README.pt-BR.md) · **Deutsch** · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md)

**Eine PC-App, mit der Sie Ihr eigenes KI-Team aufbauen: Ordnen Sie Claude, ChatGPT, Gemini, DeepSeek und andere KIs in der Struktur an, die Sie möchten.**

> **Dies ist eine kostenlose Vorschau (Testversion).** Sie befindet sich noch in der Entwicklung. Funktionen und Oberfläche ändern sich häufig, und es kann Fehler geben. Preis und Bedingungen der endgültigen Version können abweichen.

## Was ist Octoffice?

Octoffice ist eine Windows-PC-App, mit der Sie **mehrere KIs wie Claude, ChatGPT/Codex, Gemini und DeepSeek wie die Abteilungen eines Unternehmens anordnen** können. Wir möchten nach und nach weitere KIs hinzufügen.

- **Ihre eigene Struktur:** Legen Sie Abteilungsordner an, platzieren Sie darin Leitungs- und Mitarbeiter-Chats und fügen Sie darunter Chats für die eigentliche Arbeit hinzu. So bauen Sie Ihr Team auf wie ein Organigramm.
- **Die passende KI für jede Aufgabe:** Wählen Sie für jeden Chat die KI, die zu seiner Arbeit passt, und wechseln Sie sie jederzeit.
- **Die Leitung verteilt die Arbeit:** Eine leitende KI schickt Anweisungen an die Chats unter ihr. Jeder Chat beginnt sofort, und sein Bericht kommt nach Abschluss automatisch zurück. Aufgaben lassen sich über mehrere Ebenen und an viele Chats gleichzeitig weitergeben.
- **Wichtiges entscheiden Sie:** Anweisungen zwischen KIs gelten nicht als Ihre Zustimmung. Standardmäßig fragt die App Sie vor Uploads, Versand, Zahlungen und Löschungen. Wie oft sie fragt, hängt vom gewählten Berechtigungsmodus und von Ihren Freigaben mit „Always allow“ ab; im Modus „Ignore permissions“ laufen die meisten Aktionen ohne Rückfrage.
- **Jeder Chat behält seinen Kontext:** Jeder Chat hat einen eigenen Gesprächsverlauf und Arbeitsordner.
- **Ein Bildschirm, und Ihr Handy:** Sie sehen auf einen Blick, wer arbeitet und wer auf eine Genehmigung wartet, und können auch am Handy nachsehen oder genehmigen.
- **Keine App-Gebühr (Vorschau):** Octoffice nutzt die Abos, Guthaben oder API-Schlüssel, die Sie für die jeweilige KI bereits haben. Für die App selbst fallen keine zusätzlichen Kosten an.

### Beispielstruktur

```
📁 Meine Firma
 ├─ 🧑‍💼 Geschäftsleitung (Claude)
 │
 ├─ 📁 Marketing-Team
 │   ├─ 🧑‍💼 Marketingleitung (Claude)
 │   ├─ ✍️ Blog-Verantwortung (Gemini)
 │   │   └─ 🛠 Blogartikel schreiben (DeepSeek)
 │   └─ 🎬 YouTube-Verantwortung (Claude)
 │       ├─ 🛠 Skripte schreiben (Claude)
 │       └─ 🛠 Vorschaubilder erstellen (Gemini)
 │
 └─ 📁 Entwicklungsteam
     ├─ 🧑‍💼 Entwicklungsleitung (Claude)
     └─ 📱 Shopping-App-Verantwortung (Claude)
         ├─ 🛠 App-Entwicklung (Codex)
         └─ 🛠 App-Prüfung (Gemini)
```

Anweisungen gehen nach unten, Berichte kommen nach oben zurück.

## Download

Die neueste Version finden Sie auf der Seite [Releases](https://github.com/RyanLRyou/octoffice/releases).

| Datei | Beschreibung |
|---|---|
| `Octoffice-PC-r169-….exe` | Windows-PC-App |
| `Octoffice-Phone-….apk` | Android-App fürs Handy (optional) |

## Voraussetzungen

- Windows 10 oder 11 (64 Bit). Ohne Grafikkarte oder bei Problemen mit dem Grafiktreiber zeichnet die App die Oberfläche mit der CPU (in der Titelleiste steht „WARP“, und die App kann etwas langsamer sein).
- Ein Konto für jede KI, die Sie nutzen möchten (Abo, Guthaben oder API-Schlüssel): mindestens eine von Claude, ChatGPT, Gemini, DeepSeek und anderen
- Für die Handy-App: ein Android-Handy

## Installation und erster Start

1. Laden Sie die `.exe`-Datei für den PC von Releases herunter und starten Sie sie.
2. Windows zeigt möglicherweise die Warnung „Der Computer wurde durch Windows geschützt“, weil die App noch keine Codesignatur hat. Klicken Sie auf „Weitere Informationen“ und dann auf „Trotzdem ausführen“.
3. Klicken Sie auf dem ersten Bildschirm bei jeder gewünschten KI auf „Sign in“. Es öffnet sich die offizielle Anmeldeseite des jeweiligen Anbieters. Fehlt ein benötigtes KI-Werkzeug, zeigt die App, wie Sie es installieren.
4. Die App gibt es in 12 Sprachen (denselben wie diese README). Alle außer Englisch und Koreanisch sind KI-übersetzte Entwürfe. Zunächst richtet sie sich nach der Windows-Sprache; ändern können Sie das unter Einstellungen › Anzeigesprache (Settings › Display language).

## Handy-App (optional)

1. Laden Sie die `.apk`-Datei von Releases herunter und installieren Sie sie auf dem Handy. Möglicherweise müssen Sie die Installation von Apps aus unbekannten Quellen erlauben.
2. Öffnen Sie in der PC-App Settings › Remote connection und klicken Sie auf „Start remote connection“.
3. Koppeln Sie das Handy auf eine der beiden Arten.
   - **QR:** Klicken Sie auf „Connect with the phone QR“ und richten Sie die Handykamera auf den QR-Code am PC-Bildschirm.
   - **USB:** Verbinden Sie das Handy per USB, erlauben Sie USB-Debugging und klicken Sie auf „Send the invitation to the Galaxy connected by USB“.
4. Schalten Sie „Connect from anywhere“ ein, damit die Verbindung auch außerhalb desselben WLANs funktioniert.

## Wenn Sie eine ältere Vorschau (r169-273 oder älter) genutzt haben

- Beim ersten Start der neuen PC-Version werden Ihre Daten in einen neuen Ordner kopiert (`%LOCALAPPDATA%\Octoffice`). Der alte Ordner (`%LOCALAPPDATA%\WoneLabsWorkspace`) bleibt erhalten und wird nicht gelöscht.
- Die Handy-App hat einen neuen Namen. **Sie müssen die neue App installieren und das Handy erneut koppeln.** Entfernen Sie die alte App erst, wenn die neue funktioniert.

## Daten und Datenschutz

- Ihre Gespräche und Einstellungen werden nur auf Ihrem PC gespeichert (`%LOCALAPPDATA%\Octoffice`). Sie werden nicht an Server des Entwicklers gesendet.
- Ist „Connect from anywhere“ eingeschaltet, kann die Handyverbindung über einen öffentlichen Relay-Server laufen. Der Inhalt ist verschlüsselt und für den Relay-Server nicht lesbar. Benachrichtigungen zum Aufwecken des Handys senden nur ein Signal ohne Gesprächsinhalte.
- Die Anmeldung übernimmt das offizielle Werkzeug des jeweiligen KI-Anbieters. Die App liest die gespeicherten Anmeldedaten von Claude Code nur, um Gutschriften zum Zurücksetzen des Claude-Nutzungslimits zu prüfen oder einzulösen, sendet sie nur an Anthropic und speichert sie nicht. Wenn Sie weitere Konten hinzufügen, liegen deren Anmeldedateien im Datenordner der App auf Ihrem PC.
- Für das, was Sie an eine KI senden, gelten die Bedingungen und die Datenschutzerklärung des jeweiligen Anbieters.

## Bedingungen der Vorschau

- Diese Vorschau wird kostenlos für private Tests bereitgestellt, **wie sie ist, ohne Gewährleistung.**
- Der Entwickler haftet nicht für Datenverlust oder Schäden durch die Nutzung der App. Bitte sichern Sie wichtige Dateien selbst.
- Bitte verbreiten, verkaufen, dekompilieren oder verändern Sie die Installationsdateien nicht. Geben Sie stattdessen die Adresse dieses Repositorys weiter.
- Die Vorschau kann ohne Ankündigung geändert oder beendet werden.

## Kontakt

Probleme und Vorschläge können Sie in den [Issues](https://github.com/RyanLRyou/octoffice/issues) dieses Repositorys melden. Issues sind öffentlich. Bitte machen Sie persönliche Daten und vertrauliche Inhalte in Screenshots unkenntlich.

---

© WoneLabs. Dieses Repository enthält nur Installationsdateien; der Quellcode wird nicht veröffentlicht.
