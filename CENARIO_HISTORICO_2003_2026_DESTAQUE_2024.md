# Cenário Histórico Completo (`2003–2026`): Recordes Históricos (`2004`/`2007`) e Destaque Recente (`2024`)

Este documento consolida a análise de **toda a série histórica oficial do Satélite de Referência (`AQUA_M-T`, `2003–2026`, 24 anos completos)** integrada à base de alta resolução (`11.436.538` focos tratados no Pará e `60.956.795` no Brasil em `todos_satelites`), posicionando corretamente os **anos recordes históricos reais de focos (`2004` no Pará e `2007` no Brasil, ciclo `2004–2007`)** ao lado de **`2024` como o maior recorde recente (desde `2010` em focos e `#1` absoluto em área queimada)**.

---

## 1. Por que `2004` e `2007` Lideram em Focos, Enquanto `2024` Lidera como Recorde Recente e Área Queimada?

| Métrica / Lente | Ano Líder (`#1`) | Papel de `2024` | Explicação Científica |
| --- | :---: | --- | --- |
| **Focos no Pará (`AQUA_M-T`, 24 anos)** | **`2004` (`74.214` focos)** | **`56.070` focos (`#5` geral, #1 desde `2010`)** | `2004` marcou o auge histórico do desmatamento de corte raso com milhares de queimas simultâneas a céu aberto. |
| **Focos no Brasil (`AQUA_M-T`, 24 anos)** | **`2007` (`393.915` focos)** | **`278.299` focos (`#6` geral, #1 desde `2010`)** | Em `2007` somaram-se desmatamento amazônico e grande pico no Cerrado (`137,8 mil` focos). |
| **Todos os Satélites (`INPE`, `2003–2026`)** | `2024` (`1,82M` PA / `8,14M` BR) | `#1` bruto (viés de novos sensores) | Em `2024` operavam mais de 12 sensores (`NOAA-20/21`, `GOES-16/19`, `NPP-375`) que não existiam em `2004–2007`. |
| **Área Queimada (`MapBiomas`, 41 anos)** | **`2024` (`27,18M ha`)** | **`#1` absoluto (`13,04%` de `1985–2025`)** | Sob seca extrema (El Niño), menos focos geraram megaincêndios florestais de sub-bosque que destruíram área recorde. |

---

## 2. Tabela Comparativa dos Anos Recordes (`AQUA_M-T`, `2003–2026`)

*(Gerada automaticamente em `outputs/tables/comparativo_anos_recordes_para_e_brasil_ref.csv`)*

| Ano | Papel Histórico | Focos Pará (`AQUA_M-T`) | Focos Brasil (`AQUA_M-T`) | % Pará no Brasil | Desvio vs. Média (24 anos) | Z-Score | Pico Mensal (Pará) |
| :---: | --- | ---: | ---: | ---: | ---: | ---: | --- |
| **`2004`** | **Recorde Histórico Pará (`#1`)** | **`74.214`** | `380.445` | `19,51%` | **`+73,34%`** | **`+2,00`** | Ago (`17.861`) |
| **`2005`** | Top 2 Histórico Pará | `71.477` | `362.563` | `19,71%` | `+66,95%` | `+1,82` | Ago (`23.635`) |
| **`2007`** | **Recorde Histórico Brasil (`#1`)** / Top 3 PA | `68.491` | **`393.915`** | `17,39%` | `+59,98%` | `+1,63` | Set (`22.055`) |
| **`2010`** | Último pico `>57k` antes de `2024` (`#4` PA) | `57.196` | `319.383` | `17,91%` | `+33,59%` | `+0,91` | Ago (`21.677`) |
| **`2024`** | **Recorde Recente desde `2010` (`#5` PA)** | **`56.070`** | **`278.299`** | **`20,15%`** | **`+30,96%`** | **`+0,84`** | **Set (`17.434`)** |
| *Média* | *Linha de base (`2003–2026`)* | *`42.813`* | *`224.366`* | *`19,22%`* | *`0,00%`* | *`0,00`* | *—* |

> **Descoberta Mensal (`08_anomalia_mensal_2024_vs_media_historica.png`):** Embora `2004` tenha liderado o total anual (`74.214`) por manter fogo forte em agosto (`17.861`), novembro (`15.958`) e dezembro (`10.231`), **`2024` superou o próprio `2004` em setembro (`17.434` contra `14.249`)**, rompendo o percentil 90 histórico (`P90`)!

---

## 3. Epicentro Municipal de `2024` no Pará (`AQUA_M-T`)

| Ranking | Município | Focos em `2024` (`AQUA_M-T`) |
| :---: | --- | ---: |
| **1º** | **São Félix do Xingu** | `7.356` |
| **2º** | **Altamira** | `5.996` |
| **3º** | **Novo Progresso** | `4.787` |
| **4º** | **Itaituba** | `3.333` |
| **5º** | **Portel** | `1.925` |
| **6º** | **Jacareacanga** | `1.701` |
| **7º** | **Ourilândia do Norte** | `1.625` |
| **8º** | **Cumaru do Norte** | `1.347` |
| **9º** | **Santana do Araguaia** | `1.222` |
| **10º** | **Moju** | `1.133` |

---

## 4. Artefatos Atualizados para Este Cenário
- **Notebook:** `notebooks/05_serie_historica_2003_2026_e_recordes_2024.ipynb` e `notebooks/06_comparativo_brasil_regioes_e_biomas.ipynb`.
- **Tabelas (`outputs/tables/`):** `comparativo_anos_recordes_para_e_brasil_ref.csv`, `historico_2003_2026_para_e_brasil_ref.csv`, `historico_2003_2026_biomas_ref.csv`, `destaque_2024_top15_municipios_para_ref.csv`.
- **Figuras em `300 dpi` (`outputs/figures/`):** `07_historico_2003_2026_para_destaque_2024.png`, `08_anomalia_mensal_2024_vs_media_historica.png`, `09_historico_2003_2026_biomas_brasil_destaque_2024.png`, `10_focos_inpe_vs_area_queimada_mapbiomas_2024.png`, `11_comparativo_regioes_ibge_2003_2026.png` e `13_amazonia_legal_vs_restante_brasil_2003_2026.png`.
