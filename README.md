# ETERNAL COBBLEMON — distribuição

Repositório público reservado aos metadados de atualização dos launchers **PC** e **Mobile**. O código-fonte dos launchers, segredos e chaves privadas não pertencem aqui.

## Estado do repositório

O repositório já está com o nome canônico:

`luquinhash2016-maker/eternal-cobblemon-distribution`

A conta proprietária `luquinhash2016-maker` tem permissão de escrita no repositório. Em 9 de dezembro de 2026, a autenticação do GitHub CLI no Windows foi verificada como `luquinhash2016-maker`, com escopo `repo`, e a API do repositório confirmou `permissions.push=true`.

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

## Situação das compilações

- PC 0.1.25: build de teste gerado localmente; Authenticode `NotSigned`. Não anexado a Release.
- Mobile 1.2.0: `:ZalithLauncher:compileDebugKotlin` passou em 09/12/2026 (`BUILD SUCCESSFUL`, 69 tarefas, 8m02s) na raiz isolada. A validação usou `-PskipPetLib=true`, portanto a prévia nativa de mascotes não foi compilada. `fetchLegalDocs` avisou que os documentos legais não seriam incluídos nesta raiz; não foi gerado APK nem feita assinatura.
- A chave `eternal_launcher.jks` de produção não foi localizada na cópia de trabalho nem nas pastas locais pesquisadas. O único APK encontrado nesta auditoria é Debug (`br.com.eternalcobblemon.launcher.debug`), não serve como prova de assinatura da versão de produção.

## Pendências antes da primeira distribuição real

- Reiniciar o ETERNAL UPDATE CENTER para carregar o código atualizado; a autenticação local do GitHub CLI e a permissão `push=true` já foram confirmadas.
- Revisar licenças e aprovar explicitamente os 31 arquivos importados; atualmente continuam sem aprovação de redistribuição.
- Concluir os testes de runtime e a compilação Release Android com PetLib e documentos legais configurados. O instalador PC 0.1.25 foi gerado como build de teste, mas está sem assinatura de código e não foi publicado.
- Para o APK Android, identificar e confirmar a chave original de assinatura usada na versão distribuída aos jogadores. Não substituir por chave Debug ou keystore diferente.

Nenhum mod, APK ou EXE foi publicado neste repositório até a data da verificação. Os launchers originais não devem ser substituídos até que as novas compilações passem por testes.
