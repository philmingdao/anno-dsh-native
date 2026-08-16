![Anno for DeepSeek Harness](./assets/cover.jpg)

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.fr.md">Français</a> · <a href="README.es.md">Español</a> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <strong>Português</strong> · <a href="README.th.md">ไทย</a>
</p>

# Anno para DeepSeek Harness (nativo)

`@philmingdao/anno-dsh-native` é a integração nativa do [Anno](https://github.com/philmingdao/anno) para DeepSeek Harness, mantida num repositório independente. O repositório principal do Anno gere o MCP partilhado, o Skill independente do host e a distribuição multiagente; este repositório gere a implementação, compatibilidade, versões e suporte específicos para DeepSeek.

O servidor local de revisão, as sessões persistentes e as seis ferramentas `html_review_*` são executados dentro do processo Harness. Não é necessária uma ponte MCP, um processo `npx` secundário ou um servidor separado.

## Desenvolvido com DeepSeek Harness

O próprio plug-in foi desenvolvido e validado com DeepSeek Harness. Utiliza diretamente a composição de perfis Cordis, o registo de ferramentas, a extensão do prompt de sistema, o ciclo de vida fiber e `agent.followup`. O topic [`dsh-plugin`](https://github.com/topics/dsh-plugin) permite que ferramentas DSH o encontrem.

## Funcionalidades

- Servidor local de revisão associado apenas a `127.0.0.1`
- O ficheiro de origem nunca é substituído; as saídas têm versões
- Sessões persistentes em `~/.anno/sessions` por predefinição
- Seis ferramentas `html_review_*` registadas nativamente
- Entrega da revisão à conversa original através de `agent.followup`

## Requisitos

- DeepSeek Harness `>=0.1.0-rc.6 <0.2.0`
- Node.js 22 ou posterior

## Instalação

Até à publicação do pacote npm scoped, instale diretamente a partir do GitHub:

```sh
dsh plugin --profile web add github:philmingdao/anno-dsh-native
dsh web
```

A partir do código-fonte:

```sh
git clone https://github.com/philmingdao/anno-dsh-native.git
cd anno-dsh-native
npm test
dsh plugin --profile web add "$(pwd)"
```

## Utilização

Peça ao Harness para abrir ou rever um ficheiro HTML. O plug-in abre o URL local de revisão e devolve a revisão completa à conversa original do agente. O agente reclama o handoff e gera um HTML autónomo e verificado.

## Projetos relacionados

- [Anno](https://github.com/philmingdao/anno): projeto principal, MCP partilhado, Skill e outras integrações de agentes
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness): runtime nativo usado para desenvolver e executar este plug-in

## Licença

MIT
