![Anno for DeepSeek Harness](./assets/cover.jpg)

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <strong>Français</strong> · <a href="README.es.md">Español</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt.md">Português</a> · <a href="README.th.md">ไทย</a>
</p>

# Anno pour DeepSeek Harness (natif)

`@philmingdao/anno-dsh-native` est l’intégration native de [Anno](https://github.com/philmingdao/anno) pour DeepSeek Harness, maintenue dans un dépôt indépendant. Le dépôt principal d’Anno gère le MCP partagé, le Skill indépendant de l’hôte et la distribution multi-agent ; ce dépôt gère l’implémentation DeepSeek, sa compatibilité, ses versions et son support.

Le serveur de révision local, les sessions persistantes et les six outils `html_review_*` s’exécutent dans le processus Harness. Aucun pont MCP, processus enfant `npx` ou serveur séparé n’est nécessaire.

## Développé avec DeepSeek Harness

Ce plug-in a lui-même été développé et validé avec DeepSeek Harness. Il utilise directement la composition de profils Cordis, le registre d’outils, l’extension du prompt système, le cycle de vie fiber et `agent.followup`. Le topic [`dsh-plugin`](https://github.com/topics/dsh-plugin) permet aux outils de découverte DSH de le trouver.

## Fonctionnalités

- Serveur de révision local lié uniquement à `127.0.0.1`
- Le fichier source n’est jamais écrasé ; les sorties sont versionnées
- Sessions persistantes dans `~/.anno/sessions` par défaut
- Six outils `html_review_*` enregistrés nativement
- Retour de la révision vers la conversation d’origine via `agent.followup`

## Prérequis

- DeepSeek Harness `>=0.1.0-rc.6 <0.2.0`
- Node.js 22 ou version ultérieure

## Installation

Jusqu’à la publication du paquet npm scoped, installez directement depuis GitHub :

```sh
dsh plugin --profile web add github:philmingdao/anno-dsh-native
dsh web
```

Depuis les sources :

```sh
git clone https://github.com/philmingdao/anno-dsh-native.git
cd anno-dsh-native
npm test
dsh plugin --profile web add "$(pwd)"
```

## Utilisation

Demandez à Harness d’ouvrir ou de réviser un fichier HTML. Le plug-in ouvre l’URL locale de révision puis renvoie la révision complète à la conversation d’agent d’origine. L’agent réclame le handoff et génère un HTML autonome vérifié.

## Projets associés

- [Anno](https://github.com/philmingdao/anno) : projet principal, MCP partagé, Skill et intégrations avec d’autres agents
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) : runtime natif utilisé pour développer et exécuter ce plug-in

## Licence

MIT
