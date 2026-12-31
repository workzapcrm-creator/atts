# atts

<!-- CENTRAL-LOCAL-RELEASE -->
## Central Local Online

Atualizações do aplicativo Windows conectado a https://panel.alfachat.cloud.

Baixe o instalador em [Releases](https://github.com/workzapcrm-creator/atts/releases/latest).
Após instalar, entre com sua conta cadastrada pelo administrador no painel.

O aplicativo consulta este repositório pela própria tela Configurações → Atualizações: baixa o
instalador da última release, confere o hash e instala ao reiniciar ou automaticamente, conforme a
política do painel. Cada release publica `latest.yml`, um `central-<versão>.yml` por versão
instalada e o instalador. O Menu Iniciar mantém `Central Local Online > Verificar atualizações`
como consulta manual pelo iniciador, que usa `release.json` e valida o SHA-256 do instalador.
O executável e o arquivo ASAR originais são preservados integralmente.

Este repositório não contém senhas, tokens administrativos, cookies ou contas autenticadas.
