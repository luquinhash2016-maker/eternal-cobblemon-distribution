# Canal de distribuição — PC

Manifesto estável reservado:

`https://raw.githubusercontent.com/luquinhash2016-maker/eternal-cobblemon-distribution/main/distribution/computador/latest.json`

O repositório já está com o nome canônico. **Ainda não há manifesto ou Release publicados para este canal**; o endpoint responde 404 até que o ETERNAL UPDATE CENTER publique a primeira versão válida.

O painel deve criar uma Release imutável com tag `pc-vX.Y.Z`, anexar `manifest.json` e os assets permitidos, verificar tamanho e SHA-256 e somente então atualizar este `latest.json`.

O manifesto de mods/configurações do PC é separado da atualização do executável do launcher. As Releases `pc-vX.Y.Z` não devem ser promovidas para substituir a Release `latest` do aplicativo.

Não ativar o feed em compilações distribuídas aos jogadores antes de testar o primeiro manifesto e todos os downloads em uma cópia isolada do diretório Minecraft.

Em 9 de dezembro de 2026, a cópia PC 0.1.25 passou em 12 testes automatizados do sincronizador e o instalador de teste foi gerado localmente, sem assinatura Authenticode. Ele não foi publicado. O GitHub CLI do Windows foi confirmado na conta proprietária com `permissions.push=true`.
