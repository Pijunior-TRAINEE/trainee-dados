# Dados e painéis

Nesta trilha, você parte do problema de um cliente e chega a um **painel que ele consegue usar sozinho**. O caminho passa por
limpar uma base real, explorar os dados e comunicar o que eles mostram, sem afirmar mais do que permitem.

## A trilha

Siga a ordem: cada capítulo usa o resultado do anterior. A carga total é de cerca de **20 horas**.

| Capítulo | O que você faz | Tempo |
|---|---|---|
| [01. Do problema aos dados](01-introducao.md) | Transforma a dor de uma loja em três perguntas | 1 h |
| [02. Pandas](02-pandas.md) | Limpa a base de vendas e gera uma versão confiável | 4 h |
| [03. Gráficos e medidas](03-visualizacao.md) | Responde às três perguntas e escolhe os indicadores | 4 h |
| [04. Painel com Streamlit](04-painel-streamlit.md) | Transforma as respostas em um painel, com arquivo e com banco | 5 h |
| [05. Desafio: campanha comercial](desafio-campanha-comercial.md) | Refaz o caminho inteiro com uma base nova, por conta própria | 6 h |

Os capítulos 01 a 04 usam a mesma base, `vendas.csv`. O desafio usa `leads_campanha.csv`. As duas ficam em
[`data/`](https://github.com/Pijunior-TRAINEE/trainee-dados/tree/main/data).

## Pré-requisitos

- **Python:** variáveis, listas, dicionários, funções e leitura de arquivos.
- **SQL:** `SELECT`, `JOIN` e `GROUP BY`, com o banco da trilha de SQL instalado. Usado a partir do capítulo 04.
- **Git e GitHub:** branch, commit e Pull Request.

Não é preciso ter experiência com dados nem com estatística.

## Como entregar

Cada capítulo tem a própria pasta em `entregas/`, no seu fork do repositório. O capítulo 01 é o `modulo-01`, e assim até o
desafio, que é o `modulo-05`:

```text
entregas/<seu-nome>/dados/modulo-0X/
├── src/                       # notebook ou código do capítulo (você cria)
├── docs/nota-m0X.md           # respostas e reflexões, quando o capítulo pedir
├── entregaveis/               # bases tratadas, gráficos exportados e capturas de tela
├── pyproject.toml             # dependências com uv (só se houver código)
└── README.md                  # como reproduzir
```

- **Branch:** `feat/dados-m0X-<seu-nome>`; **commits e título do PR:** `feat(dados-m0X): descrição curta`.
- **Não há arquivo pronto para baixar:** você cria o notebook ou o painel e documenta o raciocínio, não só o resultado.
- Notebooks precisam executar do início ao fim. Veja [Notebooks Jupyter: antes de entregar](https://pijunior-ufmg.github.io/pi-lib/tools/jupyter-notebook/#6-antes-de-entregar).
- **Nunca edite** os arquivos de `docs/` nem as bases originais em `data/`, e nunca crie `.git` dentro da entrega.
- O passo a passo de fork e Pull Request, o modelo da nota e como é o retorno estão em [como entregar](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/), na Pi lib.

!!! tip "Preparando o ambiente"
    Dentro da pasta do seu módulo, rode `uv init --bare` e o `uv add` indicado no capítulo. Veja
    [Ambientes virtuais Python e uv](https://pijunior-ufmg.github.io/pi-lib/tools/python-uv/).

## Material de apoio na Pi lib

- **Base:** [Python](https://pijunior-ufmg.github.io/pi-lib/fundamentos/python/),
  [Notebooks Jupyter, do Colab ao VS Code](https://pijunior-ufmg.github.io/pi-lib/tools/jupyter-notebook/),
  [Lógica de Programação](https://pijunior-ufmg.github.io/pi-lib/fundamentos/logica-programacao/) e
  [GitHub](https://pijunior-ufmg.github.io/pi-lib/tools/github/).
- **Aprofundamento, quando um projeto pedir:** [Probabilidade](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/dados/probabilidade/),
  [Amostragem](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/dados/amostragem/),
  [Intervalos de confiança](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/dados/intervalos-de-confianca/) e
  [Testes de hipótese](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/dados/testes-de-hipotese/).
- **Projeto real:** o [Pi-Delivery](https://pijunior-ufmg.github.io/pi-lib/poc/pidelivery/) mostra de onde vêm dados como os desta trilha. Veja o
  [ETL](https://pijunior-ufmg.github.io/pi-lib/poc/pidelivery/etl/), que transforma milhares de arquivos JSON em duas tabelas limpas, e as
  [duas saídas da etapa de IA](https://pijunior-ufmg.github.io/pi-lib/poc/pidelivery/tratamento-com-ia/#45-as-saidas), uma para leitura e outra para análise.
