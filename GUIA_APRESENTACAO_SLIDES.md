# Guia Completo da Apresentação (Slides) — Trabalho Final de Inteligência Artificial

Guia estruturado a partir do **edital oficial da UNIFESSPA** (FACSI — Disciplina: Inteligência Artificial — Turma: `SI-2024` — Prof. Adam D. F. dos Santos — Apresentação: `15/12/2026`), dividido em **4 partes equilibradas** com **foco visual (1 imagem protagonista por slide e textos curtos)** para evitar leitura cansativa.

---

## 1. Requisitos Obrigatórios do Edital (Página 1 e Página 2)

| Exigência do Edital | Onde é Cumprida na Apresentação |
| --- | --- |
| **Domínio escolhido e Base de dados** | Parte 1 — Slide 2 (BDQueimadas/INPE `1998–2026` + `AQUA_M-T` `2003–2026` + MapBiomas `1985–2025`) |
| **Perguntas norteadoras** | Parte 1 — Slide 3 (`P1`, `P2`, `P3` e `P4`) |
| **Algoritmos e técnicas utilizados** | Parte 1 — Slides 4 e 5 (Pipeline KDD, limpeza `-999`, `format="mixed"`, deduplicação hash, *feature engineering*, Pareto, Pearson/Spearman, controle de viés de sensor, `hexbin`/`HeatMap`) |
| **Resultados obtidos** | Partes 2, 3 e 4 — Slides 6 a 18 (**1 gráfico grande por slide**, 13 gráficos em `300 dpi` + mapa HTML) |
| **Conclusões derivadas e Referências** | Parte 4 — Slide 19 (respostas a `P1–P4` + fontes oficiais INPE, MapBiomas e Python) |
| **Participação obrigatória dos 4 discentes** | **4 partes** (5 + 5 + 4 + 5 = **19 slides ágeis**, ~35–45s por slide visual; total ~12–14 min) |

---

## 2. Estrutura Detalhada por Parte e por Slide (19 Slides — 1 Imagem por Slide)

### PARTE 1 — Emerson Braga Pinto (`202440602005`): Base de Dados, Perguntas e KDD (Slides 1 a 5)

#### Slide 1 — Capa
- **Título:** *Análise Exploratória de Queimadas no Pará e no Brasil (BDQueimadas / INPE)*
- **Instituição:** UNIFESSPA — Faculdade de Sistemas de Informação (FACSI)
- **Disciplina:** Inteligência Artificial (`SI-2024`) | **Professor:** Adam D. F. dos Santos | **Data:** `15/12/2026`
- **Integrantes:**
  - Emerson Braga Pinto (`202440602005`)
  - Josué Medeiros Moura (`202440602024`)
  - Kauan Coomper Sousa (`202440602015`)
  - Roberto Gabriel Rodrigues Wanzeler (`202440602019`)

#### Slide 2 — Domínio e Base de Dados (BDQueimadas / INPE)
- **Domínio:** Queimadas na Amazônia Paraense — impacto ambiental, climático e regional.
- **Base de dados (complexidade média–alta, 4 escalas):**
  - **Focos_Pará:** `11.436.538` registros tratados (`2003–2026`, todos os satélites; arquivo bruto `1998–2026`).
  - **Focos_Brasil (`AQUA_M-T`):** `5.384.792` registros (`2003–2026`, `27 UFs` e `6 Biomas`) + validação em `60,9M` (`todos_sats`).
  - **Amazônia Legal & Pan-Amazônia Internacional (`2003–2026`)** + Benchmark **MapBiomas Fogo (`1985–2025`, 41 anos)**.

#### Slide 3 — Perguntas Norteadoras (`P1` a `P4`)
1. **`P1` (Temporal & 2024):** Qual a evolução histórica, sazonalidade e o peso real de `2024`?
2. **`P2` (Espacial & Pareto):** Quais municípios lideram no Pará e qual o nível de concentração?
3. **`P3` (Clima & Intensidade):** Como `diasemchuva`, `riscofogo` e `FRP` se relacionam?
4. **`P4` (Escala Nacional/Internacional):** Como o Pará se compara às 5 Regiões IBGE, 6 Biomas, Amazônia Legal e Pan-Amazônia?

