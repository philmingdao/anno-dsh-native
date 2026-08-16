![Anno for DeepSeek Harness](./assets/cover.jpg)

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <strong>Deutsch</strong> · <a href="README.it.md">Italiano</a> · <a href="README.pt.md">Português</a> · <a href="README.th.md">ไทย</a>
</p>

# Anno für DeepSeek Harness (nativ)

`@philmingdao/anno-dsh-native` ist die native DeepSeek-Harness-Integration für [Anno](https://github.com/philmingdao/anno) und wird in einem unabhängigen Repository gepflegt. Das Anno-Hauptprojekt verwaltet den gemeinsamen MCP-Server, den hostneutralen Skill und die Multi-Agent-Verteilung; dieses Repository verantwortet die DeepSeek-spezifische Implementierung, Kompatibilität, Releases und Support.

Der lokale Review-Server, persistente Sitzungen und sechs `html_review_*`-Tools laufen im Harness-Prozess. Eine MCP-Bridge, ein untergeordneter `npx`-Prozess oder ein separater Server sind nicht erforderlich.

## Mit DeepSeek Harness entwickelt

Dieses Plug-in wurde selbst mit DeepSeek Harness entwickelt und validiert. Es nutzt DSHs Cordis-Profilkomposition, Tool-Registry, System-Prompt-Erweiterung, fiber-Lebenszyklus und `agent.followup` direkt. Über das Topic [`dsh-plugin`](https://github.com/topics/dsh-plugin) können DSH-Suchwerkzeuge es finden.

## Funktionen

- Lokaler Review-Server, der nur an `127.0.0.1` gebunden ist
- Quelldateien werden nie überschrieben; Ausgaben werden versioniert
- Persistente Sitzungen standardmäßig unter `~/.anno/sessions`
- Sechs nativ registrierte `html_review_*`-Tools
- Rückgabe der Review-Daten an die ursprüngliche Konversation über `agent.followup`

## Voraussetzungen

- DeepSeek Harness `>=0.1.0-rc.6 <0.2.0`
- Node.js 22 oder neuer

## Installation

Bis zur Veröffentlichung des scoped npm-Pakets direkt von GitHub installieren:

```sh
dsh plugin --profile web add github:philmingdao/anno-dsh-native
dsh web
```

Aus einem Quell-Checkout:

```sh
git clone https://github.com/philmingdao/anno-dsh-native.git
cd anno-dsh-native
npm test
dsh plugin --profile web add "$(pwd)"
```

## Verwendung

Bitten Sie Harness, eine HTML-Datei zu öffnen oder zu prüfen. Das Plug-in öffnet die lokale Review-URL und liefert die vollständige Prüfung an die ursprüngliche Agent-Konversation zurück. Der Agent übernimmt den handoff und erzeugt eine verifizierte eigenständige HTML-Datei.

## Verwandte Projekte

- [Anno](https://github.com/philmingdao/anno): Hauptprojekt, gemeinsamer MCP-Server, Skill und weitere Agent-Integrationen
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness): native Laufzeit für Entwicklung und Betrieb dieses Plug-ins

## Lizenz

MIT
