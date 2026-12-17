# 04. Painel com Streamlit

!!! info "Para quem é este capítulo"
    Para trainees que já sabem responder a perguntas com gráficos ([capítulo 03](03-visualizacao.md)) e agora vão entregar isso
    em algo que o cliente consiga usar sozinho.

    **Tempo estimado:** 5 h (leitura, prática e desafio).

**Ao final, você será capaz de:**

- decidir o que entra e o que fica de fora de um painel;
- construir um painel com indicadores, gráficos e filtros em Streamlit;
- ler os dados de um arquivo ou de um banco PostgreSQL;
- manter senhas fora do código e tratar filtros sem resultado.

---

## 1. O que é um painel?

Um **painel** (*dashboard*) reúne os indicadores e gráficos necessários para acompanhar uma atividade. A diferença para o
notebook é quem usa: o notebook é para quem analisa; o painel, para quem decide.

A quantidade de gráficos não determina a qualidade. Antes de abrir o editor, responda:

| Pergunta | Exemplo |
|---|---|
| Quem vai olhar, e com que frequência? | O gerente comercial, toda segunda-feira |
| Que decisão ele toma com isso? | Quais produtos repor e onde fazer campanha |
| Que números sustentam essa decisão? | Faturamento, quantidade de vendas, venda mediana |
| O que ele vai querer filtrar? | Região e período |

Se um gráfico não ajuda em nenhuma decisão, ele fica de fora.

!!! tip "Desenhe antes"
    Faça um rascunho no papel: indicadores no topo, gráfico mais importante logo abaixo, detalhes no fim.

---

## 2. Como o Streamlit funciona

O **Streamlit** transforma um script Python em uma página web, sem HTML nem JavaScript. A regra que explica quase tudo:

> A cada interação, o script **roda de novo, do início ao fim**.

Quando alguém muda um filtro, o componente devolve o valor novo e o resto do código é executado com ele. Por isso:

- a ordem do código é a ordem da tela;
- uma variável comum não guarda nada entre uma interação e outra;
- carregar os dados a cada clique seria lento, e o **cache** (`@st.cache_data`) evita isso.

### Preparação do ambiente

Na pasta do seu módulo 04, copie `vendas_tratadas.csv` para `data/` e rode:

```bash
uv init --bare
uv add pandas streamlit
```

---

## 3. Seu primeiro painel

Salve como `src/painel.py`:

```python
import pandas as pd
import streamlit as st

st.set_page_config(page_title="Painel de vendas", layout="wide")
st.title("Painel de vendas")


@st.cache_data
def carregar():
    return pd.read_csv("data/vendas_tratadas.csv", parse_dates=["Data"])


def reais(valor):
    return f"R$ {valor:,.0f}".replace(",", ".")


df = carregar()

# 1. Filtros
regioes = sorted(df["Regiao"].unique())
escolhidas = st.sidebar.multiselect("Região", regioes, default=regioes)
filtrado = df[df["Regiao"].isin(escolhidas)]

if filtrado.empty:
    st.warning("Nenhuma venda com esses filtros.")
    st.stop()

# 2. Indicadores
col1, col2, col3 = st.columns(3)
col1.metric("Faturamento", reais(filtrado["Faturamento"].sum()))
col2.metric("Vendas", len(filtrado))
col3.metric("Venda mediana", reais(filtrado["Faturamento"].median()))

# 3. Gráficos
st.subheader("Quais produtos faturam mais?")
st.bar_chart(filtrado.groupby("Produto")["Faturamento"].sum(), y_label="Faturamento (R$)")

st.subheader("Como o faturamento evoluiu?")
por_mes = filtrado.groupby(filtrado["Data"].dt.strftime("%Y-%m"))["Faturamento"].sum()
st.line_chart(por_mes, x_label="Mês", y_label="Faturamento (R$)")

st.caption(f"Fonte: vendas.csv. Exibindo {len(filtrado)} de {len(df)} vendas.")
```

Execute **a partir da pasta do módulo**, para que o caminho `data/` funcione:

```bash
uv run streamlit run src/painel.py
```

O endereço é `http://localhost:8501`. Deixe aberto: ao salvar o arquivo, a página oferece a opção de atualizar. Para encerrar,
use `Ctrl+C` no terminal.

### Entenda as partes

| Parte | O que faz |
|---|---|
| `@st.cache_data` | Guarda o resultado da função. O CSV só é lido na primeira vez. |
| `st.sidebar.multiselect` | Mostra o filtro e devolve a lista escolhida. |
| `st.stop()` | Interrompe o script. Sem ele, um filtro vazio geraria erros ou números sem sentido. |
| `st.metric` | Mostra um indicador em destaque. |
| `st.bar_chart`, `st.line_chart` | Gráficos simples e interativos. Para um gráfico do capítulo 03, use `st.pyplot(fig)`. |

!!! question "Experimente"
    Remova o `if filtrado.empty` e limpe o filtro de região. O que o usuário veria?

---

## 4. Ler os dados de um banco

Um arquivo serve para começar, mas envelhece. Com o banco, o painel mostra o dado atual. Use a **Cafeteria Pi**, da trilha de SQL.

