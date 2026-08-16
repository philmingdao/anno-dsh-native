![Anno for DeepSeek Harness](./assets/cover.jpg)

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.fr.md">Français</a> · <strong>Español</strong> · <a href="README.de.md">Deutsch</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt.md">Português</a> · <a href="README.th.md">ไทย</a>
</p>

# Anno para DeepSeek Harness (nativo)

`@philmingdao/anno-dsh-native` es la integración nativa de [Anno](https://github.com/philmingdao/anno) para DeepSeek Harness, mantenida en un repositorio independiente. El repositorio principal de Anno se ocupa del MCP compartido, el Skill independiente del anfitrión y la distribución para distintos agentes; este repositorio gestiona la implementación específica de DeepSeek, su compatibilidad, versiones y soporte.

El servidor local de revisión, las sesiones persistentes y las seis herramientas `html_review_*` se ejecutan dentro del proceso de Harness. No necesita puente MCP, proceso `npx` secundario ni servidor independiente.

## Desarrollado con DeepSeek Harness

El propio complemento se desarrolló y validó con DeepSeek Harness. Usa directamente la composición de perfiles Cordis, el registro de herramientas, la extensión del prompt del sistema, el ciclo de vida fiber y `agent.followup`. El topic [`dsh-plugin`](https://github.com/topics/dsh-plugin) permite descubrirlo desde herramientas DSH.

## Funciones

- Servidor local de revisión enlazado únicamente a `127.0.0.1`
- Nunca sobrescribe el archivo de origen; las salidas se versionan
- Sesiones persistentes en `~/.anno/sessions` de forma predeterminada
- Seis herramientas `html_review_*` registradas de forma nativa
- Entrega de la revisión a la conversación original mediante `agent.followup`

## Requisitos

- DeepSeek Harness `>=0.1.0-rc.6 <0.2.0`
- Node.js 22 o posterior

## Instalación

Hasta que se publique el paquete npm scoped, instala directamente desde GitHub:

```sh
dsh plugin --profile web add github:philmingdao/anno-dsh-native
dsh web
```

Desde el código fuente:

```sh
git clone https://github.com/philmingdao/anno-dsh-native.git
cd anno-dsh-native
npm test
dsh plugin --profile web add "$(pwd)"
```

## Uso

Pide a Harness que abra o revise un archivo HTML. El complemento abre la URL local de revisión y devuelve la revisión completa a la conversación de agente original. El agente reclama el handoff y genera un HTML independiente y verificado.

## Proyectos relacionados

- [Anno](https://github.com/philmingdao/anno): proyecto principal, MCP compartido, Skill e integraciones con otros agentes
- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness): runtime nativo utilizado para desarrollar y ejecutar este complemento

## Licencia

MIT
