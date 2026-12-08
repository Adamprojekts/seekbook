# Seekbook – juristischer KI-Assistent, der komplett lokal läuft

![Seekbook Demo](seekbook_demo.gif)

Ein Lern- und Bauprojekt: Eine Rechercheoberfläche für deutsches Recht, die **ohne Cloud und ohne Konto** auf dem eigenen Rechner läuft. Gesetzestexte, Suche und die KI bleiben auf dem PC. Die Beispiele im Video sind frei erfunden.

> Dieses Repository enthält **nur die Beschreibung** (Idee, Aufbau, Ergebnisse, Erkenntnisse), keinen Quellcode, keine Schlüssel und keine privaten Daten.
> Seekbook gibt juristische Informationen, **keine Rechtsberatung**.

## Was kann es?
- **Frage stellen:** Kurze Antwort mit den passenden Normen, rechts der Gesetzeswortlaut zum Nachprüfen.
- **Fall schildern:** Ein Sachverhalt wird Schritt für Schritt geprüft (Sachverhalt, Normen, Kurzprüfung, Ergebnis mit offenen Punkten).
- **Eigene PDFs durchsuchen**, zum Beispiel Verträge, zusammen mit den Gesetzen.
- **Gesetze eingrenzen** und den Chat als PDF oder Text speichern.
- **Eigene KI verbinden:** Jeder trägt in der Oberfläche seine lokale KI ein (zum Beispiel Ollama oder LM Studio). Internet-Adressen werden abgelehnt, damit nichts nach außen geht.

## Wie ist es aufgebaut?
| Baustein | Aufgabe |
|---|---|
| Gesetzesdatenbank | 45 Gesetze und Verordnungen (BGB, StGB, GG, HGB, ArbZG …), offline gespeichert, in ca. 10.000 Abschnitte nach Paragrafen geteilt |
| Suche | Mehrsprachiges Such-Modell (Embeddings) plus Stichwortsuche, direkte Treffer bei „§ 551 BGB“ oder „Art. 5 GG“ |
| Antwort-KI | Beliebiges lokales Sprachmodell über eine OpenAI-kompatible Schnittstelle |
| Oberfläche | Python mit Gradio, eigenes Design im Stil moderner Chat-Programme |

## Was ich gelernt habe
- **Die Suche entscheidet über die Qualität.** Ein englisches Such-Modell fand bei deutschen Rechtsfragen die falschen Gesetze. Mit einem mehrsprachigen Modell und Aufteilung nach Paragrafen wurde es deutlich besser.
- **Umgangssprache ≠ Gesetzessprache.** Wer „Kaution“ fragt, muss „Mietsicherheit“ finden. Das löst man nur teilweise mit Stichwortsuche und Synonymen.
- **KI kann Paragrafen erfinden.** Deshalb zeigt Seekbook immer den Gesetzestext daneben, und die KI soll nur Normen nennen, die sie sicher kennt.
- **Datenschutz als Designziel:** Alles lokal, keine Cloud, die Adresse der KI wird geprüft.
- **Rechtliche Grenzen:** Rechtsberatung für Privatpersonen ist in Deutschland geregelt (RDG), darum der klare Hinweis „keine Rechtsberatung“. Modell-Lizenzen müssen vor einer Weitergabe geprüft werden.
- **Testen mit vielen verschiedenen Fragen**, nicht immer derselben. Erst dann zeigen sich die Fehler.
- **Mit KI zusammenarbeiten:** Claude (Anthropic) hat als Helfer beim Bauen mitgearbeitet. Ich habe entschieden, was gebaut wird, und alles selbst getestet.

## Ehrliche Grenzen
- Bei umgangssprachlichen Fragen findet die Suche nicht immer den passendsten Paragrafen.
- Kleine lokale Modelle machen Sachfehler. Wichtige Aussagen immer im Wortlaut prüfen.

## Status
Läuft privat auf meinem PC, Version 1.1.0, wird weiterentwickelt.
