# ETERNAL COBBLEMON — distribuição

Repositório público reservado aos metadados de atualização dos launchers **PC** e **Mobile**. O código-fonte dos launchers, segredos e chaves privadas não pertencem aqui.

## Estado do repositório

O repositório já está com o nome canônico:

`luquinhash2016-maker/eternal-cobblemon-distribution`

A conta proprietária `luquinhash2016-maker` tem permissão de escrita no repositório. A autenticação do GitHub CLI instalado no Windows deve ser conferida no próprio computador antes da primeira publicação pelo ETERNAL UPDATE CENTER.

## Canais e endpoints

- PC: `https://raw.githubusercontent.com/luquinhash2016-maker/eternal-cobblemon-distribution/main/distribution/computador/latest.json`
- Mobile (mods/configurações): `https://raw.githubusercontent.com/luquinhash2016-maker/eternal-cobblemon-distribution/main/distribution/mobile/latest.json`
- Mobile (atualização do APK do launcher): `https://raw.githubusercontent.com/luquinhash2016-maker/eternal-cobblemon-distribution/main/launcher/mobile/latest.json`

Os três feeds são independentes. O endpoint do APK Android não pode receber o manifesto do modpack.

**Estado de publicação verificado em 9 de dezembro de 2026:** ainda não há Releases nem arquivos `latest.json` publicados. Os endpoints retornam 404 até a primeira publicação válida. Isso é intencional; não publicar manifestos vazios ou que apontem para assets inexistentes.

## Publicação pelo ETERNAL UPDATE CENTER

- PC cria Releases com tags `pc-vX.Y.Z`.
- Mobile cria Releases com tags `mobile-vX.Y.Z`.
- A atualização do APK Android usa tags separadas `mobile-launcher-vX.Y.Z`.
- Os assets de cada Release são imutáveis e incluem um manifesto de Release.
- O manifesto estável de cada canal só é atualizado depois que todos os assets correspondentes forem enviados com sucesso.
- Cada arquivo distribuído deve ter URL HTTPS, tamanho e SHA-256 verificados.

As Releases de distribuição PC/Mobile não devem substituir a Release `latest` do aplicativo PC. A atualização do executável do launcher PC permanece separada do sincronizador do modpack.

## Validação automática

O GitHub Actions executa `.github/workflows/validate-distribution.yml` quando os schemas ou manifestos mudam. Ele valida os JSONs, plataforma, versão do Minecraft, caminhos, URLs de Releases por canal, arquivos duplicados e os campos obrigatórios do APK (nome, tamanho e SHA-256). Canais sem manifesto publicado são ignorados; isso não cria nem publica arquivos automaticamente.

## Regras de segurança

1. Não armazenar fontes dos launchers, senhas, tokens, keystores ou certificados privados neste repositório.
2. Não enviar APKs/EXEs ou mods por commits comuns.
3. Assets de Release só podem conter arquivos cuja redistribuição esteja autorizada.
4. Manter PC e Mobile separados, com versões e manifestos independentes.
5. Validar tamanho, SHA-256, plataforma, caminhos e origem dos downloads.
6. Não sobrescrever Releases existentes; uma versão já publicada é imutável.
7. Não publicar manifestos vazios ou que apontem para assets ausentes.
8. Preservar arquivos locais modificados pelo jogador; aplicar remoções remotas somente aos arquivos gerenciados e ainda correspondentes ao hash conhecido.

## Pendências antes da primeira distribuição real

- Confirmar no Windows que `gh auth status` mostra `luquinhash2016-maker` e que `gh api repos/luquinhash2016-maker/eternal-cobblemon-distribution --jq .permissions.push` retorna `true`.
- Reiniciar o ETERNAL UPDATE CENTER para carregar o código atualizado e validar a conexão do CLI.
- Revisar licenças e aprovar explicitamente os 31 arquivos importados; atualmente continuam sem aprovação de redistribuição.
- Concluir compilação e testes dos dois launchers de trabalho.
- Para o APK Android, identificar e confirmar a chave original de assinatura usada na versão distribuída aos jogadores. Não substituir por chave Debug ou keystore diferente.

Nenhum mod, APK ou EXE foi publicado neste repositório até a data da verificação. Os launchers originais não devem ser substituídos até que as novas compilações passem por testes.
