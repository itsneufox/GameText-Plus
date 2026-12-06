# GameText+

[English](README.md) | Português (Brasil)

[![open.mp](https://img.shields.io/badge/open.mp-✔-green.svg)](https://www.open.mp/)
[![SA-MP](https://img.shields.io/badge/SA--MP-✔-green.svg)](https://www.sa-mp.mp/)
[![fixes.inc](https://img.shields.io/badge/fixes.inc-✖-red.svg)](https://github.com/pawn-lang/sa-mp-fixes)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

GameText+ é uma include para SA-MP e open.mp que melhora o GameText nativo. Ela traz estilos novos, efeitos de fade e argumentos de formatação, e substitui as funções nativas sem você precisar mexer no código.

## Funcionalidades

- 18 estilos: os nativos (0-6) mais 11 estilos personalizados (7-17)
- Efeitos de fade-in e fade-out
- Argumentos de formatação (var args) em todas as funções de GameText
- Substitui direto as funções nativas de GameText
- Funciona tanto no SA-MP quanto no open.mp

## Requisitos

- SA-MP ou open.mp
- Sem fixes.inc. A GameText+ substitui o código de GameText da fixes.inc, então as duas são incompatíveis e a fixes.inc precisa ser removida. Se a include encontrar a fixes.inc, a compilação para com um erro.

## Instalação

Com o sampctl:

```bash
sampctl install itsneufox/GameText-Plus
```

Ou na mão:

1. Baixe a versão mais recente do `gametext_plus.inc`.
2. Coloque o arquivo na pasta de includes do seu projeto.
3. Adicione esta linha no seu script:

```pawn
#include <gametext_plus>
```

## Uso

A GameText+ substitui as funções nativas, então você não precisa alterar nada no código. Alguns exemplos:

```pawn
// Normal GameText

GameTextForAll("Infernus", 3000, 7);

GameTextForAll("Los Santos", 3000, 8);

GameTextForPlayer(playerid, "+$50,000", 3000, 11);

GameTextForPlayer(playerid, "-$25,000", 3000, 12);


// With var args

GameTextForAll("Mission Passed!~n~Everyone, get out!", 5000, 15);

GameTextForAll("Follow the damn train, %s!", 5000, 17, "CJ");

GameTextForPlayer(playerid, "Money: $%d", 3000, 13, 999999);

GameTextForPlayer(playerid, "Mission Passed!~n~Respect +%d!", 5000, 15, 1000);

```

### Opções

Os dois defines vão antes da include.

Para a GameText+ substituir também os estilos nativos do GameText (0-6):

```pawn
#define OVERRIDE_NATIVE_GAMETEXT // This line should be added before including GameText+!
#include <gametext_plus>
```

Para desativar os efeitos de fade-in e fade-out:

```pawn
#define GTP_DISABLE_FADE // This line should be added before including GameText+!
#include <gametext_plus>
```

### Referência de estilos

[Veja a wiki aqui](https://github.com/itsneufox/GameText-Plus/wiki).

### Script de teste

`testing/omp/omp_test.pwn` é um gamemode de teste para open.mp que mostra os estilos.

| Comando | Descrição |
|---------|-----------|
| `/test` | Abre o menu de teste de estilos |
| `/stop` | Para o teste em andamento |

## Créditos

- @AmyrAhmady - Pela ideia, pela oportunidade e pelo código Assembly atualizado
- @Sreyas-Sreelal - Pelo código Assembly
- @edgyaf - Pela funcionalidade de fade das textdraws
- @imshooter - Pela criação do Estilo 16
- @Vince0789 - Pela criação do Estilo 17
- @NexiusTailer - Por todas as melhorias na própria include
- @Y_Less - fixes.inc original

## Licença

Este projeto está licenciado sob a Licença MIT. Veja [LICENSE](LICENSE).
