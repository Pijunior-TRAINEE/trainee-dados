# Fundamentos de Ciência de Dados

Bem-vindo(a) ao módulo de **Fundamentos de Ciência de Dados** da formação de trainees da Pi Júnior.

Este módulo apresenta conceitos e ferramentas para transformar dados em análises úteis à compreensão de problemas e à tomada de decisão. A sequência combina fundamentos conceituais, manipulação de dados, visualização e noções introdutórias de estatística.

## Trilha de aprendizagem

| Ordem | Capítulo | Conteúdo principal |
|---|---|---|
| 01 | [Introdução à Ciência de Dados](01-introducao.md) | Conceitos, fluxo de trabalho e aplicações em projetos. |
| 02 | [Manipulação, limpeza e filtragem com Pandas](02-pandas.md) | Leitura, inspeção, limpeza e transformação de dados. |
| 03 | [Visualização de Dados](03-visualizacao.md) | Construção e interpretação de gráficos. |
| 04 | [Fundamentos de Probabilidade](04-probabilidade.md) | Incerteza, eventos, probabilidade condicional e distribuições. |
| 05 | [Amostragem e Distribuições](05-amostragem.md) | População, amostra, métodos de amostragem e variabilidade. |
| 06 | [Intervalos de Confiança](06-intervalos-confianca.md) | Estimativas e quantificação da incerteza. |
| 07 | [Testes de Hipótese e P-valor](07-testes-hipotese-pvalor.md) | Hipóteses, significância estatística e interpretação de evidências. |

Ao final da trilha, há um **[desafio integrador](desafio-campanha-comercial.md)** que reúne todos os capítulos em uma análise completa.

## Bases de dados

As bases usadas nos exemplos e no desafio vivem em [`data/`](https://github.com/Pijunior-TRAINEE/trainee-dados/tree/main/data) e já acompanham o repositório:

- `vendas.csv` — base comercial do capítulo 02 (Pandas);
- `leads_campanha.csv` — base do desafio integrador.

## Como utilizar os materiais

1. Leia os capítulos na ordem proposta.
2. Execute os exemplos de código em um ambiente Python compatível.
3. Realize os exercícios e registre as interpretações, não apenas os resultados numéricos.
4. Sempre relacione as análises a uma pergunta de negócio ou a um problema que poderia surgir em um projeto de consultoria.

## Como entregar os exercícios (notebooks)

Todos os exercícios deste trainee são entregues como um **notebook Jupyter (`.ipynb`)**. **Não existe notebook
pronto para baixar:** você tem autonomia para **criar o seu próprio notebook**, organizar as células como
preferir e documentar o raciocínio — não apenas o resultado final. O notebook precisa executar do início ao fim.

Cada exercício tem a sua própria pasta dentro de `entregas/`, no seu fork do repositório. Os capítulos 01 a 07
são os módulos `modulo-01` a `modulo-07`, e o desafio integrador é o `modulo-08`:

```text
entregas/<seu-nome>/dados/modulo-0X/
├── src/<seu-notebook>.ipynb   # o notebook do exercício (você cria)
├── docs/nota-m0X.md           # reflexão escrita (recomendado)
├── entregaveis/               # gráficos exportados, relatórios, prints ou exports
├── pyproject.toml             # dependências com uv
└── README.md                  # como reproduzir
```

- **Branch:** `feat/dados-m0X-<seu-nome>`; **commits e título do PR:** `feat(dados-m0X): descrição curta`.
- O nome do notebook é escolha sua (ex.: `analise.ipynb`). Evidências adicionais vão em `entregaveis/`.
- **Nunca edite** os arquivos de `docs/` nem as bases originais em `data/`, e nunca crie `.git` dentro da entrega.
- Para o passo a passo de Fork, commit e Pull Request, consulte o `README.md` do repositório.

!!! tip "Preparando o ambiente"
    Dentro da pasta do seu módulo, rode `uv init --bare` e `uv add pandas numpy matplotlib seaborn scipy statsmodels jupyter`.
    Veja [Ambientes virtuais Python e uv](https://pijunior-ufmg.github.io/pi-lib/tools/python-uv/).

## Material de apoio na Pi lib

[Python: Fundamentos](https://pijunior-ufmg.github.io/pi-lib/fundamentos/python/), [Lógica de Programação](https://pijunior-ufmg.github.io/pi-lib/fundamentos/logica-programacao/) e [Git e GitHub](https://pijunior-ufmg.github.io/pi-lib/tools/git-github/).

## Pré-requisitos

Os capítulos iniciais não exigem experiência prévia em Ciência de Dados. Para acompanhar os exemplos de Pandas e as atividades computacionais, é recomendável conhecer os fundamentos de Python. Os pré-requisitos específicos de cada capítulo estão indicados em sua apresentação.

## Relação com a prática da Pi Júnior

Os exemplos procuram aproximar os conceitos de situações de consultoria, como análise comercial, experiência do cliente, operações, indicadores e construção de relatórios. O objetivo é desenvolver o raciocínio necessário para justificar escolhas analíticas e comunicar resultados de forma responsável.

---

**Observação:** os notebooks de cada exercício são produzidos por você e entregues em `entregas/`, conforme a seção "Como entregar os exercícios" acima.
