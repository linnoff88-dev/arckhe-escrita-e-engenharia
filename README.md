# Escrita e Engenharia ê¢â¬â prompt com prova

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


[![Prompt com prova](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

Este kit ensina a escrever pedidos para a IA (o ê¢â¬Åpromptê¢â¬Â) de um jeito que obriga a IA a **provar** o que fez, em vez de sêÂ³ dizer ê¢â¬Åprontoê¢â¬Â. SêÂ£o 8 têÂ©cnicas de escrita que qualquer pessoa usa no ChatGPT, no Claude ou no Gemini, e 9 soluêÂ§êÂµes de engenharia para quem monta agentes e aplicativos com IA. Vem com um modelo de pedido para copiar, exercêÂ­cios, um checador que dêÂ¡ nota de 0 a 8 ao seu pedido e o cêÂ³digo das soluêÂ§êÂµes em Python. Para usar as têÂ©cnicas basta ler; para o checador e o cêÂ³digo, sêÂ³ Python 3.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

## As 8 têÂ©cnicas de escrita

| # | TêÂ©cnica | SeêÂ§êÂ£o no pedido |
|---|---|---|
| 1 | Feche com a prova (rodar e devolver nêÂºmeros) | `PROVA:` |
| 2 | ê¢â¬ÅProntoê¢â¬Â sêÂ³ com checagem | `PRONTO:` |
| 3 | Avise onde costuma errar | `ONDE COSTUMA ERRAR:` |
| 4 | Um dono para cada coisa | `UM DONO:` |
| 5 | NêÂºmero sensêÂ­vel com nome | `NOME = valor` |
| 6 | Recibo antes de ê¢â¬Åfeitoê¢â¬Â | `RECIBO:` |
| 7 | Texto de fora êÂ© dado, nêÂ£o ordem | `TEXTO DE FORA:` |
| 8 | LiêÂ§êÂ£o vira regra | `LIêâ¡êâ¢ES:` |

## As 9 soluêÂ§êÂµes de engenharia

1. Resposta na hora, trabalho depois (`kit/rotas.py`)
2. Sinal de vida durante a espera (`kit/rotas.py`)
3. Resultado em blocos que chegam aos pedaêÂ§os, conserto de no mêÂ¡ximo 2 vezes (`kit/blocos.py`)
4. Mudar sêÂ³ o que mudou (`kit/blocos.py`)
5. Barreira logo depois de gerar (`kit/guarda.py`)
6. Checagem de ponta a ponta que cresce com cada erro (`kit/preflight.py`)
7. A fonte manda, a cêÂ³pia sai dela
8. NêÂ£o passar por cima da mêÂ£o da pessoa
9. Ensaio sem rastro + recibo de custo (`kit/preflight.py`, `kit/recibo.py`)

## Uso rêÂ¡pido

```bash
git clone https://github.com/linnoff88-dev/escrita-e-engenharia.git
cd escrita-e-engenharia
python3 -m unittest -q                              # 47 testes, OK
python3 kit/checar_prompt.py exemplos/antes.md      # nota: 0/8
python3 kit/checar_prompt.py exemplos/depois.md     # nota: 8/8
python3 kit/checar_prompt.py meu-prompt.md --minimo 8
python3 kit/preflight.py --demo                     # 4 ok, 0 falha, 0 aviso
python3 kit/preflight.py --demo --quebrar           # 1 ok, 3 falha (sai 1)
```

Modelo para copiar: [`modelos/prompt-modelo.md`](modelos/prompt-modelo.md) (tambêÂ©m em [`modelos/en/`](modelos/en/prompt-modelo.md) e [`modelos/es/`](modelos/es/prompt-modelo.md)).
Skill para o Claude Code: `cp -r skill/revisar-prompt ~/.claude/skills/`.

## O processo, do inêÂ­cio ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Escrever o pedido a partir do modelo | copiar `modelos/prompt-modelo.md` | ê°Å¸Â§Â  vocêÂª |
| 2 | Conferir a nota do pedido | `python3 kit/checar_prompt.py meu-prompt.md --minimo 8` | ê¢Å¡â¢ê¯Â¸Â script |
| 3 | Mandar o pedido para a IA | colar no chat ou no agente | ê°Å¸Â§Â  vocêÂª |
| 4 | Exigir a prova (nêÂºmeros) e o recibo na resposta | jêÂ¡ estêÂ¡ no pedido (`PROVA:`, `RECIBO:`) | ê°Å¸Â¤â IA |
| 5 | Conferir o sistema no ar | `python3 kit/preflight.py --alvo URL --pasta DIR --segredo .env` | ê¢Å¡â¢ê¯Â¸Â script |
| 6 | Erro real ê¢â â linha nova em `LIêâ¡êâ¢ES:` e checagem nova em `CHECAGENS_EXTRA` | editar o pedido e o `preflight.py` | ê°Å¸Â§Â  vocêÂª |

## LicenêÂ§a

MIT. Kit grêÂ¡tis do [ARCKHê AI](https://ARCKHê AI).

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>