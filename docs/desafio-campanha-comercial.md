# 05. Desafio: painel da campanha comercial

!!! info "Para quem é este desafio"
    Para trainees que concluíram os capítulos 01 a 04. Aqui a base é nova e as decisões são suas.

    **Tempo estimado:** 6 h.

Uma empresa júnior realizou uma campanha para divulgar seus serviços de análise de dados e automação. A equipe comercial reuniu
os contatos, as respostas, as propostas e os projetos fechados. A diretoria quer entender se a campanha valeu a pena e o que
mudar na próxima.

!!! question "Pergunta central"
    O que os dados permitem afirmar sobre o desempenho da campanha, e que decisões podem ser justificadas a partir deles?

**Ao concluir, você terá:**

- transformado um pedido amplo em perguntas que os dados respondem;
- tratado uma base com problemas, justificando cada decisão;
- entregado um painel que a diretoria consiga usar sem você por perto;
- separado o que os dados mostram do que é hipótese.

---

## 1. A base

Cada linha representa o registro de um lead, e as colunas acompanham o **funil**, do primeiro contato ao fechamento. O arquivo é
[`data/leads_campanha.csv`](https://github.com/Pijunior-TRAINEE/trainee-dados/blob/main/data/leads_campanha.csv). Os dados são
**fictícios**.

| Coluna | Descrição |
|--------|-----------|
| `lead_id` | Identificador do registro do lead. |
| `data_contato` | Data do primeiro contato. |
| `origem` | Canal pelo qual o lead foi obtido (indicação, evento, LinkedIn, site...). |
| `regiao` | Região geográfica informada. |
| `segmento` | Segmento de atuação da organização contatada. |
| `respondeu` | Houve resposta positiva (1) ou não (0). |
| `proposta_enviada` | Uma proposta foi enviada (1) ou não (0). |
| `projeto_fechado` | O lead se tornou cliente (1) ou não (0). |
| `valor_projeto` | Valor do projeto em reais; vazio quando não houve fechamento. |
| `satisfacao` | Nota de 0 a 10; disponível apenas para clientes com projeto concluído. |

---

## 2. Conhecer e preparar os dados

*Sugestão: 2 h.*

Copie a base para a pasta `data/` da sua entrega e **não altere o original**: todo o tratamento acontece em código.

1. Inspecione dimensões, tipos, valores ausentes e registros repetidos, em especial no `lead_id`.
2. Procure valores impossíveis: notas fora de 0 a 10, valores negativos, indicadores diferentes de 0 e 1.
3. Verifique a **coerência do funil**. Um projeto fechado deveria ter proposta enviada?
4. Trate cada problema e justifique. Separe o que dá para resolver no código do que exigiria **perguntar a quem registrou**.
5. Monte uma tabela comparando a base **antes e depois**: linhas, duplicatas e valores ausentes.

!!! warning "Não existe tratamento universal"
    A decisão depende do significado da coluna, da quantidade de registros afetados e do risco de distorcer o resultado. Um
    `valor_projeto` vazio, por exemplo, nem sempre é um erro.

---

## 3. Analisar

*Sugestão: 1 h 30.*

### O funil

Calcule as quantidades e taxas de resposta, proposta e fechamento, o faturamento total, a média e a mediana dos projetos e a
satisfação. **Informe o denominador de cada taxa.**

Calcule o fechamento de duas formas: sobre todos os leads e sobre as propostas enviadas. O que cada uma diz à diretoria?

### As comparações

- Que origens trazem mais contatos? E quais têm as maiores taxas de resposta e fechamento?
- Como a campanha evoluiu ao longo do tempo?
- Há diferença entre segmentos ou regiões?

Mostre o **tamanho de cada grupo**. Depois escolha duas origens e discuta: a diferença entre elas é suficiente para dizer que uma
é melhor?

---

## 4. Construir o painel

*Sugestão: 2 h.*

Entregue um painel em Streamlit que a diretoria abra e entenda em poucos minutos.

- Começa pela **resposta** à pergunta central, em uma ou duas frases.
- Mostra até **cinco indicadores**, com o denominador visível.
- Tem pelo menos **três gráficos**: o funil ou a comparação entre origens, a evolução no tempo e a distribuição de um valor.
- Tem pelo menos **dois filtros** e trata o caso em que nada é encontrado.
- Informa a fonte, o período e quantos registros estão sendo exibidos.
- Tem uma área de **limitações**: o que esta base não permite afirmar.

!!! note "Critérios de qualidade"
    Títulos que informam, eixos com nome e unidade, escalas que não distorcem. Não use gráficos apenas para preencher requisitos.

---

## 5. Recomendar

*Sugestão: 30 min.*

Escreva, em uma seção do painel ou no `README.md`:

- **três achados**, cada um com o número que o sustenta;
- **duas ações** para testar na próxima campanha, cada uma com o indicador que mostraria se funcionou;
- a separação explícita entre **o que os dados mostram**, **o que é hipótese** e **o que é recomendação**.

!!! tip "Prefira recomendações simples"
    Uma recomendação bem delimitada, com evidência e uma métrica de acompanhamento, vale mais do que uma proposta ampla sem
    fundamento.

---

## 6. O que entregar

```text
entregas/<seu-nome>/dados/modulo-05/
├── data/leads_campanha.csv    # cópia da base original, sem alterações
├── src/
│   ├── limpeza.py             # ou um notebook, com as justificativas
│   └── painel.py
├── docs/nota-m05.md           # decisões de limpeza, tabela antes/depois e o que deu errado
├── entregaveis/               # captura de tela do painel
├── pyproject.toml
├── uv.lock
└── README.md                  # resumo dos achados e como rodar
```

O painel precisa abrir com os comandos do `README.md` em uma máquina que nunca viu o projeto. Veja
[como entregar](index.md#como-entregar).

### Confira antes de enviar

- [ ] O painel abre seguindo apenas o `README.md`.
- [ ] A base original foi preservada.
- [ ] As decisões de limpeza foram justificadas.
- [ ] Toda taxa diz sobre o que foi calculada.
- [ ] Nenhuma conclusão depende de um grupo pequeno sem que isso esteja avisado.
- [ ] O painel distingue resultados, hipóteses e recomendações.
- [ ] Alguém que não fez a análise usou o painel e entendeu a resposta principal.

---

## 7. Como a entrega será lida

O retorno é em **comentários**, sobre a completude da entrega e pontos específicos do seu trabalho:

| O que observamos | Pergunta |
|---|---|
| Compreensão do problema | As perguntas e os indicadores fazem sentido para a diretoria? |
| Preparação dos dados | Os problemas foram encontrados e as decisões, justificadas? |
| Análise | As contas estão certas e os denominadores, claros? |
| Painel | Dá para entender e usar sem explicação? |
| Recomendações | As conclusões cabem no que os dados mostram? |

Não existe uma única resposta correta. O que importa é um **processo consistente**: entender o problema, avaliar os dados,
reconhecer incertezas e ajudar alguém a decidir melhor.

!!! info "Se quiser ir além"
    Escolha a diferença entre duas origens e investigue se ela poderia ser só acaso, com o guia de
    [Testes de hipótese](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/dados/testes-de-hipotese/) ou de
    [Intervalos de confiança](https://pijunior-ufmg.github.io/pi-lib/aprofundamento/dados/intervalos-de-confianca/).

**Capítulo anterior:** [04. Painel com Streamlit](04-painel-streamlit.md)
