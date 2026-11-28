# De dados brutos a dados prontos para IA: Spark no Microsoft Fabric

Laboratório prático da sessão **"From Raw Data to AI-Ready – Spark in Fabric"** (Microsoft Reactor, em português).

Num único notebook do Microsoft Fabric, transformamos avaliações de clientes sujas (CSV + JSON) em dados prontos para IA, seguindo a **arquitetura medalhão** com **schemas**, **materialized lake views** e **AI Functions**.

> 🎥 Vídeo com o laboratório passo a passo: [link do YouTube]
> 📺 Sessão no Microsoft Reactor: [link da sessão]

---

## O que vais construir

```mermaid
flowchart LR
    A["Files/raw<br/>reviews.csv + reviews.json"] --> B["bronze.reviews<br/>Delta table<br/>(como chegou)"]
    B --> C["silver.reviews<br/>Materialized lake view<br/>(limpeza + qualidade)"]
    C --> D["AI Functions<br/>sentimento, tópico,<br/>extração, respostas"]
    D --> E["gold.reviews_enriched<br/>Delta table<br/>(linha a linha + IA)"]
    E --> F["gold.review_insights<br/>Materialized lake view<br/>(agregada)"]
    F --> G["SQL endpoint · Power BI · Data Agents"]
```

| Ato | Camada | O que acontece | Objeto | Tipo |
|---|---|---|---|---|
| 0 · Preparação | — | Parâmetros, criação dos schemas e reset opcional | — | — |
| 1 · Pousar | 🥉 Bronze | CSV + JSON entram exatamente como chegaram, com colunas de rastreio | `bronze.reviews` | Delta table |
| 2 · Limpar | 🥈 Prata | Tipos, duplicados, textos vazios, datas em 5 formatos, notas como `"4/5"` ou `"3 stars"`, regras de qualidade | `silver.reviews` | Materialized lake view (PySpark) |
| 3 · Enriquecer | 🤖 IA | AI Functions numa amostra de 50 linhas: humor, tópico, detalhes e respostas geradas | DataFrame em memória | — |
| 4 · Servir | 🥇 Ouro | Tabela enriquecida, agregação, `%%sql` e linhagem | `gold.reviews_enriched`, `gold.review_insights` | Delta table + Materialized lake view |

**Porque é que a tabela com IA não é uma materialized lake view?** As materialized lake views em PySpark fazem sempre refresh completo. Cada atualização chamaria o modelo outra vez em todas as linhas, o que custa capacidade e dá resultados diferentes a cada execução. Por isso essa tabela é escrita pelo notebook, e em produção só as linhas novas vão para a IA (ver os Extras).

---

## Conteúdo do repositório

```
.
├── Lab_Raw_to_AI_Ready_Spark_Fabric_MLV.ipynb   # notebook do laboratório
├── data/
│   ├── reviews.csv                              # 1.240 avaliações (sujas de propósito)
│   └── reviews.json                             # 855 avaliações em JSON Lines
└── README.md
```

Os dados são **fictícios**: avaliações da loja "Contoso" em português, espanhol e inglês, com menções a um concorrente fictício ("Fabrikam"). Têm duplicados, textos vazios, datas em vários formatos, notas escritas de formas diferentes e cidades e produtos com maiúsculas e espaços inconsistentes.

---

## Pré-requisitos

