# Canal de distribuição — Mobile

Manifesto estável reservado para mods/configurações:

`https://raw.githubusercontent.com/luquinhash2016-maker/eternal-cobblemon-distribution/main/distribution/mobile/latest.json`

O repositório já está com o nome canônico. **Ainda não há manifesto ou Release publicados para este canal**; o endpoint responde 404 até que o ETERNAL UPDATE CENTER publique a primeira versão válida.

O painel deve criar uma Release imutável com tag `mobile-vX.Y.Z`, anexar `manifest.json` e os assets permitidos, verificar tamanho e SHA-256 e somente então atualizar este `latest.json`.

A atualização do pacote Mobile é independente da atualização do aplicativo Android. O APK do launcher possui feed e tags separados em `launcher/mobile/latest.json` e `mobile-launcher-vX.Y.Z`.

A publicação do APK continua bloqueada até a confirmação do certificado de assinatura original e a produção de uma compilação Release assinada com essa mesma chave.
