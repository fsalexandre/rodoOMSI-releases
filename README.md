<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/rodoOMSI-fundo-escuro.svg">
    <img alt="rodoOMSI" src="./assets/rodoOMSI-fundo-claro.svg" width="660">
  </picture>
</p>

# rodoOMSI

O **rodoOMSI** é um simulador de ônibus baseado no [openOMSI 0.3.60](https://github.com/openOMSI-org/openOMSI). Você pode dirigir sozinho, convidar amigos ou entrar em um servidor dedicado. O jogo usa os mapas, os ônibus e os mods da sua instalação do **OMSI 2**.

## Downloads da versão 1.0.0

| Para quem quer | Pacote |
| --- | --- |
| Jogar no Windows | [rodoOMSI-1.0.0-windows-x64.zip](https://github.com/fsalexandre/rodoOMSI-releases/releases/download/v1.0.0/rodoOMSI-1.0.0-windows-x64.zip) |
| Hospedar uma partida no Linux | [rodoOMSI-1.0.0-server-linux-x64.zip](https://github.com/fsalexandre/rodoOMSI-releases/releases/download/v1.0.0/rodoOMSI-1.0.0-server-linux-x64.zip) |
| Consultar ou compilar o código | [rodoOMSI-1.0.0-source.zip](https://github.com/fsalexandre/rodoOMSI-releases/releases/download/v1.0.0/rodoOMSI-1.0.0-source.zip) |

[Notas da versão](https://github.com/fsalexandre/rodoOMSI-releases/releases/tag/v1.0.0) · [Última versão disponível](https://github.com/fsalexandre/rodoOMSI-releases/releases/latest)

## O que muda no jogo

- Os retrovisores continuam funcionando com a ignição desligada. Ao engatar a ré, a câmera traseira ativa recebe a mesma prioridade dos espelhos.
- No modo *Enhanced*, a luz de faróis e postes alcança as letras e os desenhos opacos nos vidros à noite.
- O servidor usa menos memória ao carregar mapas grandes e pode compartilhar os dados de ônibus iguais sem trocar a pintura de cada jogador.

## Instalar no Windows

É preciso ter o **OMSI 2 instalado**. Os downloads não incluem o jogo original, veículos ou mapas.

1. Baixe o pacote do Windows e extraia o conteúdo diretamente na pasta do OMSI 2.
2. Confira se `rodoomsi.exe` está ao lado de `Omsi.exe` e abra **`rodoomsi.exe`**.
3. Em **Drive**, escolha o mapa e o ônibus. Use **Invite friends** para convidar amigos ou **Join friends** para entrar com um código. Para procurar um servidor dedicado, abra **Servers**.

## Servidor dedicado no Linux

Para manter a partida aberta mesmo depois de sair do jogo, extraia o pacote do servidor em uma pasta separada. Execute `./run-server.sh`, indique a pasta do OMSI 2 e escolha o mapa. O `README.md` incluído no pacote descreve as demais configurações.

## Atualizações e licença

O jogo busca as novas versões neste repositório e verifica a assinatura dos arquivos antes de instalar. Quem baixa manualmente pode conferir os arquivos com o [SHA256SUMS](https://github.com/fsalexandre/rodoOMSI-releases/releases/download/v1.0.0/SHA256SUMS).

O rodoOMSI é distribuído sob a [licença GNU AGPL-3.0](LICENSE). Para obter o código completo do jogo, use o pacote de código-fonte da tabela acima. Os arquivos automáticos do GitHub contêm apenas este repositório de distribuição.
