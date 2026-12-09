# Releases do PC

Convenção de tag: `pc-vX.Y.Z`.

O ETERNAL UPDATE CENTER cria uma Release imutável por versão, incluindo `manifest.json` e os arquivos aprovados. O manifesto estável `distribution/computador/latest.json` é atualizado depois que os assets forem enviados com sucesso.

O sincronizador PC aceita apenas URLs HTTPS do GitHub Releases deste repositório e redirecionamentos para os hosts oficiais da CDN do GitHub. Tamanho e SHA-256 são conferidos antes de aplicar qualquer arquivo.