#### Slide 4 — Pré-processamento e Qualidade dos Dados (*Data Wrangling*)
- Harmonização de schemas (`DataHora`/`data_pas`, `DiaSemChuva`/`numero_dias_sem_chuva`) + normalização Unicode `NFKD`.
- Parsing `format="mixed"` (`/` → `-`): resolveu perda silenciosa no Pandas 3.0 (`0 NaT`).
- Sentinelas `-999` → `NaN`: `69.565` em `diasemchuva` e `61.127` em `riscofogo`.
- Deduplicação *hash-based* em 2 níveis: `374` exatas + `21.860` espaço-temporais (dez/2025) removidas.

#### Slide 5 — Técnicas e Algoritmos de Ciência de Dados (Pipeline KDD)
- **Feature Engineering:** `hora_local` (`GMT-3`), `periodo_climatico` (`Seco`/`Chuvoso`), `faixa_seca` e `nivel_risco` (`pd.cut`).
- **Estatística & Mineração:** `groupby`/`pivot_table`, Pareto (`50%`/`80%`), Mediana/`P95` e **Pearson vs. Spearman**.
- **Rigor Científico:** dupla checagem contra **viés de sensor (`Todos` vs. `AQUA_M-T`)** + *chunked streaming* (`60,9M` registros).

---

### PARTE 2 — Josué Medeiros Moura (`202440602024`): Tempo, Sazonalidade e Recordes de 2024 (Slides 6 a 10)

#### Slide 6 — Evolução Mensal no Pará (`2003–2026`)
- **Figura única:** `outputs/figures/01_serie_temporal_mensal.png`
- **Resumo curto:** Pico extremo em **Set/2024 (`633.060` focos)**; aumento pós-2012 também reflete novos satélites (`NOAA-20/21`, `GOES-16/19`).

#### Slide 7 — Sazonalidade: Heatmap `Ano × Mês` (`24 × 12`)
- **Figura única:** `outputs/figures/03_heatmap_ano_mes.png`
- **Resumo curto:** **`92,49%`** dos focos ocorrem no **período seco (`Jun–Nov`)**; em `2026` o pico deslocou-se para **Out/Nov**.

#### Slide 8 — Série Histórica sem Viés (`AQUA_M-T`, `2003–2026`): Recorde `2004` vs. Recente `2024`
- **Figura única:** `outputs/figures/07_historico_2003_2026_para_destaque_2024.png`
- **Resumo curto:** **`2004` (`74.214`)** é o **recorde histórico #1** (`Z=+2,00`, auge do desmatamento `2004–2007`); **`2024` (`56.070`)** é o **recorde recente desde `2010`** (`#5` em 24 anos, `+31,0%`).

#### Slide 9 — Anomalia Mensal: Recorde Histórico (`2004`) vs. Recente (`2024`)
- **Figura única:** `outputs/figures/08_anomalia_mensal_2024_vs_media_historica.png`
- **Resumo curto:** `2004` liderou o ano (`Ago/Nov/Dez`), mas **`2024` superou o próprio `2004` em Setembro (`17.434` vs. `14.249`)**, rompendo o `P90` histórico!

#### Slide 10 — Validação Cruzada: Focos INPE vs. Área Queimada MapBiomas (`1985–2025`)
- **Figura única:** `outputs/figures/10_focos_inpe_vs_area_queimada_mapbiomas_2024.png`
- **Resumo curto:** **`2024` = recorde de `27,18 milhões ha` (`13,04%` de 41 anos)** — sob seca extrema, menos focos geraram incêndios muito mais extensos.

---

### PARTE 3 — Kauan Coomper Sousa (`202440602015`): Municípios, Clima, `FRP` e Mapa (Slides 11 a 14)

#### Slide 11 — Top 10 Municípios do Pará e Concentração de Pareto
- **Figura única:** `outputs/figures/02_top10_municipios.png`
- **Resumo curto:** **Altamira (`10,7%`)**, **São Félix do Xingu (`10,0%`)** e **Novo Progresso (`5,9%`)** lideram; **11 municípios concentram ~50%** do estado (Marabá: `150.845`).

