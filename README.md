# trainee-dados

Material didático (MkDocs, tema Material) e repositório de entregas do Programa de Trainee da diretoria de Projetos da **Pi Júnior UFMG**, trilha de **Ciência de Dados**.

Acesse o conteúdo formatado online: **[trainee-dados](https://pijunior-trainee.github.io/trainee-dados/).**

---

## Como entregar suas atividades (Fluxo de Fork + Pull Request)

Você **não** deve alterar os arquivos dentro de `docs/` (que contêm o material didático). Todas as suas entregas devem ficar isoladas dentro da sua pasta pessoal em `entregas/`.

### Passo a passo

1. **Faça um Fork** deste repositório para a sua conta pessoal do GitHub.
2. **Clone o seu fork** e crie uma branch para o módulo que vai entregar:
```bash
   git clone https://github.com/<seu-usuario>/trainee-dados.git
   cd trainee-dados
   git checkout -b feat/dados-m01-<seu-nome>
```

3. **Crie a estrutura da sua entrega** dentro de `entregas/<seu-nome>/`. Cada exercício é entregue como um **notebook Jupyter (`.ipynb`) que você cria do zero** (não há notebook pronto):

```
entregas/<seu-nome>/
├── capitulo-01/
│   ├── src/<seu-notebook>.ipynb   # Notebook Jupyter do exercício (você cria)
│   ├── docs/nota-m01.md           # Reflexão escrita (recomendado)
│   └── entregaveis/               # Gráficos exportados, relatórios, prints ou exports
├── capitulo-02/
│   └── ...
├── capitulo-07/
│   └── ...
└── desafio/
    ├── notebooks/analise_campanha.ipynb
    ├── reports/relatorio_executivo.pdf
    └── README.md
```

> Mais detalhes sobre o formato das entregas na seção **"Como entregar os exercícios (notebooks)"** do site.

4. **Commit e Push** seguindo Conventional Commits:
```bash
    git add entregas/<seu-nome>/
    git commit -m "feat(dados): adiciona entrega do módulo 01"
    git push -u origin feat/dados-m01-<seu-nome>
```

5. **Abra um Pull Request** da sua branch para a main do repositório oficial da Pi Júnior preenchendo o template de PR.

### Rodar a documentação localmente (com uv)

Caso queira visualizar o site didático localmente antes de abrir um PR:
```bash
    uv sync
    uv run mkdocs serve
```
O site abre em `http://127.0.0.1:8000`. Para validar o build exatamente como a CI faz:
```bash
    uv run mkdocs build --strict
```

### Estrutura do repositório

```
.
├── .github/                  # Workflows de CI/Pages e template de Pull Request
├── data/                     # Bases de dados usadas no material (veja abaixo)
│   ├── vendas.csv            # Base comercial do capítulo 02 (Pandas)
│   └── leads_campanha.csv    # Base do desafio final
├── docs/                     # Material didático publicado no GitHub Pages (não alterar nas entregas)
│   ├── index.md              # Visão geral e trilha de aprendizagem
│   ├── 01-introducao.md      # Introdução à Ciência de Dados
│   ├── 02-pandas.md          # Pandas: manipulação, limpeza e filtragem
│   ├── 03-visualizacao.md    # Visualização de Dados
│   ├── 04-probabilidade.md   # Fundamentos de Probabilidade
│   ├── 05-amostragem.md      # Amostragem e Distribuições
│   ├── 06-intervalos-confianca.md  # Intervalos de Confiança
│   ├── 07-testes-hipotese-pvalor.md # Testes de Hipótese e P-valor
│   └── desafio-campanha-comercial.md # Desafio final integrador
├── entregas/                 # Diretório exclusivo para as entregas dos trainees via Fork + PR
│   └── .gitkeep
├── mkdocs.yml                # Configuração do MkDocs
├── pyproject.toml            # Dependências e configuração do projeto (uv)
└── README.md
```

## Bases de dados (`data/`)

As bases usadas no material já estão disponíveis em [`data/`](https://github.com/Pijunior-TRAINEE/trainee-dados/tree/main/data):

| Arquivo | Onde é usado | Conteúdo |
|---|---|---|
| [`vendas.csv`](https://github.com/Pijunior-TRAINEE/trainee-dados/blob/main/data/vendas.csv) | Capítulo 02 (Pandas), seção 3 e desafio da seção 13 | Base comercial fíctícia com inconsistências intencionais (valores ausentes, duplicatas e formatos inválidos) para praticar limpeza e preparação. |
| [`leads_campanha.csv`](https://github.com/Pijunior-TRAINEE/trainee-dados/blob/main/data/leads_campanha.csv) | [Desafio final](docs/desafio-campanha-comercial.md) | Base de leads da campanha comercial, com colunas do funil (`respondeu`, `proposta_enviada`, `projeto_fechado`, `valor_projeto`, `satisfacao`) e inconsistências para diagnóstico. |

> **Não altere os arquivos originais** em `data/`. Faça a limpeza e o tratamento em um DataFrame (ou cópia) separado, preservando a base bruta.
