# Canal de distribuição — Mobile

Manifesto estável reservado para mods/configurações:

`https://raw.githubusercontent.com/luquinhash2016-maker/eternal-cobblemon-distribution/main/distribution/mobile/latest.json`

O repositório já está com o nome canônico. **Ainda não há manifesto ou Release publicados para este canal**; o endpoint responde 404 até que o ETERNAL UPDATE CENTER publique a primeira versão válida.

O painel deve criar uma Release imutável com tag `mobile-vX.Y.Z`, anexar `manifest.json` e os assets permitidos, verificar tamanho e SHA-256 e somente então atualizar este `latest.json`.

A atualização do pacote Mobile é independente da atualização do aplicativo Android. O APK do launcher possui feed e tags separados em `launcher/mobile/latest.json` e `mobile-launcher-vX.Y.Z`.

A publicação do APK continua bloqueada: a chave configurada para produção (`eternal_launcher.jks`) não foi encontrada na cópia de trabalho nem nas pastas locais pesquisadas. O APK disponível para comparação é Debug e usa o identificador `.debug`; não comprova a assinatura da versão de produção. Não substituir por outro keystore.
