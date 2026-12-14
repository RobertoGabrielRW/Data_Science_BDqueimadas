# Projeto Data Science — Queimadas no Pará e no Brasil (BDQueimadas / INPE)

Análise exploratória e descoberta de conhecimento sobre a série histórica completa de focos de calor registrados pelo **BDQueimadas (INPE / TerraBrasilis)** — cobrindo **`1998–2026` (29 anos no Pará)**, **`2003–2026` (24 anos no Satélite de Referência `AQUA_M-T` em escala estadual, nacional, Amazônia Legal e Pan-Amazônia Internacional)** e validação cruzada com a área queimada do **MapBiomas Fogo (`1985–2025`, 41 anos)**, confrontando os **recordes históricos de focos (`2004` no Pará e `2007` no Brasil)** com o **recorde recente e de área queimada em `2024`**.

> **Instituição:** UNIFESSPA — FACSI — Inteligência Artificial (`SI-2024`, Prof. Adam D. F. dos Santos)  
> **Trilha:** Ciência de Dados (Análise Exploratória e Descoberta de Conhecimento)  
> **Fontes oficiais:** [TerraBrasilis / BDQueimadas](https://terrabrasilis.dpi.inpe.br/queimadas/bdqueimadas/) | [Dataserver COIDS (INPE)](https://dataserver-coids.inpe.br/queimadas/queimadas/focos/csv/) | [MapBiomas Fogo](https://brasil.mapbiomas.org/)  
> **Quadro Trello:** [Projeto Data Science — Análise Exploratória](https://trello.com/b/0FWjFMpp/projeto-data-science-an%C3%A1lise-explorat%C3%B3ria)

---

## Perguntas Norteadoras

1. **P1 — Evolução Histórica, Anos Recordes (`2004`/`2007`) e Destaque Recente (`2024`):** Como os focos de queimadas no Pará evoluíram ao longo de 24 anos (`2003–2026`), quais meses concentram o pico sazonal e como o recorde recente de `2024` se compara aos picos históricos de `2004–2007`?
2. **P2 — Concentração Espacial e Municípios Críticos:** Quais municípios paraenses lideram o ranking histórico (com foco em Altamira, São Félix do Xingu, Novo Progresso, Marabá e Parauapebas) e qual o grau de concentração (Pareto 50% / 80%)?
3. **P3 — Estiagem, Risco de Fogo e Intensidade (`FRP`):** Qual a relação entre `diasemchuva`, `riscofogo` e potência radiativa (`frp`) em eventos críticos (`diasemchuva > 30` e `riscofogo > 0.8`) e no ciclo horário local (`GMT-3`)?
4. **P4 — Escalas Regional, Nacional e Internacional:** Como o Pará se posiciona frente às **5 Regiões do IBGE (27 UFs)**, aos **6 Biomas Brasileiros**, à **Amazônia Legal** e à **Pan-Amazônia Internacional**, controlando o viés de sensores (`Todos os Satélites` vs. `AQUA_M-T`)?

---

## Estrutura do Repositório

```text
├── data/
│   ├── raw/                              # (CSVs ignorados no Git; ver LINK_BASE_DADOS.txt)
│   │   ├── Focos_Pará/                   # 29 CSVs anuais (1998–2026, todos os satélites)
│   │   ├── Focos_Brasil/                 # 24 CSVs anuais (2003–2026, AQUA_M-T, 27 UFs e 6 biomas)
│   │   ├── Focos_Amazônia_legal/         # 24 CSVs anuais (2003–2026, 9 estados da Amazônia Legal)
│   │   └── Focos_Bioma_Amazonia_Internacional/ # 24 CSVs anuais (2003–2026, países pan-amazônicos)
│   └── processed/
│       └── bdqueimadas_para_tratado.csv  # 11.436.538 registros tratados (2003–2026)
├── notebooks/
│   ├── 00_coleta_e_validacao_bdqueimadas.ipynb
│   ├── 00b_perguntas_norteadoras_e_setup.ipynb
│   ├── 01_preprocessamento_e_limpeza.ipynb
│   ├── 02_consultas_e_filtros.ipynb
│   ├── 03_agrupamentos_e_estatisticas.ipynb
│   ├── 04_visualizacoes_e_mapa.ipynb
│   ├── 05_serie_historica_2003_2026_e_recordes_2024.ipynb
│   ├── 06_comparativo_brasil_regioes_e_biomas.ipynb
│   └── BDQueimadas_Para_Projeto_Completo.ipynb
├── outputs/
│   ├── figures/                          # 14 figuras PNG (300 dpi) + mapa interativo HTML
│   └── tables/                           # 31 tabelas analíticas, nacionais e benchmarks em CSV
├── slides/                               # Apresentação final (PPTX / PDF)
├── DOCUMENTACAO_PROJETO.md               # Alinhamento ao edital UNIFESSPA
├── TECNICAS_E_ALGORITMOS_DATA_SCIENCE.md # Comprovação metodológica (KDD, estatística, algoritmos)
├── CENARIO_HISTORICO_2003_2026_DESTAQUE_2024.md # Comparativo 2004/2007 vs. 2024
├── GUIA_APRESENTACAO_SLIDES.md           # Roteiro completo dos 19 slides em 4 partes
├── PLANO_EXECUCAO_PENDENCIAS.md          # Checklist final para SIGAA e apresentação
├── LINK_BASE_DADOS.txt                   # Links oficiais para envio no .zip do SIGAA
├── requirements.txt
└── .gitignore
```

---

## Notebooks do Projeto (9 Arquivos Validados)

- **`00_coleta_e_validacao_bdqueimadas.ipynb`**: Valida os arquivos nas 4 pastas de `data/raw/`, confere cobertura temporal, satélites, sentinelas `-999` e gera `outputs/tables/dicionario_atributos.csv`.
- **`00b_perguntas_norteadoras_e_setup.ipynb`**: Formaliza P1–P4, verifica bibliotecas, pastas e registra a divisão do grupo (`outputs/tables/divisao_grupo.csv`).
- **`01_preprocessamento_e_limpeza.ipynb`**: Converte datas mistas (`/` e `-` com `format="mixed"`), remove `-999`, duplicatas exatas e espaço-temporais, gera `hora_local` (`GMT-3`), `periodo_climatico`, `faixa_seca` e `nivel_risco`.
- **`02_consultas_e_filtros.ipynb`**: Foco local (Altamira, São Félix do Xingu, Novo Progresso, Marabá, Parauapebas), condições críticas (`diasemchuva > 30` e `riscofogo > 0.8`), contexto nacional e extremos `FRP >= P95`.
- **`03_agrupamentos_e_estatisticas.ipynb`**: Top 10 + Pareto, `pivot_table` `ano × mes`, sazonalidade, faixas de estiagem, correlações (Pearson e Spearman) e ciclo horário `GMT-3`.
- **`04_visualizacoes_e_mapa.ipynb`**: Gera as figuras `01` a `06` em `300 dpi` + mapa interativo HTML (`Folium` / `OpenStreetMap`).
- **`05_serie_historica_2003_2026_e_recordes_2024.ipynb`**: Série histórica de 24 anos (`2003–2026`, `AQUA_M-T`), tabela comparativa dos anos recordes (`2004`, `2005`, `2007`, `2010` vs. `2024`), Z-Score e anomalia mensal (figuras `07`, `08` e `09`).
- **`06_comparativo_brasil_regioes_e_biomas.ipynb`**: Comparativo nacional (`Focos_Brasil/`), 5 Regiões IBGE, 6 Biomas Brasileiros, Amazônia Legal vs. Restante do Brasil e Pan-Amazônia Internacional (`2003–2026`, figuras `11`, `12`, `13` e `14`).
- **`BDQueimadas_Para_Projeto_Completo.ipynb`**: Versão unificada para execução direta (`Restart & Run All`).

---

## Configuração Local

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook
```

---

## Prazos Oficiais e Equipe (UNIFESSPA — SI-2024)
- **Integrantes:** Emerson Braga Pinto (`202440602005`), Josué Medeiros Moura (`202440602024`), Kauan Coomper Sousa (`202440602015`) e Roberto Gabriel Rodrigues Wanzeler (`202440602019`).
- **12/12/2026 — Entrega no SIGAA:** `.zip` único com slides (`PPTX`/`PDF`), notebooks, `outputs/` e `LINK_BASE_DADOS.txt`.
- **15/12/2026 — Apresentação Presencial:** Participação obrigatória dos 4 integrantes.
