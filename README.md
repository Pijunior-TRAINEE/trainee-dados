# trainee-dados

Material didático (MkDocs, tema Material) e repositório de entregas do Programa de Trainee da diretoria de Projetos da **Pi Júnior UFMG**, trilha de **Dados e painéis**: Pandas, gráficos e Streamlit, em cerca de 20 horas.

Acesse o conteúdo formatado online: **[trainee-dados](https://pijunior-trainee.github.io/trainee-dados/).**

---

## Como entregar

O passo a passo com prints, o modelo da nota e como é o retorno estão em [**como entregar**](https://pijunior-ufmg.github.io/pi-lib/tools/como-entregar/), na Pi lib. Primeira vez com fork e Pull Request? Faça antes o [pi-treino](https://github.com/Pijunior-TRAINEE/pi-treino).

### Padrão desta trilha

| Item | Padrão |
|---|---|
| Pasta | `entregas/<seu-nome>/dados/modulo-0X/` |
| Nota | `docs/nota-m0X.md` |
| Branch | `feat/dados-m0X-<seu-nome>` |
| Commit e título do PR | `feat(dados-m0X): descrição curta` |
| Ambiente Python | `uv`, Python `>=3.12` |

`<seu-nome>` é `nome-sobrenome`, em minúsculas e sem acentos.

- Altere só a sua pasta em `entregas/`. Nunca mexa em `docs/` (material didático) nem nas bases de `data/`.
- Capítulos 01 a 04 = `modulo-01` a `modulo-04`; desafio da campanha comercial = `modulo-05`.
- O ambiente é por módulo (`uv init --bare` e `uv add ...`).

### Rodar a documentação localmente (com uv)

```bash
uv sync
uv run mkdocs serve
```

O site abre em `http://127.0.0.1:8000`. Para validar o build exatamente como a CI faz:

```bash
uv run mkdocs build --strict
```

### Material de apoio

O conteúdo de base (Git, GitHub, Python, lógica, `uv`, Docker, MkDocs…) e os guias de [aprofundamento](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/) ficam na [**Pi lib**](https://pijunior-ufmg.github.io/pi-lib/). Cada módulo indica o que ler em "Material de apoio na Pi lib".

---

### Estrutura do repositório

```text
.
├── .github/                  # Workflows de CI/Pages e template de Pull Request (entregas)
├── docs/                     # Material didático publicado no GitHub Pages (não alterar nas entregas)
│   ├── index.md
│   └── 0X-*.md               # Capítulos 01 a 04 e desafio da campanha comercial
├── entregas/                 # Exclusivo para as entregas dos trainees via Fork + PR
│   └── .gitkeep
├── interno/                  # Material da equipe (não publicado no site)
│   ├── template-modulo-pi.md # Template para escrever módulos
│   ├── checklist-modulo.md   # Checklist de PR para autores de módulo
│   ├── pendencias.md         # Pendências antes de publicar
│   └── respostas-pesquisa.md # Respostas esperadas (arquivo local, ignorado pelo Git)
├── data/                     # Bases originais (somente leitura): vendas e leads
├── mkdocs.yml                # Configuração do MkDocs
├── pyproject.toml            # Dependências e configuração do projeto (uv)
├── uv.lock                   # Lockfile determinístico do uv
└── README.md
```

> **`interno/` é material da equipe.** Não é publicado pelo MkDocs. Apenas `respostas-pesquisa.md` (gabarito) é ignorado pelo Git e **nunca** deve ser commitado.