- Workspace numa **capacidade paga do Fabric (F2 ou superior)** ou numa capacidade **trial**. As AI Functions não funcionam em todas as capacidades: confirma na [documentação das AI Functions](https://learn.microsoft.com/fabric/data-science/ai-functions/overview).
- No portal de administração, a definição do tenant **Copilot and Azure OpenAI Service** ativada.
- **Runtime 1.3 ou superior** (Spark 3.5). No Runtime 2.0 (Spark 4), o Ato 3 aplica sozinho a configuração temporária recomendada pela Microsoft.
- Um **Lakehouse com schemas ativados** (opção *Lakehouse schemas* na criação).

> ⚠️ As **materialized lake views em PySpark** estão em **preview**; as definidas em Spark SQL já estão em disponibilidade geral. Testa no teu tenant antes de usar numa demo ao vivo.

---

## Como executar

1. **Cria o Lakehouse** no teu workspace, com *Lakehouse schemas* ativado (no exemplo, `medallion`).
2. **Carrega os dados:** em *Files*, cria a pasta `raw` e envia `data/reviews.csv` e `data/reviews.json`.
3. **Copia o caminho da pasta:** clica com o botão direito na pasta `raw` → *Copy ABFS path*.
4. **Importa o notebook:** no workspace, *Import* → *Notebook* → *From this computer* → `Lab_Raw_to_AI_Ready_Spark_Fabric_MLV.ipynb`.
5. **Anexa o Lakehouse** ao notebook como *default*.
6. **Cola o caminho** na célula **0.1 · Parâmetros**, na variável `RAW_FOLDER`:
   ```python
   RAW_FOLDER = "abfss://<workspace>@onelake.dfs.fabric.microsoft.com/<lakehouse>.Lakehouse/Files/raw"
   ```
7. **Executa as células por ordem.** A célula 0.1 cria os schemas `bronze`, `silver` e `gold` se ainda não existirem.

### Durante o Ato 3 (AI Functions)

- `AI_SAMPLE_SIZE = 50`: as AI Functions consomem capacidade, por isso o laboratório usa uma amostra pequena.
- Muda `POLL_WINNER` para `"A"`, `"B"`, `"C"` ou `"D"` para escolher a função:

  | Letra | Coluna | Função |
  |---|---|---|
  | A | `mood` | `ai.analyze_sentiment` |
  | B | `topic` | `ai.classify` |
  | C | `mentioned_product`, `issue`, `mentioned_city` | `ai.extract` |
  | D | `reply` | `ai.generate_response` |

- Em `CHAT_QUESTION` podes escrever qualquer pergunta sobre as avaliações (evita `{` e `}`).
- `display(out.ai.stats)` mostra as linhas processadas, os erros e os tokens usados.
- A saída da IA muda a cada execução: revê sempre os resultados.

### Ver a linhagem

No Lakehouse, abre **Materialized lake views → Manage** para ver a linhagem `bronze.reviews → silver.reviews` e `gold.reviews_enriched → gold.review_insights`, as linhas descartadas pelas regras de qualidade e o agendamento do refresh.

---

## Recomeçar do zero

Na célula **0.2 · Reset**, muda para `RESET = True` e executa. Apaga as materialized lake views e as tabelas do laboratório, mas **não** apaga os ficheiros em `Files/raw`.

---

## Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| `CREATE SCHEMA` falha ou os schemas não aparecem | Lakehouse sem schemas | Cria um Lakehouse novo com *Lakehouse schemas* ativado |
| Erro ao ler `reviews.csv` | `RAW_FOLDER` errado | Volta a copiar o *ABFS path* da pasta `raw` |
| `ModuleNotFoundError: fmlv` | Runtime sem suporte a MLVs em PySpark | Confirma o runtime do workspace e se a preview está disponível no teu tenant |
| Erro nas AI Functions | Capacidade ou tenant sem suporte | Confirma a capacidade (F2+ ou trial) e a definição do tenant do Copilot / Azure OpenAI |
| A MLV não atualiza depois de mudar a bronze | MLVs atualizam pela linhagem, não por evento | Faz *Refresh* na vista de linhagem ou agenda o refresh |

---

## Saber mais

- [Spark compute no Microsoft Fabric](https://learn.microsoft.com/fabric/data-engineering/spark-compute)
- [AI Functions no Microsoft Fabric](https://learn.microsoft.com/fabric/data-science/ai-functions/overview)
- [Materialized lake views em PySpark](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/create-materialized-lake-view-pyspark)
- [Qualidade de dados em materialized lake views](https://learn.microsoft.com/fabric/data-engineering/materialized-lake-views/data-quality)
- [Arquitetura medalhão no Fabric](https://learn.microsoft.com/fabric/onelake/onelake-medallion-lakehouse-architecture)

---

## Autor

**Ladislau André**, Microsoft Certified Trainer (MCT) e arquiteto de soluções de Data & Analytics.

- YouTube: [@ladislauandre98](https://www.youtube.com/@ladislauandre98)
- LinkedIn: https://www.linkedin.com/in/ladislau-andr%C3%A9-data-analyst/

Se este laboratório te ajudou, deixa uma ⭐ no repositório e partilha com quem está a aprender Microsoft Fabric.

## Licença

[MIT](LICENSE): podes usar, adaptar e partilhar, mantendo a referência ao autor.