**1. Ligue o banco**, na pasta `ambiente/` do repositório `trainee-SQL`:

```bash
docker compose up -d
```

**2. Instale o acesso ao PostgreSQL**, na pasta do módulo 04:

```bash
uv add sqlalchemy psycopg2-binary
```

**3. Guarde a senha fora do código.** Primeiro, impeça que o arquivo vá para o Git, criando um `.gitignore` na pasta do módulo:

```text
.streamlit/secrets.toml
.venv/
```

Depois, crie `.streamlit/secrets.toml`:

```toml
[connections.cafeteria]
url = "postgresql+psycopg2://pi_trainee:pi_password@localhost:5432/cafeteria_pi"
```

**4. Consulte.** Salve como `src/cafeteria.py` e execute com `uv run streamlit run src/cafeteria.py`:

```python
import streamlit as st

st.title("Cafeteria Pi")

banco = st.connection("cafeteria", type="sql")

vendas = banco.query(
    """
    SELECT p.categoria, SUM(v.valor_total) AS faturamento
    FROM vendas v
    JOIN produtos p ON p.id_produto = v.id_produto
    GROUP BY p.categoria
    ORDER BY faturamento DESC
    """,
    ttl="10m",
)

st.bar_chart(vendas, x="categoria", y="faturamento", y_label="Faturamento (R$)")
```

O nome em `st.connection("cafeteria")` é o mesmo de `[connections.cafeteria]`. O `ttl="10m"` guarda o resultado por dez minutos;
depois disso, a consulta é feita de novo.

!!! tip "Quem faz a conta?"
    Some e agrupe no SQL quando a tabela for grande: só o resultado viaja até o painel.

!!! danger "Confira antes do commit"
    Rode `git status`. O `secrets.toml` **não pode** aparecer. Uma senha enviada ao GitHub precisa ser trocada, mesmo que você
    apague o arquivo depois.

---

## 5. Erros comuns

| O que você vê | O que costuma ser |
|---|---|
| `FileNotFoundError: data/...` | O comando foi executado de outra pasta. Volte para a pasta do módulo. |
| O dado mudou, mas o painel não | Cache. No menu da página, escolha limpar o cache, ou defina um `ttl`. |
| `connection refused` | O banco está desligado. Confira com `docker ps`. |
| O painel some ao fechar o terminal | É esperado: ele roda na sua máquina, e só enquanto o comando estiver ativo. |

---

## 6. Desafio: painel de vendas

O gestor da loja de informática quer abrir uma página na segunda-feira e saber, em um minuto, como foram as vendas.

**O que fazer:**

1. Escreva no `README.md` quem usa o painel e que decisão ele apoia.
2. Monte o painel com os indicadores que você escolheu no capítulo 03 (até quatro).
3. Inclua pelo menos **dois filtros**, sendo um de período.
4. Responda às suas três perguntas, com um gráfico para cada, usando a própria pergunta como título.
5. Trate o caso em que o filtro não encontra nada.
6. Faça uma segunda página ou um segundo arquivo que leia a **Cafeteria Pi** direto do banco, com um indicador e um gráfico.
7. Peça a um colega que use o painel **sem a sua ajuda** e registre onde ele travou.

??? tip "Pista: filtro de período"
    Veja `st.date_input` com um par de datas. Enquanto o usuário escolhe, ele devolve **uma** data só: trate esse caso.

??? tip "Pista: mais de uma página"
    Pesquise `st.navigation` e `st.Page`.

!!! success "Entregável esperado"
    Em `entregas/<seu-nome>/dados/modulo-04/`: o código em `src/`, a base em `data/`, uma captura de tela em `entregaveis/` e o
    `README.md` com o comando para rodar e o que você mudou depois do teste com o colega. Veja
    [como entregar](index.md#como-entregar).

---

## 7. Checklist

Marque o que você já consegue fazer:

- [ ] Defino para quem é o painel e que decisão ele apoia antes de programar.
- [ ] Explico por que o script roda de novo a cada interação.
- [ ] Uso filtros, indicadores e gráficos, e trato o filtro vazio.
- [ ] Leio dados de um arquivo e de um banco.
- [ ] Mantenho a senha fora do código e do Git.

---

## Referências

| Recurso | Tipo | Idioma | Para quê |
|---------|------|--------|----------|
| [Streamlit: Basic concepts](https://docs.streamlit.io/get-started/fundamentals/main-concepts) | Documentação oficial | en | O modelo de execução e os componentes básicos. |
| [Streamlit: Caching](https://docs.streamlit.io/develop/concepts/architecture/caching) | Documentação oficial | en | Quando usar `st.cache_data`. |
| [Streamlit: PostgreSQL](https://docs.streamlit.io/develop/tutorials/databases/postgresql) | Tutorial oficial | en | Conexão e `secrets.toml`. |
| [Pi lib: Docker Compose](https://pijunior-ufmg.github.io/pi-lib/tools/docker-compose/) | Guia interno | pt | Ligar e desligar o banco. |

**Capítulo anterior:** [03. Gráficos e medidas](03-visualizacao.md)

**Próximo:** [05. Desafio: painel da campanha comercial](desafio-campanha-comercial.md)
