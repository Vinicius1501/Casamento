# Casamento · Jéssica & Vinícius

Manual dos padrinhos interativo, em página web e em app Android, e o livrinho de colorir dos pajens e daminhas.

## Links para os padrinhos

| Quem | Link |
|---|---|
| iPhone (ou qualquer navegador) | https://vinicius1501.github.io/Casamento/ |
| Android (APK) | https://vinicius1501.github.io/Casamento/Manual-Padrinhos-JV.apk |

No iPhone, dá para tocar em **Compartilhar → Adicionar à Tela de Início**: o manual vira um ícone "Padrinhos J&V", igual a um app.

## Estrutura

| Pasta | O que tem |
|---|---|
| `manual/index.html` | O manual dos padrinhos (página única, com envelope, contagem regressiva, cronograma, traje, local e dicas) |
| `download/Manual-Padrinhos-JV.apk` | O APK mais recente (atualizado sozinho a cada build) |
| `android/` | App Android que abre o manual em tela cheia, sem barra de navegador |
| `.github/workflows/apk.yml` | Gera o APK sozinho a cada alteração |
| `.github/workflows/pages.yml` | Publica a página e o APK no GitHub Pages |

## Como o APK é gerado

1. Alterou alguma coisa em `manual/` ou `android/` e deu push na `main`.
2. O GitHub Actions compila o app (aba **Actions → Gerar APK**).
3. O APK sai em **Releases**, com o nome `Manual-Padrinhos-JV.apk`.

Também dá para gerar na mão: **Actions → Gerar APK → Run workflow**.

## Como os padrinhos instalam

1. Abrir o link do APK no celular Android e baixar.
2. Tocar no arquivo baixado. O Android pede para **permitir instalar apps desta fonte** (Chrome ou Arquivos); é só permitir.
3. Abrir o app **Padrinhos J&V**.

> O app funciona no Android 7 ou mais novo. Para iPhone, mandem o link da página web.

## No app

- Botões do Google Maps, Waze e "Salvar na agenda" abrem nos apps do celular.
- O conteúdo fica dentro do APK, então abre sem internet. Só as fontes e os links externos precisam de conexão.
- Para atualizar o manual, basta trocar o `manual/index.html` e dar push: sai um APK novo que instala por cima do anterior.

## Assinatura

O APK é assinado com uma chave fixa guardada nos *secrets* do repositório
(`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`).
É ela que permite instalar versões novas por cima das antigas. Guardem uma cópia da chave:
se ela se perder, quem já instalou precisa desinstalar antes de instalar a versão nova.

## Livrinho de colorir (pajens e daminhas)

App Android de pintar por números com os 12 desenhos do casal. Funciona sem internet e em tablet ou celular, em pé ou deitado.

**Baixar:** https://github.com/Vinicius1501/casamento/raw/main/download/Colorir-JV.apk

| Pasta | O que tem |
|---|---|
| `colorir/index.html` | O app (galeria, pintura, dica, progresso salvo) |
| `colorir/dados/` | Os desenhos, com as áreas, cores e números de cada um |
| `android-colorir/` | App Android que abre o livrinho em tela cheia |
| `.github/workflows/apk-colorir.yml` | Gera o `Colorir-JV.apk` sozinho a cada alteração |

É um app separado do Manual dos Padrinhos (os dois podem ficar instalados juntos). Enquanto os *secrets* da chave não estiverem configurados, cada versão sai com uma chave provisória: para atualizar é preciso desinstalar antes, e o que já foi pintado se perde.
