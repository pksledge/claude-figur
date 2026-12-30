# Claude-Figur

Updates für das Display von zwei selbst gebauten Schreibtischfiguren. Das Display zeigt, wie viel vom
Claude-Kontingent verbraucht ist, dazu Codex, OpenRouter und die laufenden Sitzungen.

**Bilder und Beschreibung:** [pkebekus.de/projekte/claude-figur](https://pkebekus.de/projekte/claude-figur)

Hier liegen nur fertige Programmpakete, unter **Releases**. Noch gibt es keins, das erste kommt nach dem
Test auf einem echten Display.

## Zwei Figuren, zwei Pakete

| Paket | für |
|---|---|
| `figur-1.bin` | Figur 1 |
| `figur-2.bin` | Figur 2 |

Jede Figur nimmt nur ihr eigenes Paket.

## So kommt ein Update aufs Display

1. Der Rechner, an dem die Figur hängt, sieht hier nach, ob es etwas Neues gibt.
2. Er prüft Prüfsumme und Unterschrift. Der öffentliche Schlüssel dazu ist `signatur-oeffentlich.pem`.
   Pakete ohne gültige Unterschrift verwirft er.
3. Er spielt das Paket über das USB-Kabel auf, von selbst oder nach einem Tipp auf „Jetzt aufspielen“.

Die Einstellungen am Gerät bleiben dabei erhalten.

## Vorlage und Rechte

Vorbild ist [BLINK](https://github.com/KfirLevy258/Blink). Am Rechner läuft dessen Programm, es liest die
Werte und schickt sie ans Display. BLINK steht unter der
[PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0).

Required Notice: Copyright 2026 Kfir Levy (https://blink-buddy.com)

Ein privates Bastelprojekt, nichts davon wird verkauft. Es ist kein Produkt von Anthropic und nicht mit
Anthropic verbunden. „Claude“ ist eine Marke von Anthropic.
