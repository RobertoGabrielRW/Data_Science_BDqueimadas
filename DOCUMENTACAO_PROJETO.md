# Documentação Consolidada do Projeto — Trabalho Final (Ciência de Dados)

Documento de alinhamento entre as exigências oficiais do **Trabalho Final** e tudo o que foi estruturado, extraído, validado e implementado no repositório.

---

## 1. Identificação Oficial (Conforme Documento Base)

- **Instituição:** Universidade Federal do Sul e Sudeste do Pará (UNIFESSPA)
- **Unidade:** Instituto de Geociências e Engenharias (IGE) — Faculdade de Sistemas de Informação (FACSI)
- **Disciplina:** Inteligência Artificial — **Turma:** SI-2024
- **Professor:** Adam D. F. dos Santos
- **Integrantes:**
  - Emerson Braga Pinto (`202440602005`)
  - Josué Medeiros Moura (`202440602024`)
  - Kauan Coomper Sousa (`202440602015`)
  - Roberto Gabriel Rodrigues Wanzeler (`202440602019`)
- **Avaliação:** Trabalho Final (**10 pontos**)
- **Cronograma Oficial:**
  - **Abertura:** `10/11/2026`
  - **Entrega via SIGAA (`.zip`):** `12/12/2026`
  - **Apresentação presencial:** `15/12/2026`

---

## 2. Enquadramento da Trilha e das Bases Utilizadas

O projeto segue a trilha de **Ciência de Dados (Data Science)** usando a base oficial **BDQueimadas (INPE / TerraBrasilis)** (complexidade média–alta, página 5 do edital), ampliada para **4 escalas geográficas** e validada contra fonte externa independente:

- `data/raw/Focos_Pará/`: `29` CSVs anuais (`1998–2026`, todos os satélites) → **`11.436.538` registros tratados (`2003–2026`)**.
- `data/raw/Focos_Brasil/`: `24` CSVs anuais (`2003–2026`, `AQUA_M-T`, `27 UFs` e `6 Biomas`) → **`5.384.792` registros** (+ validação em **`60.956.795`** focos de `todos_satelites`).
- `data/raw/Focos_Amazônia_legal/`: `24` CSVs (`2003–2026`, 9 estados da Amazônia Legal).
- `data/raw/Focos_Bioma_Amazonia_Internacional/`: `24` CSVs (`2003–2026`, países pan-amazônicos no `AQUA_M-T`).
- **Benchmark MapBiomas Fogo (`1985–2025`):** `41` anos de área queimada (`Tabela 13`, `208.437.065 ha`).

---

## 3. Matriz de Conformidade: Exigências do Edital × Entregas Prontas

| Requisito do Edital | Como Foi Atendido no Projeto | Status |
| --- | --- | --- |
| **Base de complexidade média–alta** | Série multi-década (`1998–2026` / `2003–2026`), `11,43M` registros tratados no Pará e `60,95M` auditados no Brasil. | Concluído |
| **Pré-processamento** | Notebook `01`: parsing `format="mixed"` (`/` → `-`, `0 NaT`), conversão de `-999` → `NaN` (`69.565` em seca + `61.127` em risco), deduplicação em 2 níveis (`22.234` removidas), validação geográfica e engenharia de `hora_local` (`GMT-3`), `periodo_climatico`, `faixa_seca` e `nivel_risco`. | Concluído |
| **Consultas / seleções** | Notebook `02`: foco local (Altamira, São Félix do Xingu, Novo Progresso, Marabá, Parauapebas = `28,19%`), condições críticas (`875.041` focos com `diasemchuva > 30` e `riscofogo > 0.8`), contexto nacional e extremos `FRP >= P95` (`126,0 MW`). | Concluído |
| **Agrupamentos** | Notebook `03`: Top 10 + Pareto (`11` municípios = `50%`, `32` = `80%`), `pivot_table` `24 × 12`, faixas de seca, Pearson vs. Spearman e ciclo horário `GMT-3`. | Concluído |
| **Visualização gráfica** | Notebooks `04`, `05` e `06`: **14 figuras PNG em `300 dpi`** + **mapa interativo HTML** (`Folium / OpenStreetMap`). | Concluído |
| **Códigos reproduzíveis** | **9 notebooks** validados (`nbformat 4` + `AST`), `31` tabelas CSV e documentação técnica completa. | Concluído |
| **Apresentação (`PDF`/`PPTX`)** | `slides/Apresentacao_Queimadas_Para_BDQueimadas.pptx` (19 slides em 4 partes, 1 imagem protagonista por slide) + `GUIA_APRESENTACAO_SLIDES.md`. | Concluído |
| **Envio SIGAA / Link Base** | `LINK_BASE_DADOS.txt` pronto (conforme regra do edital para bases acima do limite). | Pronto |

---

## 4. Principais Descobertas Científicas Consolidadas

1. **Anos Recordes Históricos vs. Recorde Recente (`AQUA_M-T`, `2003–2026`):**
   - **`2004`** é o **recorde histórico absoluto de focos no Pará (`74.214`, `Z=+2,00`, `+73,34%`)** e **`2007`** o **recorde histórico de focos no Brasil (`393.915`)**, refletindo o auge do desmatamento no período `2004–2007`.
   - **`2024`** é o **recorde recente de focos desde `2010`** (`56.070` no Pará / `278.299` no Brasil no `AQUA_M-T`; `1.824.365` no Pará em `Todos os Satélites` com pico mensal de `633.060` em setembro) e o **recorde histórico absoluto de área queimada (`27,18 milhões ha` = `13,04%` de 41 anos no MapBiomas)**.
2. **Sazonalidade e Clima:** `92,49%` dos focos ocorrem no período seco (`Jun–Nov`); a estiagem eleva fortemente `riscofogo` (Spearman `0,457` vs. Pearson `0,331`), mas `FRP` tem correlação quase nula (`-0,023`), dependendo da biomassa e do sensor.
3. **Escalas Regionais e Internacionais (`AQUA_M-T`):** Norte lidera no Brasil (`41,83%`), Amazônia lidera entre os 6 biomas (`49,22%`), Amazônia Legal concentra `69,24%` (`71,5%` em `2024`) e o Brasil responde por `53,37%` da Pan-Amazônia Internacional.
