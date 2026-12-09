# ETERNAL COBBLEMON — distribuição

Este repositório é reservado aos metadados públicos de atualização dos launchers **PC** e **Mobile**.

> O nome deste repositório no GitHub termina com um ponto: `eternal-cobblemon-distribution.`. Os caminhos abaixo usam esse nome exato.

## Estrutura

- `distribution/computador/`: manifesto público do launcher PC.
- `distribution/mobile/`: manifesto público do launcher Android.
- `releases/computador/`: documentação do canal de releases PC.
- `releases/mobile/`: documentação do canal de releases Mobile.
- `schemas/manifest.schema.json`: contrato de dados dos manifestos.

## Endpoints previstos

- PC: `https://raw.githubusercontent.com/luquinhash2016-maker/eternal-cobblemon-distribution./main/distribution/computador/latest.json`
- Mobile: `https://raw.githubusercontent.com/luquinhash2016-maker/eternal-cobblemon-distribution./main/distribution/mobile/latest.json`

Os arquivos `latest.json` **ainda não foram publicados**. Os endpoints só devem ser configurados nos launchers depois que a integração de publicação estiver implementada e os downloads HTTPS forem testados.

## Regras de segurança

1. Não armazenar código-fonte dos launchers neste repositório.
2. Não armazenar senhas, tokens, keystores ou certificados privados.
3. Não enviar mods, APKs, EXEs ou outros binários por commits comuns.
4. Publicar somente arquivos com redistribuição autorizada.
5. Manter PC e Mobile separados, com versões e manifestos independentes.
6. Calcular e validar SHA-256 e tamanho de cada arquivo antes da publicação.
7. Não substituir uma release já publicada; cada versão é imutável.
8. Não publicar manifestos vazios ou apontando para arquivos ainda indisponíveis.

## Estado inicial

Este commit cria apenas a estrutura documental e o esquema do manifesto. Nenhum mod, APK ou EXE foi enviado. A integração do ETERNAL UPDATE CENTER com a publicação de manifestos e assets de Release ainda precisa ser concluída.