#### Slide 12 — Estiagem × Risco de Fogo × `FRP` (Pearson vs. Spearman)
- **Figura única:** `outputs/figures/04_dispersao_seca_risco_frp.png`
- **Resumo curto:** `875.041` focos críticos (`>30 dias` & `risco >0,8`); Spearman (`0,457`) > Pearson (`0,331`) em seca × risco, mas correlação nula (`-0,023`) com `FRP`.

#### Slide 13 — Intensidade (`FRP`) nos Top 5 Municípios (Escala Log)
- **Figura única:** `outputs/figures/05_boxplot_frp_top5.png`
- **Resumo curto:** Distribuição de cauda pesada (`P95 = 126 MW`, `362k` focos extremos) — escala logarítmica e mediana evitam distorção por outliers.

#### Slide 14 — Distribuição Geoespacial no Pará e Mapa Interativo
- **Figura única:** `outputs/figures/06_mapa_estatico_para.png`
- **Resumo curto + Demo ao vivo (30s):** Alta densidade acompanha **BR-163, Transamazônica e Xingu**; abrir `06_mapa_interativo_para.html` (`OpenStreetMap`).

---

### PARTE 4 — Roberto Gabriel Rodrigues Wanzeler (`202440602019`): Brasil, Biomas, Pan-Amazônia e Conclusões (Slides 15 a 19)

#### Slide 15 — 5 Regiões IBGE vs. Pará Isolado (`2003–2026`, `AQUA_M-T`)
- **Figura única:** `outputs/figures/11_comparativo_regioes_ibge_2003_2026.png`
- **Resumo curto:** **Norte lidera (`41,8%`)**; o **Pará isolado** rivaliza em volume anual com o Centro-Oeste e o Nordeste inteiros.

#### Slide 16 — 6 Biomas Brasileiros: Volume vs. Intensidade (`FRP` e Risco)
- **Figura única:** `outputs/figures/12_comparativo_biomas_intensidade_frp_risco.png`
- **Resumo curto:** **Amazônia (`49,2%`)** e **Cerrado (`31,0%`)** lideram em volume; **Pantanal** lidera em `FRP` mediano e **Caatinga** em risco médio.

#### Slide 17 — Amazônia Legal vs. Restante do Brasil (`2003–2026`)
- **Figura única:** `outputs/figures/13_amazonia_legal_vs_restante_brasil_2003_2026.png`
- **Resumo curto:** **`2007` (`393,9k`)** = recorde histórico do Brasil (`#1`) e **`2004` (`380,4k`)** = `#2` (`#1` Amazônia Legal); **`2024` (`278,3k`)** é o recorde recente desde `2010` (**`71,5%`** na Amazônia Legal).

#### Slide 18 — Pan-Amazônia Internacional (`2003–2026`, `AQUA_M-T`)
- **Figura única:** `outputs/figures/14_pan_amazonia_internacional_2003_2026.png`
- **Resumo curto:** **Brasil (`53,37%`)** lidera a bacia pan-amazônica, seguido por **Bolívia (`18,82%`)**, **Venezuela (`11,44%`)** e **Colômbia (`8,26%`)**.

#### Slide 19 — Conclusões (`P1–P4`) e Referências
- **Conclusões curtas:** `P1` (`92,5%` no seco; `2004`/`2007` recordes históricos de focos vs. `2024` recorde recente desde `2010` e `#1` em área queimada `27,18M ha`); `P2` (Pareto: `11` municípios = `50%`); `P3` (seca sobe risco, mas `FRP` depende da biomassa/sensor); `P4` (liderança estável em `Todos` e `AQUA_M-T`).
- **Referências:** INPE / TerraBrasilis (BDQueimadas), Dataserver COIDS (`1998–2026`), MapBiomas Fogo (`1985–2025`, Tabela 13), Python (`pandas`, `matplotlib`, `seaborn`, `folium`).

---

## 3. Checklist Rápido antes de Apresentar (`15/12/2026`)
- [x] Nomes completos e matrículas dos 4 integrantes incluídos no Slide 1 do `.pptx`.
- [ ] Exportar também uma cópia em **PDF** (`slides/Apresentacao_Queimadas_Para_BDQueimadas.pdf`).
- [ ] Testar a abertura do mapa `outputs/figures/06_mapa_interativo_para.html` no navegador da sala.
- [ ] Levar backup em **Google Drive + pendrive**.
