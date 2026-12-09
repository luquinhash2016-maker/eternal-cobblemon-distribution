# Atualização do aplicativo Android (APK)

Este feed é **separado** do manifesto de mods em `distribution/mobile/latest.json`.

O ZalithLauncher lê `BuildKeys.ETERNAL_LAUNCHER_UPDATE_URL` e desserializa o conteúdo diretamente no modelo `RemoteData`. Portanto, o arquivo precisa seguir o contrato de `schemas/android-launcher-update.schema.json`; não pode receber o manifesto do modpack.

Endpoint planejado após a renomeação do repositório:

`https://raw.githubusercontent.com/luquinhash2016-maker/eternal-cobblemon-distribution/main/launcher/mobile/latest.json`

Assets planejados em Releases imutáveis com tags `mobile-launcher-vX.Y.Z`. O APK deve ser anexado como asset da Release e seu campo `uri` deve apontar para o download HTTPS desse asset.

## Regras antes de publicar

1. Confirmar que o APK novo tem o mesmo applicationId e certificado de assinatura que a instalação de produção já distribuída, ou uma rotação de chave oficialmente válida.
2. Conferir que `code` (versionCode) é maior que o instalado.
3. Validar SHA-256 e tamanho do APK publicado.
4. Testar o download e o fluxo de instalação no Android. O sistema ainda pede confirmação do usuário para instalar a atualização.
5. Não publicar APK Debug como atualização de Release.
6. Não apontar `ETERNAL_LAUNCHER_UPDATE_URL` para o manifesto de mods.

**Estado atual:** nenhum APK foi publicado neste canal. O endereço configurado no build permanece vazio até a chave Android original ser identificada e o APK de Release estar assinado/testado.
