![Anno for DeepSeek Harness](./assets/cover.jpg)

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.de.md">Deutsch</a> · <strong>Italiano</strong> · <a href="README.pt.md">Português</a> · <a href="README.th.md">ไทย</a>
</p>

# Anno per DeepSeek Harness (nativo)

`@philmingdao/anno-dsh-native` è l’integrazione nativa di [Anno](https://github.com/philmingdao/anno) per DeepSeek Harness, mantenuta in un repository indipendente. Il repository principale di Anno gestisce MCP condiviso, Skill indipendente dall’host e distribuzione multi-agent; questo repository gestisce implementazione, compatibilità, release e supporto specifici per DeepSeek.

Il server di revisione locale, le sessioni persistenti e i sei strumenti `html_review_*` vengono eseguiti nel processo Harness. Non sono necessari bridge MCP, processi `npx` secondari o server separati.

## Sviluppato con DeepSeek Harness

Il plug-in è stato sviluppato e validato con DeepSeek Harness. Usa direttamente composizione dei profili Cordis, registro strumenti, estensione del prompt di sistema, ciclo di vita fiber e `agent.followup`. Il topic [`dsh-plugin`](https://github.com/topics/dsh-plugin) consente agli strumenti DSH di trovarlo.

## Funzionalità

- Server di revisione locale associato solo a `127.0.0.1`
- Il file sorgente non viene mai sovrascritto; gli output sono versionati
- Sessioni persistenti in `~/.anno/sessions` per impostazione predefinita
- Sei strumenti `html_review_*` registrati nativamente
- Ritorno della revisione alla conversazione originale tramite `agent.followup`

## Requisiti

- DeepSeek Harness `>=0.1.0-rc.6 <0.2.0`
- Node.js 22 o successivo

## Installazione

Fino alla pubblicazione del pacchetto npm scoped, installa direttamente da GitHub:

```sh
dsh plugin --profile web add github:philmingdao/anno-dsh-native
dsh web
```

Dal codice sorgente:

```sh
git clone https://github.com/philmingdao/anno-dsh-native.git
cd anno-dsh-native
npm test
dsh plugin --profile web add "$(pwd)"
```

## Uso

Chiedi a Harness di aprire o rivedere un file HTML. Il plug-in apre l’URL locale di revisione e restituisce la revisione completa alla conversazione agent originale. L’agent acquisisce il handoff e genera un HTML autonomo verificato.

## Progetti correlati

- [Anno](https://github.com/philmingdao/anno): progetto principale, MCP condiviso, Skill e altre integrazioni agent
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness): runtime nativo usato per sviluppare ed eseguire il plug-in

## Licenza

MIT
