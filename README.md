# Hóquei de Mesa - A3

Projeto da UC **Usabilidade, desenvolvimento web, mobile e jogos**.


## Downloads para a apresentação

- [Jogar no computador (HTML)](https://github.com/nunes-felipe/UC-Hub-Usabilidade-desenvolvimento-web-mobile-e-jogos/releases/download/v1.0.0/HockeyDeMesa.html) — baixe e abra no Chrome, Edge ou Firefox.
- [Instalar no Android (APK)](https://github.com/nunes-felipe/UC-Hub-Usabilidade-desenvolvimento-web-mobile-e-jogos/releases/download/v1.0.0/HockeyDeMesa.apk)
- [Baixar o projeto completo (ZIP)](https://github.com/nunes-felipe/UC-Hub-Usabilidade-desenvolvimento-web-mobile-e-jogos/releases/download/v1.0.0/HockeyDeMesa-A3-Completo.zip)
- [Baixar a apresentação (PowerPoint)](https://github.com/nunes-felipe/UC-Hub-Usabilidade-desenvolvimento-web-mobile-e-jogos/releases/download/v1.0.0/Hoquei-de-Mesa-Apresentacao-Final.pptx)

## Integrantes

- **Luiz Felipe Nunes dos Santos**
- **Luiz Felipe Saporetti**

## Baixar o projeto completo

[**Baixar HockeyDeMesa-A3-Completo.zip**](https://github.com/nunes-felipe/UC-Hub-Usabilidade-desenvolvimento-web-mobile-e-jogos/releases/download/v1.0.0/HockeyDeMesa-A3-Completo.zip)

O ZIP reúne o projeto Unity, o aplicativo Android (APK), a versão para navegador, o modo de ranking online e os materiais de apresentação.

## Sobre o jogo

Jogo de hóquei de mesa em que o jogador controla o rebatedor da esquerda e enfrenta o computador. Antes de começar, escolhe o apelido, o uniforme e a quantidade de gols para vencer. O projeto trabalha movimentação, colisões calculadas pelo código, lógica do adversário, interface, gols e ranking.

## Como executar

### Versão para navegador

1. Extraia o ZIP.
2. Abra **HockeyDeMesa.html** no Chrome, Edge ou Firefox.
3. Mova o mouse ou arraste o dedo na metade esquerda da mesa.

Essa versão guarda os recordes localmente no navegador.

### Projeto Unity

1. No Unity Hub, adicione a pasta **HockeyDeMesa** extraída do ZIP.
2. Utilize o editor **6000.3.9f1**.
3. Abra a cena **Assets/Cenas/HockeyDeMesa.unity** e execute o jogo.
4. Para gerar o APK, instale Android Build Support, Android SDK & NDK Tools e OpenJDK. Selecione Android em **File > Build Profiles** e utilize **Hóquei > Gerar APK Android**.

### Android

O pacote inclui **HockeyDeMesa.apk**, pronto para transferir e instalar em um aparelho Android.

### Demonstração do ranking online

No Windows, com Python 3 e acesso à internet, execute **Ranking-online/Jogar.cmd** e mantenha a janela aberta durante a partida.

## Tecnologias

| Parte | Tecnologias |
| --- | --- |
| Jogo Unity e Android | Unity e C# |
| Versão para navegador | HTML, CSS, JavaScript e Canvas 2D |
| Sons da versão web | Web Audio API |
| Intermediação do ranking web online | Python 3 |
| Comunicação com o placar online | HTTP/HTTPS e API externa |
| Recordes locais no navegador | localStorage |

## Pontuação e ranking

- Uma partida concluída vale **1 ponto + 10 pontos por gol do jogador**, inclusive em uma derrota.
- Exemplo: dois gols em uma partida concluída resultam em **21 pontos**.
- Sair pelo menu antes do fim não gera pontos.
- Cada apelido mantém seu melhor resultado; as partidas não são somadas.
- O modo online usa um serviço mensal que retorna até dez partidas. O jogo agrupa esses resultados por apelido, então podem aparecer menos de dez jogadores.

## Organização do código Unity

| Arquivo | Responsabilidade |
| --- | --- |
| `Partida.cs` | Movimentação, adversário, colisões, gols e encerramento da partida |
| `InterfaceHockey.cs` | Menu, placar, resultado e apresentação do ranking |
| `RankingMensal.cs` | Pontuação, resultados pendentes e comunicação com o serviço de placar |
| `GerarAPK.cs` | Configuração da compilação Android |

## Conteúdo do pacote

- **HockeyDeMesa/**: código, recursos, cena e configurações do projeto Unity.
- **HockeyDeMesa.html**: jogo para navegador com ranking local.
- **HockeyDeMesa.apk**: aplicativo Android.
- **Ranking-online/**: versão web com intermediação Python para o ranking online.
- **Hoquei-de-Mesa-Apresentacao.pptx**: apresentação do projeto.
- **APRESENTACAO.txt** e **LEIA-ME.txt**: orientações de apresentação e execução.
- **README.md** e **INTEGRANTES.txt**: identificação e instruções do grupo.
