# Halis

Halis é um app Android de rede social baseado no projeto aberto **Tusky**
(https://github.com/tuskyapp/Tusky), um cliente Android completo para
servidores compatíveis com Mastodon/ActivityPub: timeline, posts com
foto/vídeo, curtidas, boosts, comentários/respostas, notificações,
busca, perfis e rascunhos offline.

Este fork muda apenas a apresentação para Halis:

- nome visível do app: **Halis** (`APP_NAME` em `app/build.gradle`)
- applicationId: `app.halis.android`
- versão: `1.0.0` (versionCode 1000)
- ícone do launcher: letra **H** branca sobre fundo roxo
- textos visíveis em inglês e português (pt-BR) trocados de Tusky para Halis,
  mantendo o crédito "based on Tusky" na tela Sobre
- link da conta de suporte do Tusky removido

O que **não** mudou: o código-fonte completo do Tusky, o pacote interno
Kotlin (`com.keylesspalace.tusky`), as funções de rede e a licença.
A `LICENSE.txt` (GPL-3.0) está preservada sem alterações, assim como os
avisos de copyright no código.

## Importante: não existe um servidor Halis

A Halis aqui é um **cliente**. Não há servidor Halis, conta Halis pronta
nem feed próprio da Halis embutido. Para usar de verdade, um adulto
precisa ajudar a escolher um servidor Mastodon compatível, criar/entrar
com uma conta nesse servidor **no próprio celular** e fazer login pelo
app. Posts, curtidas e comentários acontecem nesse servidor escolhido.

## Build

Requer JDK 21 e Android SDK 36:

```bash
./gradlew assembleBlueDebug
```

O APK sai em `app/build/outputs/apk/blue/debug/`. O workflow
`.github/workflows/halis-build.yml` faz o mesmo no GitHub Actions e
publica o APK como artefato `Halis-APK`.

Base upstream: tuskyapp/Tusky, branch `develop`, commit
`43ae0bb4556392393a3d759ce42a93f3a003e83a`.
