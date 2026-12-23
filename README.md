# Amazon Intelligence: Tech Challenge Fase 4

Pós-graduação em Data Analytics (FIAP). Painel em Power BI e análise em Python sobre o
[Amazon Sales Dataset (Kaggle)](https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset).

**Pergunta da liderança:** quais produtos, categorias e estratégias comerciais merecem atenção, e quais
oportunidades os dados revelam? O eixo da análise é a cadeia **Preço → Desconto → Engajamento → Satisfação**.

## Entregáveis

| Arquivo | O que é |
|---|---|
| `powerbi/Amazon_Intelligence.pbix` | Dashboard final (5 páginas + dica e detalhe do produto) |
| `powerbi/Amazon_Intelligence_pbip.zip` | O mesmo painel em formato de projeto do Power BI (modelo em TMDL e páginas em JSON) |
| `notebooks/01` a `05` | Qualidade, preparação, análise exploratória, Customer Insights e insights de negócio |
| `docs/roteiro_video.md` | Roteiro do vídeo executivo (até 7 minutos) |

## Principais resultados

| Indicador | Valor |
|---|---|
| Produtos analisados | 1.351 (9 categorias) |
| Nota média / nota ponderada pelo volume | 4,09 / 4,16 |
| Desconto médio | 46,7% |
| Destaques / Potenciais / Críticos / Baixa prioridade | 478 / 372 / 197 / 301 |
| Avaliações de clientes em produtos críticos | 4,8 milhões (20,2% do total) |
| Oportunidades (potenciais com 100+ avaliações) | 341 |
| Correlação desconto × nota | −0,16 (Pearson), −0,15 (Spearman) |
| Nota com desconto até 20% / acima de 80% | 4,17 / 3,97 (críticos: 12,6% / 25,5%) |
| Sentimento das 10.392 avaliações individuais | 79,8% positivo, 10,7% neutro, 9,4% negativo |

## Como executar

1. Baixe o `amazon.csv` do Kaggle e salve em `data/raw/amazon.csv`.
2. Crie o ambiente e instale as dependências:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

3. Rode os notebooks em ordem (cada um lê o que o anterior gravou em `data/processed/`):

   ```powershell
   jupyter nbconvert --to notebook --execute --inplace notebooks/01_data_quality.ipynb notebooks/02_data_preparation.ipynb notebooks/03_eda.ipynb notebooks/04_customer_insights.ipynb notebooks/05_business_insights.ipynb
   ```

4. Abra `powerbi/Amazon_Intelligence.pbix`. Em **Transformar dados > Editar parâmetros**, aponte o parâmetro
   `PastaDados` para a pasta `data\processed\` da sua máquina (com a barra no final) e clique em **Atualizar**.

## Estrutura

```
data/raw/            base original do Kaggle
data/processed/      saídas dos notebooks, fonte do Power BI
notebooks/           01 a 05
powerbi/             .pbix e projeto .pbip (em .zip)
docs/                roteiro do vídeo
```

## Decisões de método

- **Engajamento = quantidade de avaliações** (`rating_count`), pois a base não tem vendas.
- **Segmentos** pelo corte nas medianas de nota (4,1) e de avaliações (4.740): Destaques (acima nas duas),
  Potenciais (nota alta, pouco engajamento), Críticos (nota baixa com muito engajamento, ou seja, muitos clientes
  insatisfeitos) e Baixa prioridade.
- **Avaliações individuais:** a base agrupa até 8 comentários por produto em um só campo. O notebook 02 separa
  cada comentário pelo `review_id` e só aceita a separação quando a quantidade de partes bate com a de IDs.
  Resultado: 10.405 avaliações, 76% com texto completo.
- **Sentimento:** VADER por avaliação (limites ±0,05). Conferência em 30 avaliações sorteadas,
  comparadas com uma leitura de referência: 28 coincidências (93%).
- **Temas:** busca de expressões em inglês em todas as avaliações; os temas positivos não contam elogios que vêm
  depois de uma negação ("not good quality").
- **Power BI:** modelo estrela (dimensões de categoria com hierarquia, segmento, faixa de preço e de desconto),
  caminho dos arquivos em parâmetro, tratamento no Power Query com etapas nomeadas, medidas com pastas e
  descrições, textos dos destaques calculados por medidas (mudam com os filtros).

## Recursos do painel

Menu de páginas, filtros sincronizados em todas as páginas (categoria, segmento, faixa de preço, faixa de desconto),
botão **Limpar filtros** (no Power BI Desktop, **Ctrl + clique**), drill-down Categoria → Subcategoria, dica de ferramenta com o resumo do produto,
detalhamento (botão direito no produto > Drill-through > Detalhe do produto) e textos que se recalculam com os filtros.

## Limitações

- Não há vendas, estoque nem datas: não é possível medir faturamento, tendência ou efeito de uma campanha.
- A base traz no máximo 8 comentários por produto, em inglês: o sentimento indica direção, não proporção exata.
- Preços em rúpias (Amazon Índia), coletados num único momento.

## Equipe

Grupo do Tech Challenge Fase 4: FIAP Pós-Tech Data Analytics.
