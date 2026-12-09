# Releases do Mobile

Convenção de tag: `mobile-vX.Y.Z`.

O ETERNAL UPDATE CENTER cria uma Release imutável por versão, incluindo `manifest.json` e os arquivos aprovados. O manifesto estável `distribution/mobile/latest.json` é atualizado depois que os assets forem enviados com sucesso.

O sincronizador Mobile aceita apenas URLs HTTPS do GitHub Releases deste repositório e redirecionamentos para hosts oficiais da CDN do GitHub. Tamanho e SHA-256 são conferidos antes de aplicar arquivos. A atualização do APK do launcher exige, em separado, o certificado original de assinatura.
