<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/rodoOMSI-fundo-escuro.svg">
    <img alt="rodoOMSI" src="./assets/rodoOMSI-fundo-claro.svg" width="660">
  </picture>
</p>

# rodoOMSI — releases

Versões do **rodoOMSI**, uma versão própria baseada no [openOMSI](https://github.com/openOMSI-org/openOMSI) 0.3.60.
Este repositório guarda só as releases: o jogo instalado procura atualizações aqui.

## Instalar

1. Baixe `openOMSI-<versão>-windows-x64.zip` da [última release](../../releases/latest).
2. Extraia **direto na pasta do OMSI 2** (ao lado do `Omsi.exe`), substituindo os arquivos.
   Se o Windows sugerir uma pasta com o nome do zip, apague esse nome do caminho.
3. Abra o `openomsi.exe`.

Depois da primeira instalação, as próximas versões chegam pelo atualizador do jogo.

## Servidor dedicado (Linux)

`openOMSI-<versão>-server-linux-x64.zip`: veja o `README.md` dentro do zip.

## Segurança

Cada release traz `openOMSI-<versão>-manifest.json` assinado (`.sig`, Ed25519). O atualizador
só instala uma versão cuja assinatura confere com a chave embutida no programa.
`SHA256SUMS` lista o SHA-256 de cada arquivo.

## Licença

O openOMSI e o rodoOMSI são licenciados pela GNU AGPL-3.0 (`LICENSE`). O código-fonte de
cada versão está na própria release, em `rodoOMSI-<versão>-source.zip`.
`release/health.json` lista versões que não devem ser instaladas (vazio por enquanto).
