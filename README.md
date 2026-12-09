# ETERNAL COBBLEMON — distribuição

Repositório público reservado aos metadados de atualização dos launchers **PC** e **Mobile**. O código-fonte dos launchers, segredos e chaves privadas não pertencem aqui.

## Ação obrigatória antes de ativar os launchers

O repositório foi criado com ponto final no nome: `eternal-cobblemon-distribution.`. O GitHub permite visualizar e editar os arquivos pelo site, mas os testes de download direto em `raw.githubusercontent.com` no Windows retornaram HTTP 404 para esse nome.

**Renomeie em Settings → General → Repository name para:**

`eternal-cobblemon-distribution` (sem ponto final).

Não configure launchers nem publique manifestos antes de concluir essa correção e testar os URLs públicos.

## Estrutura

- `distribution/computador/latest.json`: manifesto estável PC.
- `distribution/mobile/latest.json`: manifesto estável Mobile.
- `releases/computador/`: documentação das Releases PC.
- `releases/mobile/`: documentação das Releases Mobile.
- `schemas/manifest.schema.json`: contrato do manifesto remoto.

## Endpoints previstos após renomear o repositório

- PC: `https://raw.githubusercontent.com/luquinhash2016-maker/eternal-cobblemon-distribution/main/distribution/computador/latest.json`
- Mobile: `https://raw.githubusercontent.com/luquinhash2016-maker/eternal-cobblemon-distribution/main/distribution/mobile/latest.json`

Os arquivos `latest.json` **ainda não foram publicados**.

## Publicação

O ETERNAL UPDATE CENTER local foi integrado ao GitHub Releases. Após a renomeação e autenticação do GitHub CLI local com a conta proprietária e permissão de escrita:

- PC cria Releases `pc-vX.Y.Z`.
- Mobile cria Releases `mobile-vX.Y.Z`.
- Os assets de cada Release são imutáveis e o painel atualiza apenas o `latest.json` da plataforma correspondente.
- O manifesto declara URL HTTPS, tamanho e SHA-256 para cada arquivo.

## Regras de segurança

1. Não armazenar fontes dos launchers, senhas, tokens, keystores ou certificados privados neste repositório.
2. Não enviar APKs/EXEs ou mods por commits comuns.
3. Assets de Release só podem conter arquivos de redistribuição autorizada.
4. Manter PC e Mobile separados, com versões e manifestos independentes.
5. Validar tamanho, SHA-256, plataforma, caminhos e origem dos downloads.
6. Não sobrescrever Releases existentes.
7. Não publicar manifestos vazios ou que apontem para assets ausentes.

## Estado atual

Este repositório contém apenas documentação e o esquema do manifesto. Nenhum mod, APK ou EXE foi enviado. Os 31 arquivos importados no Update Center seguem com redistribuição não aprovada. Nenhum manifesto `latest.json` ou Release de distribuição foi publicado.
