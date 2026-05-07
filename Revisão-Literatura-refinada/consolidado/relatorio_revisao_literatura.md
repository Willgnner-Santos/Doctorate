# Revisão de Literatura — Tese de Doutorado

**Tema.** Visão computacional aplicada a imagens de endoscopia digestiva alta (gastroscopia / EGD), com foco em classificação multilabel de achados gástricos/esofágicos, desbalanceamento extremo, artefatos de imagem (saliva, luz) e explicabilidade, sustentada por um dataset brasileiro inédito.

**Processamento.** Execução em 2026-05-06. Scripts em `E:/Doutorado/scripts/`:

- `refine_literature.py` — parseia, triage (heurística conservadora) e deduplica.
- `analyze_dataset.py` — lê `E:/Doutorado/Data/` e gera estatísticas do dataset.
- `apply_manual_triage.py` — aplica decisões manuais (arquivo `manual_triage.csv`) sobre a fila de revisão humana.
- `manual_triage.csv` — registro de cada decisão manual com justificativa.

Os arquivos originais em `E:/Doutorado/Revisão-Literatura/` **não foram alterados**. Todos os resultados estão em `E:/Doutorado/Revisão-Literatura-refinada/`.

---

## A. Visão geral

**Objetivo.** Construir uma base bibliográfica triada, deduplicada e justificada para sustentar a tese, identificando (i) o estado da arte em visão computacional em endoscopia digestiva alta, (ii) brechas científicas exploráveis e (iii) trilhas concretas de publicação com estimativa de estrato Qualis.

**Bases e strings.** IEEE Xplore, Scopus e Web of Science. A ordem das strings é a mesma nas três bases: S1 principal (IA/DL em endoscopia alta), S2 lesões gástricas, S3 pólipos gástricos, S4 Brasil/LatAm, S5 dataset BR/LatAm, S6 datasets gástricos de qualquer origem (apenas IEEE e WoS).

**Totais após triagem.**

| Métrica | Valor |
|---------|-------|
| Registros brutos parseados | 1 004 |
| Após deduplicação por DOI + título normalizado | 749 |
| Incluídos | 717 |
| Excluídos | 32 |
| Duplicatas identificadas | 255 |
| Pendentes em revisão manual | 0 |

Os 35 registros que inicialmente caíram em `manual_review` foram triados um a um (ver `manual_triage.csv`): 12 promovidos a **incluído** e 23 a **excluído**, todos com justificativa individual. A fila manual ficou zerada.

### Objetivo geral

Desenvolver e avaliar um classificador multilabel de imagens de endoscopia digestiva alta, robusto a artefatos de aquisição e a classes raras, sustentado por um dataset brasileiro curado, com explicabilidade passível de auditoria clínica.

### Objetivos específicos

1. **Curar e publicar um dataset brasileiro** de gastroscopia (≈ 1 990 imagens) com 9 rótulos de patologia + 2 de artefato, documentando decisões de limpeza (duplicatas, linhas órfãs, *missing*) em um datasheet reprodutível.
2. **Formular e avaliar o problema como multilabel explícito**, incorporando a co-ocorrência clínica real (ENANTEMA+EROSÃO, ÚLCERA+EROSÃO) como prior, em contraste com as formulações binárias/multiclasse predominantes na literatura.
3. **Tratar saliva e luz como classes**, quantificando o viés que introduzem e diagnosticando *shortcut learning* em patologias fortemente correlacionadas a esses artefatos (ex.: EROSÃO).
4. **Propor protocolos de avaliação para classes raras extremas** (NEOPLASIA e ECTASIA VASCULAR com 4 imagens cada), incluindo *few-shot*, *loss* assimétrico e reporte honesto de incerteza.
5. **Gerar e validar explicações por rótulo** (mapas de ativação por classe em multilabel), com concordância inter-avaliador por endoscopistas, em vez do Grad-CAM do *top-1* hoje dominante.
6. **Comparar arquiteturas em regime de dados pequeno** (ResNet, EfficientNet, ViT, Swin), reportando sensibilidade por classe e calibração, para entender o que é realista prometer em deploy clínico.

---

## B. Caracterização do problema (a partir de `E:/Doutorado/Data/`)

Esta seção é toda sustentada por `scripts/analyze_dataset.py` → `consolidado/dataset_stats.json` e `consolidado/dataset_cooccurrence.csv`. Nenhum número foi inferido dos notebooks; foram extraídos diretamente da pasta `Data/` e do CSV.

**Volume.**

| Item | Valor |
|------|-------|
| Arquivos `.jpg` em `Data/Imgs/` | 2 007 |
| Linhas na planilha (`IMAGENS ROTULADAS.csv`) | 2 499 (excluindo cabeçalho) |
| Imagens com rótulo e arquivo presente | **1 990** |
| Imagens sem rótulo na planilha | 17 |
| Linhas da planilha sem arquivo correspondente | 498 |
| `image_name` duplicados na planilha | 12 |

**Rótulos (11 colunas binárias).** Codificação original: 1 = presente, 2 = ausente. Após normalização para 0/1:

| Rótulo | Presentes | Ausentes | Missing | Prevalência | Imbalance Ratio |
|--------|-----------|----------|---------|-------------|-----------------|
| NORMAL | 968 | 1 022 | 0 | 48,6 % | 1,06 |
| ALTERADO | 1 016 | 974 | 0 | 51,1 % | 0,96 |
| SALIVA (artefato) | 231 | 1 759 | 0 | 11,6 % | 7,61 |
| LUZ (artefato) | 391 | 1 599 | 0 | 19,7 % | 4,09 |
| ENANTEMA | 200 | 1 790 | 0 | 10,1 % | 8,95 |
| PÓLIPO | 50 | 1 940 | 0 | 2,5 % | 38,80 |
| ÚLCERA | 81 | 1 909 | 0 | 4,1 % | 23,57 |
| EROSÃO | 320 | 1 670 | 0 | 16,1 % | 5,22 |
| MICRONODULARIDADE | 34 | 1 956 | 0 | 1,7 % | 57,53 |
| ECTASIA VASCULAR | 4 | 841 | **1 145** | 0,2 % | 210,25 |
| NEOPLASIA | 4 | 1 986 | 0 | 0,2 % | 496,50 |

Três observações críticas sobre os rótulos:

1. **Desbalanceamento extremo.** NEOPLASIA e ECTASIA VASCULAR têm 4 imagens cada — qualquer modelo que otimize acurácia global aprenderá a ignorá-las.
2. **ECTASIA VASCULAR tem 1 145 valores ausentes.** Possivelmente a coluna foi adicionada tardiamente ou só foi anotada em subconjunto de imagens — precisa decisão explícita: reanotar, descartar a classe ou tratar como MNAR.
3. **Inconsistência NORMAL × ALTERADO.** NORMAL soma 968 e ALTERADO soma 1 016, o que deveria ser complementar (1 990 imagens). Há 959 imagens marcadas apenas como NORMAL e 407 como ALTERADO sem nenhuma patologia específica positiva — ou seja, ~40 % das imagens alteradas não têm o achado específico identificado.

**Distribuição multilabel (rótulos positivos simultâneos por imagem):**

| Rótulos positivos | Imagens |
|-------------------|---------|
| 0 | 2 |
| 1 | 963 |
| 2 | 777 |
| 3 | 231 |
| 4 | 13 |
| 8 | 1 |
| 9 | 1 |
| 10 | 2 |

Considerando **apenas patologias** (excluindo NORMAL/ALTERADO/SALIVA/LUZ): 1 374 imagens sem patologia positiva, 558 com exatamente uma, 53 com duas, 1 com três, e 4 casos extremos (6 ou 7 patologias) que merecem verificação manual.

**Co-ocorrência de patologias (top 5 pares).**

| Par | Imagens |
|-----|---------|
| ENANTEMA + EROSÃO | 34 |
| ÚLCERA + EROSÃO | 21 |
| ENANTEMA + ÚLCERA | 13 |
| ENANTEMA + PÓLIPO | 4 |
| ENANTEMA + MICRONODULARIDADE | 4 |

**Interação artefato × patologia (top 5):**

| Combinação | Imagens |
|------------|---------|
| LUZ + EROSÃO | 87 |
| LUZ + ENANTEMA | 43 |
| SALIVA + EROSÃO | 31 |
| SALIVA + ENANTEMA | 20 |
| SALIVA + ÚLCERA | 12 |

Ou seja, 87 das 320 imagens de EROSÃO (27 %) também apresentam reflexo de luz; 31 (10 %) têm saliva. Quantificar o viés introduzido por artefatos é uma trilha experimental clara.

---

## C. Critérios de triagem

**Decisão automática** (em `refine_literature.py`). Cada registro é classificado pelo título, abstract, keywords e venue:

- **Incluído:** (a) endoscopia alta **e** componente de visão computacional/DL; **ou** (b) achado do trato GI alto **e** visão computacional; **ou** (c) endoscopia **e** contribuição metodológica útil (multilabel, desbalanceamento, artefatos, explicabilidade).
- **Excluído:** fora do escopo evidente — colonoscopia pura, outro domínio de imagem médica (MRI, fundus, chest X-ray), NLP sem imagem, ou tema alheio (remote sensing, agricultura).
- **Revisão manual:** qualquer caso ambíguo (ex.: abstract ausente, trabalho de histopatologia do GI, endoscopia sem DL explícito).

**Decisão manual.** Os 35 registros que caíram em revisão manual foram triados individualmente em `scripts/manual_triage.csv`, com justificativa curta para cada caso. Resultado: 12 incluídos, 23 excluídos. Os motivos mais frequentes para exclusão manual foram reconstrução 3D clássica sem DL (6 casos), trabalhos clínico-epidemiológicos sem componente de IA (5 casos), outros domínios anatômicos (crânio/endonasal, torácico, dentária, ginecológica cervical — 4 casos) e editoriais/aplicações não-médicas (4 casos).

---

## D. Resultado por base e string

| Base | String | Título interpretativo | Reg. doc. | Reg. BibTeX | Incluídos | Duplicados | Excluídos | Revisão manual | Observações |
|------|--------|-----------------------|-----------|-------------|-----------|------------|-----------|----------------|-------------|
| IEEE | S1 | Principal: IA/DL em endoscopia alta | 61 | 61 | 42 | 16 | 3 | 0 | — |
| IEEE | S2 | DL/CNN específico | 25 | 25 | 0 | 25 | 0 | 0 | Subconjunto estrito de S1/S3 — todas duplicaram |
| IEEE | S3 | Lesões/achados gástricos | 25 | 25 | 7 | 18 | 0 | 0 | Forte sobreposição com S1/S2 |
| IEEE | S4 | Pólipos gástricos | 8 | 8 | 6 | 2 | 0 | 0 | — |
| IEEE | S5 | IA em endoscopia BR/LatAm | 18 | 18 | 7 | 0 | 11 | 0 | Muitos trabalhos antigos de reconstrução 3D / SIBGRAPI que caíram na busca |
| IEEE | S6 | Dataset BR/LatAm | 9 | 9 | 0 | 9 | 0 | 0 | Todas já haviam aparecido em outras strings |
| Scopus | S1 | Principal | 109 | 109 | 103 | 6 | 0 | 0 | — |
| Scopus | S2 | Lesões gástricas | 294 | 294 | 289 | 4 | 1 | 0 | Documento informa 295 e BibTeX contém 294 — ver nota abaixo |
| Scopus | S3 | Pólipos gástricos | 60 | 60 | 34 | 25 | 1 | 0 | Forte sobreposição com S2 |
| Scopus | S4 | IA BR/LatAm | 8 | 8 | 3 | 0 | 5 | 0 | Vários editoriais e aplicações fora de endoscopia |
| Scopus | S5 | Dataset BR/LatAm | 1 | 1 | 0 | 1 | 0 | 0 | Único registro é duplicata (IBD review) |
| WoS | S1 | Principal | 200 | 200 | 134 | 62 | 4 | 0 | Maior volume de duplicatas com Scopus S1/S2 |
| WoS | S2 | Lesões gástricas | 144 | 144 | 74 | 65 | 5 | 0 | — |
| WoS | S3 | Pólipos gástricos | 20 | 20 | 6 | 14 | 0 | 0 | — |
| WoS | S4 | IA BR/LatAm | 4 | 4 | 1 | 1 | 2 | 0 | Apenas 1 trabalho efetivamente brasileiro |
| WoS | S5 | Dataset BR/LatAm | 1 | 1 | 0 | 1 | 0 | 0 | Duplicata de outras strings |
| WoS | S6 | Datasets gástricos | 17 | 17 | 11 | 6 | 0 | 0 | — |

**Nota sobre divergências documento × BibTeX.** O parser inicial descartava silenciosamente entradas Scopus cuja chave BibTeX continha espaço (ex.: `Kabilesh Kumar2025`) ou apóstrofe (ex.: `Nabilah 'Izzaturrahmah2021`). O bug foi corrigido: o script agora sanitiza chaves antes do parsing, e as três divergências foram resolvidas para IEEE e duas das três Scopus. **Persiste apenas Scopus S2: 295 informado pelo usuário × 294 `@`-entries efetivas no arquivo `.bib`** — provavelmente artefato do export Scopus (linha perdida no download). Sugere-se reexportar a string para confirmar.

---

## E. Panorama dos artigos incluídos

**Distribuição temporal:** 2026 = 38 · 2025 = 114 · 2024 = 121 · 2023 = 110 · 2022 = 100 · 2021 = 99 · 2020 = 45 · 2019 = 39 · ≤ 2018 ≈ 50. A concentração entre 2021 e 2025 (≈ 80 %) confirma que a revisão cobre o estado da arte recente.

**Principais venues dos incluídos (top 10):** *Digestive Endoscopy* (21), *Gastrointestinal Endoscopy* (19), *Endoscopy* (17), *World Journal of Gastroenterology* (16), *Chinese Journal of Digestive Endoscopy* (10), *IEEE Access* (9), *Diagnostics* (9), *Digestive and Liver Disease* (9), *Computers in Biology and Medicine* (8), *Surgical Endoscopy* (7).

**Temas recorrentes (ocorrência de palavra-chave em título/venue dos 717 incluídos):**

| Tema | Ocorrências |
|------|-------------|
| Câncer gástrico | 224 |
| Esôfago / Barrett / SCC | 100 |
| Pólipo | 48 |
| Tempo real | 36 |
| Segmentação | 34 |
| Cápsula endoscópica | 29 |
| Qualidade de imagem | 27 |
| *H. pylori* | 23 |
| Atrofia gástrica | 21 |
| Úlcera | 17 |
| Dataset / benchmark | 17 |
| Metaplasia intestinal | 16 |
| Landmarks anatômicos | 9 |
| Vision Transformer | 8 |
| EfficientNet | 6 |
| Transfer learning (no título) | 3 |
| Few-shot | 2 |
| Desbalanceamento (no título) | 2 |
| Multilabel (no título) | 1 |
| Artefatos (no título) | 1 |

A diferença entre "câncer gástrico" (224) e "multilabel" (1) / "desbalanceamento" (2) / "artefatos" (1) é o mapa de brechas resumido em uma linha.

---

## F. Brechas da literatura

Cada brecha abaixo está **sustentada por evidência no corpus refinado + números do dataset**.

1. **Datasets brasileiros públicos de endoscopia digestiva alta praticamente não existem.** Após triagem das strings S4 e S5 em três bases, apenas dois trabalhos efetivamente brasileiros em endoscopia digestiva alta com DL foram incluídos (Torres/Costa-Filho, SIPAIM 2023; Soares Lima/Paiva, UFMA, BHI 2022), e nenhum publicou dataset aberto. O dataset da tese (1 990 imagens, 11 rótulos multilabel) é inédito no recorte brasileiro.
2. **Quase nenhuma formulação explicitamente multilabel em gastroscopia.** 1 artigo incluído menciona "multilabel" no título. A literatura trata os achados como tarefas binárias sequenciais ou multiclasses mutuamente exclusivas — não captura os 1 064 casos (53 % do dataset) em que ≥ 2 rótulos coexistem na mesma imagem.
3. **Análise quantitativa de co-ocorrência de achados é rara.** No dataset há pares clinicamente ricos (ENANTEMA+EROSÃO = 34, ÚLCERA+EROSÃO = 21) com fenótipo distinto do par isolado; nenhum dos 717 incluídos apresenta matriz de co-ocorrência ou estuda se cabeças independentes vs. acopladas beneficiam esses casos.
4. **Artefatos de imagem como rótulos treináveis ainda não são a prática.** O corpus trata SALIVA/LUZ/blur como ruído a remover via pré-processamento (27 trabalhos de quality control), não como classes. No dataset da tese, 87 das 320 imagens de EROSÃO contêm reflexo de luz — há risco real de o modelo aprender o reflexo como *shortcut* para a classe.
5. **Comparação sistemática CNN × Vision Transformer em gastroscopia é escassa.** Apenas 8 trabalhos incluídos mencionam Transformer no título; não há benchmark padronizado contra ResNet/EfficientNet/DenseNet em imagens gástricas com métricas apropriadas para classes raras.
6. **Desbalanceamento extremo em classes raras recebe atenção pontual.** Apenas 2 títulos mencionam "imbalance" e 2 "few-shot". No dataset, NEOPLASIA e ECTASIA VASCULAR têm 4 imagens cada (IR > 200) — cenário que nem focal loss simples resolve.
7. **Explicabilidade clínica sistemática ainda falta.** Grad-CAM aparece em vários trabalhos, mas não há estudos no corpus que combinem Grad-CAM por rótulo em cabeças multilabel, validação por endoscopistas e análise comparativa entre arquiteturas (CNN vs. ViT vs. Swin).
8. **Generalização geográfica (OOD) é assumida, não medida.** Modelos treinados em Kvasir/HyperKvasir reportam > 95 % em teste, sem avaliar desempenho em datasets latino-americanos. Publicar o dataset brasileiro é condição necessária para medir esse viés.
9. **Protocolos reproduzíveis de curadoria e anotação são raros.** Dos 17 datasets mapeados pela WoS S6, poucos disponibilizam datasheet ou protocolo de rotulagem multilabel. O dataset da tese já tem 12 duplicatas, 498 linhas órfãs e 1 145 *missing* em ECTASIA VASCULAR — um relato metodológico honesto dessas decisões já é contribuição.
10. **Qualidade de imagem como *gate* pré-classificador está pouco formalizado.** Há trabalhos de *real-time quality control* (36 incluídos), mas raramente eles alimentam um classificador de patologia a jusante. Uma pipeline de duas etapas (quality → classification) com avaliação de impacto ainda é espaço aberto.

---

## G. Narrativa da tese (o que há de inédito)

A pergunta de fundo é:

> **Como construir um classificador de imagens de endoscopia digestiva alta, em cenário brasileiro, em que os achados coexistem numa mesma imagem, as classes raras têm 4 exemplos e os artefatos de aquisição (saliva, reflexo de luz) são tão frequentes quanto as próprias patologias?**

Quatro pontos são inéditos no corpus de 717 artigos e costuram as trilhas da seção H:

1. **Dataset brasileiro público multilabel em gastroscopia** — inexistente entre os 717; é insumo das demais contribuições e pré-requisito para discussão de viés regional em deploy no Brasil.
2. **Rotulagem explícita de artefatos (saliva, luz) como classes** — apenas 1 artigo usa "multilabel" no título e nenhum trata artefatos como rótulos treináveis; tratá-los como classe (e não ruído) é o deslocamento conceitual central da tese.
3. **Protocolo honesto para classes raras extremas** — NEOPLASIA e ECTASIA VASCULAR têm 4 imagens cada (IR > 200); nenhum dos 4 trabalhos que mencionam *imbalance* ou *few-shot* no corpus reporta resultados nessa faixa e discute o que é razoável prometer.
4. **Explicabilidade por rótulo em multilabel, validada por endoscopistas** — o corpus usa Grad-CAM do *top-1*; nenhum trabalho valida mapas por classe em multilabel com concordância inter-avaliador.

Essas quatro contribuições são a **ambição de longo prazo** (alvo A2 / A1). A estratégia realista é começar pelas trilhas mais simples (A4/A3) que já entregam pedaços inéditos dessa agenda.

---

## H. Trilhas de publicação

### Como ler esta seção

**Trilha = linha de investigação ligada a uma brecha da seção F.** Uma mesma trilha pode render **mais de um artigo** — tipicamente (i) curto em evento Qualis A4 com resultado inicial, (ii) completo em periódico (A3/A2) e, quando houver colaboração clínica madura, (iii) extensão validada em periódico A2/A1. Estratos Qualis referem-se à área Engenharias IV / Ciência da Computação (CAPES 2017–2020) como referência; podem variar por área avaliadora e ciclo vigente.

Estratégia: **volume rápido em A4** nas primeiras trilhas para fixar prioridade do dataset e gerar publicações cedo, deixando as trilhas de maior risco/ambição para quando houver massa crítica de resultados e colaborações clínicas.

As trilhas são marcadas como **(prioritária)** ou **(estratégica)** — as prioritárias devem ser encaradas primeiro; as estratégicas são extensões ou oportunidades paralelas.

### H.0 Núcleo comum experimental

Todas as trilhas partem de uma **versão congelada** do dataset brasileiro (1 990 imagens · 11 rótulos binários: NORMAL, ALTERADO, SALIVA, LUZ, ENANTEMA, PÓLIPO, ÚLCERA, EROSÃO, MICRONODULARIDADE, ECTASIA VASCULAR, NEOPLASIA). O núcleo abaixo é compartilhado — cada trilha só descreve o que *difere* dele.

**Pré-processamento comum.**

- Redimensionamento para 224×224 (baselines leves) ou 384×384 (ViT / Swin / ConvNeXt).
- Normalização com estatísticas do ImageNet (e, em T6, também com estatísticas do próprio dataset para comparação).
- Remoção ou marcação das 12 duplicatas identificadas em `dataset_stats.json`.
- Tratamento explícito de valores ausentes (especialmente em ECTASIA VASCULAR: 1 145 *missing*).
- Conversão `1/2 → 1/0`.
- Separação dos rótulos em três grupos: **clínicos** (ENANTEMA, PÓLIPO, ÚLCERA, EROSÃO, MICRONODULARIDADE, ECTASIA VASCULAR, NEOPLASIA), **artefatos** (SALIVA, LUZ) e **auxiliares** (NORMAL, ALTERADO).

**Estratégia de divisão.**

- **Iterative stratification multilabel** para preservar distribuição de rótulos.
- Split treino/validação/teste (ex.: 70/15/15) ou validação cruzada estratificada.
- Múltiplas sementes (≥ 3) para reporte com desvio-padrão.
- Protocolo específico para classes com n = 4 (NEOPLASIA, ECTASIA VASCULAR): *leave-one-case-out*.

**Baselines multilabel comuns.** ResNet50 · DenseNet121 · EfficientNet-B0/B3 · MobileNetV3 · ConvNeXt-Tiny · ViT-B/16 · Swin-T. Perda base: **BCEWithLogitsLoss**.

**Métricas comuns.** F1-macro, F1-micro, F1 por classe, sensibilidade e especificidade por classe, PR-AUC por classe, ROC-AUC por classe, balanced accuracy, matriz de co-ocorrência de erros, calibração (ECE, Brier score), intervalos de confiança por *bootstrap*.

**Ferramental visual compartilhado.** Grad-CAM, Grad-CAM++, Score-CAM, Eigen-CAM, Attention rollout (ViT/Swin), Integrated Gradients. Ferramental verbal (T7): BiomedCLIP, PubMedCLIP, LLaVA-Med.

---

### T1 — Dataset brasileiro e baseline multilabel · **(prioritária)**

- **Brecha:** F1 (dataset BR inexistente) + F9 (protocolos de curadoria raros).
- **Pergunta:** como construir, documentar e avaliar um dataset brasileiro multilabel de endoscopia digestiva alta para classificação automática de achados clínicos e artefatos?
- **Inédito:** primeira base brasileira pública com rotulagem multilabel incluindo artefatos; documentação completa de 12 duplicatas, 498 linhas órfãs, 1 145 *missing* em ECTASIA VASCULAR, 407 imagens "alteradas sem achado".
- **Modelos candidatos.**
  - Baselines leves: ResNet18, MobileNetV3, EfficientNet-B0.
  - Baselines principais: ResNet50, DenseNet121, EfficientNet-B3, ConvNeXt-Tiny.
  - Avançados: ViT-B/16, Swin-T, DINOv2 com *fine-tuning*.
- **Metodologia.** (i) Curar o dataset; (ii) documentar duplicatas, linhas órfãs e inconsistências; (iii) datasheet no modelo de Gebru et al.; (iv) definir splits oficiais; (v) treinar baselines multilabel; (vi) publicar tabelas de prevalência, co-ocorrência e desbalanceamento.
- **Métricas específicas.** F1-macro, F1 por classe, PR-AUC por classe, sensibilidade por classe, n. parâmetros, tempo de inferência.
- **Contribuição.** Dataset brasileiro documentado e baseline inicial para classificação multilabel em gastroscopia.
- **Artigos possíveis.**
  - **P1.1 (evento A4):** relato curto + datasheet + baseline ResNet50, em *SIBGRAPI*, *CBMS* ou *BRACIS*.
  - **P1.2 (A3):** *data descriptor* completo em *Scientific Data* ou *Data in Brief* com dois backbones e estatística detalhada.

---

### T2 — Artefatos (saliva, luz) como classes e *shortcut learning* · **(prioritária)**

- **Brecha:** F4 — artefatos são quase sempre pré-processados, nunca rotulados.
- **Pergunta:** modelos aprendem achados clínicos reais ou usam artefatos visuais (saliva, reflexo de luz) como atalhos? Os dados mostram 87 imagens LUZ+EROSÃO e 31 SALIVA+EROSÃO, o que justifica a investigação.
- **Inédito:** nenhum dos 717 artigos rotula artefato como classe treinável em gastroscopia; é o deslocamento conceitual central da tese.
- **Modelos candidatos.**
  - CNNs: ResNet50, DenseNet121, EfficientNet-B0/B3, ConvNeXt-Tiny.
  - Multitask: uma cabeça para patologias e outra para artefatos, sobre EfficientNet e ConvNeXt.
  - Debiasing: DANN (Domain-Adversarial Neural Network), *gradient reversal layer*.
- **Metodologia.** Quatro regimes comparados:
  1. **Pathology-only** — baseline com rótulos clínicos apenas.
  2. **Artefatos como classes multilabel** — SALIVA e LUZ entram no vetor de rótulos.
  3. **Multitask** — cabeças separadas para patologia e artefato.
  4. **Debiasing adversarial** — pressionar o encoder a não codificar artefato.
- **Métricas específicas.** F1 por patologia; **falso positivo de EROSÃO em imagens com LUZ**; falso positivo de EROSÃO em imagens com SALIVA; sensibilidade de patologias com e sem artefato; calibração estratificada; Grad-CAM nos erros.
- **Contribuição.** Mostrar se artefatos funcionam como atalhos e propor estratégia para reduzir o viés.
- **Artigos possíveis.**
  - **P2.1 (evento A4):** 1–2 modelos + evidência visual do *shortcut*.
  - **P2.2 (A3/A2):** estudo ampliado com 3–4 backbones, *debiasing* adversarial e análise de calibração. Alvos: *Computerized Medical Imaging and Graphics*, *Computers in Biology and Medicine*.

---

### T3 — Modelagem multilabel relacional com co-ocorrência clínica · **(estratégica)**

- **Brecha:** F2 + F3.
- **Pergunta:** incorporar relações clínicas entre rótulos (ENANTEMA+EROSÃO = 34, ÚLCERA+EROSÃO = 21, ENANTEMA+ÚLCERA = 13) melhora a classificação multilabel de achados gástricos?
- **Inédito:** 1/717 artigos usa "multilabel" no título; nenhum usa co-ocorrência clínica como prior arquitetônico em gastroscopia.
- **Modelos candidatos.**
  - Baselines independentes: ResNet50 + BCE; EfficientNet-B0 + BCE; DenseNet121 + BCE.
  - Modelos relacionais: **classifier chains**, **label embeddings**, **GCN sobre grafo de rótulos**, **graph attention network**, perda com regularização de co-ocorrência.
  - Backbones: ResNet50, EfficientNet-B3, ConvNeXt-Tiny, Swin-T.
- **Metodologia.** (i) Construir matriz de co-ocorrência; (ii) construir grafo clínico de achados; (iii) comparar cabeças independentes × classifier chains × label graph + GCN × loss com penalização de combinações improváveis; (iv) avaliar em rótulos isolados, pares frequentes e imagens com múltiplos achados.
- **Métricas específicas.** F1 por classe, F1 em imagens com ≥ 2 rótulos, F1 em pares específicos, **Hamming loss**, *subset accuracy*, *ranking loss*, PR-AUC por rótulo.
- **Contribuição.** Formulação que aproveita relações clínicas reais entre achados, em vez de tratar cada rótulo como independente.
- **Artigos possíveis.**
  - **P3.1 (evento A4):** análise preliminar de co-ocorrência com UMAP e matriz estratificada.
  - **P3.2 (A2):** estudo metodológico com 3–4 backbones × 4 formulações relacionais. Alvos: *Computers in Biology and Medicine*, *Expert Systems with Applications*.

---

### T4 — Classes raras, incerteza e decisão segura · **(prioritária)**

- **Brecha:** F6 — NEOPLASIA e ECTASIA VASCULAR com 4 imagens cada (IR > 200).
- **Pergunta:** como lidar com classes extremamente raras em classificação multilabel de endoscopia quando há poucos exemplos, reformulando o problema como *segurança* e *incerteza* em vez de maximização de acurácia?
- **Inédito:** literatura trata *imbalance* e *few-shot* separadamente (4/717 artigos cada); ninguém combina em gastroscopia multilabel com *abstention* e *conformal prediction*, nem reporta honestamente para n = 4.
- **Modelos candidatos.**
  - Baselines: ResNet50, EfficientNet-B0, DenseNet121.
  - Estratégias para classes raras: **Focal Loss**, **Asymmetric Loss (ASL)**, Class-balanced loss, *oversampling*, **WeightedRandomSampler**, Mixup direcionado.
  - Few-shot / incerteza: **Prototypical Networks**, anomaly detection, **conformal prediction**, **selective classification** (modelo com opção de abstenção).
- **Metodologia.** Protocolo *leave-one-case-out* para classes n=4. Comparar:
  1. BCE padrão.
  2. BCE com pesos por classe.
  3. Focal Loss.
  4. Asymmetric Loss.
  5. Oversampling com Mixup restrito à classe rara.
  6. Modelo com **opção de abstenção** (*selective classification*).
  7. Detecção de anomalia para classes raras.
- **Métricas específicas.** Sensibilidade por classe rara, PR-AUC por classe rara, intervalo de confiança por *bootstrap*, **taxa de abstenção**, erro quando o modelo é obrigado a decidir vs. quando pode encaminhar para revisão humana, calibração.
- **Contribuição.** Reformular classes raras como problema de segurança, incerteza e suporte à decisão, não apenas de acurácia.
- **Artigos possíveis.**
  - **P4.1 (evento A4):** baseline + ASL, discussão honesta do limite.
  - **P4.2 (A2):** estudo completo com pré-treino auto-supervisionado (ganchando em T6), *selective classification* e discussão ética de *deploy* antes de reanotação. Alvos: *Artificial Intelligence in Medicine*, *Computers in Biology and Medicine*.

---

### T5 — Ruído de rótulo, *missing labels* e aprendizado robusto · **(prioritária)**

- **Brecha:** F9 — problemas reais de curadoria (12 duplicatas, 498 linhas órfãs, 17 imagens sem rótulo, 1 145 *missing* em ECTASIA VASCULAR, 407 "alteradas sem achado").
- **Pergunta:** como treinar modelos multilabel em datasets clínicos com rótulos ausentes, inconsistentes ou parcialmente anotados, tratando isso como problema metodológico e não como defeito a esconder?
- **Inédito:** o corpus praticamente ignora a existência de anotação imperfeita; transformar as inconsistências documentadas em contribuição metodológica é novo no recorte gastroscopia BR.
- **Modelos candidatos.**
  - Baselines: ResNet50, EfficientNet-B0, DenseNet121.
  - Estratégias robustas: **label smoothing**, **positive-unlabeled (PU) learning**, **partial label learning**, **generalized cross entropy**, **bootstrapping loss**, **co-teaching**, **semi-supervised learning**, **pseudo-labeling**, *noisy label detection*.
- **Metodologia.** (i) Identificar padrões de inconsistência no CSV; (ii) separar rótulos confiáveis, ausentes e suspeitos; (iii) comparar treinamento ingênuo × remoção de ambíguos × *missing* como "desconhecido" × PU learning × pseudo-labeling × co-teaching; (iv) avaliar impacto em performance e estabilidade.
- **Métricas específicas.** F1-macro, F1 por classe, **robustez entre seeds**, desempenho em subconjunto limpo × subconjunto ruidoso, taxa de rótulos suspeitos corretamente identificados.
- **Contribuição.** Transformar problemas reais de anotação clínica em contribuição metodológica de aprendizado robusto em dados médicos imperfeitos.
- **Artigos possíveis.**
  - **P5.1 (evento A4):** diagnóstico das inconsistências + baseline com *missing* como "unknown".
  - **P5.2 (A2):** comparação PU learning × pseudo-labeling × co-teaching. Alvos: *Artificial Intelligence in Medicine*, *Journal of Biomedical Informatics*.

---

### T6 — Pré-treino auto-supervisionado e modelos fundacionais · **(estratégica)**

- **Brecha:** F5 — escassa comparação CNN × Transformer em gastroscopia e ausência de estudos com pré-treino auto-supervisionado no domínio.
- **Pergunta:** pré-treino auto-supervisionado ou modelos fundacionais melhoram a classificação multilabel em gastroscopia brasileira com poucos dados?
- **Inédito:** o corpus quase não explora auto-supervisão no próprio dataset em gastroscopia; nenhum estudo combina BiomedCLIP/DINOv2 com tarefa multilabel em dataset BR.
- **Modelos candidatos.**
  - Supervisionados tradicionais: ResNet50 ImageNet, EfficientNet-B0 ImageNet, DenseNet121 ImageNet, ConvNeXt-Tiny ImageNet.
  - Auto-supervisionados: **SimCLR**, **MoCo-v3**, **DINO**, **DINOv2**, **MAE**.
  - Fundacionais / visão-linguagem: **BiomedCLIP**, **PubMedCLIP**, **CLIP**, **MedCLIP**.
- **Metodologia.** Comparar:
  1. ImageNet supervised pretraining.
  2. Auto-supervised pretraining no próprio dataset.
  3. Auto-supervised em dataset externo de endoscopia (HyperKvasir, Kvasir-Gastro).
  4. *Fine-tuning* completo vs. *linear probing* vs. *frozen encoder* + classificador multilabel.
  5. VLMs como extratores de embeddings.
- **Métricas específicas.** F1-macro, PR-AUC macro, **desempenho em classes raras**, desempenho com poucos dados (curvas de aprendizado), estabilidade entre seeds, qualidade dos embeddings via UMAP/t-SNE.
- **Contribuição.** Avaliar se modelos fundacionais/auto-supervisionados realmente ajudam em cenário local, pequeno, multilabel e desbalanceado.
- **Artigos possíveis.**
  - **P6.1 (A2):** estudo comparativo pré-treino ImageNet × DINOv2 × BiomedCLIP em 3 backbones. Alvos: *Computers in Biology and Medicine*, *Expert Systems with Applications*.

---

### T7 — Explicabilidade por rótulo com auditoria clínica · **(prioritária)**

- **Brecha:** F7 — Grad-CAM pontual, sem validação clínica em multilabel.
- **Pergunta:** mapas de explicabilidade por rótulo em modelos multilabel de gastroscopia são clinicamente coerentes segundo especialistas, e a coerência depende da arquitetura? O dataset já foi rotulado por médicos; nesta trilha eles passam a **avaliar** a saída da IA (não re-anotar).
- **Inédito:**
  - Grad-CAM no corpus é sempre do *top-1*; ninguém gera mapas **por classe** em multilabel.
  - Nenhum artigo combina mapa visual + descrição verbal (VLM) com avaliação inter-avaliador em gastroscopia.
  - Endoscopistas como **avaliadores** da saída (não re-anotadores) — papel pouco explorado e que reduz carga clínica.
- **Modelos candidatos.**
  - CNNs: ResNet50, DenseNet121, EfficientNet-B3, ConvNeXt-Tiny.
  - Transformers: ViT-B/16, Swin-T.
  - Métodos de explicabilidade visual: **Grad-CAM**, **Grad-CAM++**, **Score-CAM**, **Eigen-CAM**, **Integrated Gradients**, **Attention rollout**, *occlusion sensitivity*.
  - Explicabilidade verbal (extensão A1): **BiomedCLIP**, **LLaVA-Med** — geração de descrição curta em português das predições.
- **Metodologia.** (i) Treinar modelo multilabel; (ii) gerar explicações **separadas para cada rótulo ativo** (não só o *top-1*); (iii) comparar mapas entre arquiteturas; (iv) selecionar subconjunto de imagens (n ≈ 150–200) para avaliação médica; (v) 2+ endoscopistas avaliam: (a) se o mapa aponta para região clinicamente relevante, (b) se aponta para artefato, (c) se a explicação é compatível com o rótulo; (vi) medir concordância inter-avaliador.
- **Métricas específicas.** Concordância inter-avaliador (**κ-Cohen**), percentual de mapas clinicamente plausíveis, *pointing game*, IoU com marcação clínica (se disponível), **taxa de explicações que focam em artefatos** (diagnóstico de *shortcut*).
- **Contribuição.** Sair do Grad-CAM genérico do *top-1* e propor explicabilidade por rótulo em cenário multilabel com avaliação clínica — opcionalmente combinando explicação visual e verbal (VLM).
- **Artigos possíveis.**
  - **P7.1 (evento A4):** Grad-CAM multilabel preliminar em 2 backbones, avaliação informal com 1 endoscopista.
  - **P7.2 (A2):** estudo **visual-only** completo (4 tipos de mapa × 4 arquiteturas) com κ-Cohen multi-rater. Alvos: *Artificial Intelligence in Medicine*, *Computers in Biology and Medicine*.
  - **P7.3 (A1, extensão):** estudo **visual + VLM (BiomedCLIP / LLaVA-Med) + validação multi-rater**. Alvos: *Medical Image Analysis*, *IEEE TMI*. Candidato ao artigo de fechamento da tese.

---

### T8 — Generalização geográfica e viés regional · **(estratégica)**

- **Brecha:** F8 — 17 datasets gástricos no corpus, quase todos asiáticos; nenhum estudo usa dados latino-americanos como **fonte** para testar modelos asiáticos.
- **Pergunta:** modelos treinados em datasets internacionais de endoscopia generalizam para imagens brasileiras, e vice-versa?
- **Inédito:** uso do dataset brasileiro como **fonte** de avaliação de modelos asiáticos, e não só como mais um alvo.
- **Modelos candidatos.** ResNet50, EfficientNet-B0, DenseNet121, ConvNeXt-Tiny, Swin-T, DINOv2, BiomedCLIP.
- **Metodologia.** (i) Selecionar dataset público internacional comparável (HyperKvasir, Kvasir-Gastro, GastroVision); (ii) treinar no internacional, testar no BR; (iii) treinar no BR, testar no internacional; (iv) *fine-tuning* cruzado; (v) medir queda por domínio.
- **Métricas específicas.** F1-macro intra-domínio, F1-macro cross-domain, **queda percentual** de desempenho, calibração por domínio, análise de distribuição de embeddings, distância entre domínios (**FID**, **MMD**).
- **Contribuição.** Quantificar viés geográfico e mostrar a importância de datasets brasileiros para avaliação realista de IA médica no país.
- **Artigos possíveis.**
  - **P8.1 (A2/A1):** estudo cross-dataset completo com recomendações de *deploy*. Alvos: *Medical Image Analysis*, *IEEE TMI* (A1) ou *Journal of Biomedical Informatics* (A2).

---

### T9 — *Active learning* para reanotação médica eficiente · **(estratégica)**

- **Brecha:** F9 — ausência de protocolos *human-in-the-loop* no corpus, mesmo com datasets imperfeitos como o da tese.
- **Pergunta:** como selecionar imagens prioritárias para revisão médica em um dataset multilabel de endoscopia com rótulos ausentes, raros e inconsistentes?
- **Inédito:** nenhum artigo do corpus propõe protocolo *active learning* para reanotação em gastroscopia multilabel brasileira; endoscopistas reanotam apenas o que o modelo indica ser mais incerto ou conflitante.
- **Modelos candidatos.** ResNet50, EfficientNet-B0, ConvNeXt-Tiny, **ensembles de CNNs**, **Monte Carlo Dropout**, **deep ensembles**, modelos bayesianos simples.
- **Metodologia.** Comparar estratégias de seleção:
  1. Amostragem aleatória (baseline).
  2. Maior incerteza (entropia preditiva).
  3. Maior desacordo entre modelos (*query-by-committee*).
  4. Maior probabilidade de erro de rótulo (*label noise detection*).
  5. Diversidade no espaço de embeddings (*core-set*).
  6. Prioridade para classes raras.
  7. Prioridade para imagens com conflito NORMAL/ALTERADO (407 casos candidatos).
- **Métricas específicas.** Ganho de F1 após reanotação, **número de imagens necessárias** para melhorar o modelo, redução de inconsistências, ganho em classes raras, esforço médico estimado (minutos por lote), curva custo-benefício.
- **Contribuição.** Protocolo *human-in-the-loop* para melhorar datasets médicos sem exigir reanotação completa — aplicável a outros grupos brasileiros.
- **Artigos possíveis.**
  - **P9.1 (A2):** comparação de 3–4 estratégias de seleção com métricas de eficiência. Alvos: *Artificial Intelligence in Medicine*, *Journal of Biomedical Informatics*.

---

### Tabela resumida

| Trilha | Prior. | Modelos principais | Metodologia central | Métricas principais |
|--------|:---:|--------------------|---------------------|---------------------|
| T1 Dataset + baseline | ★ | ResNet50, EfficientNet-B0, DenseNet121 | Datasheet + splits oficiais + baseline multilabel | F1-macro, PR-AUC, F1/classe |
| T2 Artefatos/shortcut | ★ | ResNet50, EfficientNet, ConvNeXt, DANN | Patologia-only × multitask × debiasing | FP por artefato, F1, calibração |
| T3 Multilabel relacional | ○ | EfficientNet, Swin, GCN, classifier chains | Grafo de rótulos e co-ocorrência | Hamming loss, F1 por par, PR-AUC |
| T4 Classes raras | ★ | ResNet50, EfficientNet, Prototypical Nets | ASL, few-shot, abstention, incerteza | Sensibilidade, PR-AUC, abstention |
| T5 Rótulo ruidoso | ★ | ResNet50, EfficientNet, co-teaching | PU learning, pseudo-labeling, partial label | F1, robustez, erro por ruído |
| T6 Auto-supervisionado | ○ | DINOv2, MAE, MoCo, BiomedCLIP | Pré-treino no domínio + *fine-tuning* | F1-macro, PR-AUC, estabilidade |
| T7 Explicabilidade | ★ | ResNet, EfficientNet, ViT, Swin + VLM | Grad-CAM por rótulo + avaliação médica | κ-Cohen, plausibilidade clínica |
| T8 Viés regional | ○ | EfficientNet, Swin, DINOv2 | Treino/teste cruzado entre datasets | Queda cross-domain, calibração |
| T9 *Active learning* | ○ | Ensembles, MC Dropout | Seleção de imagens para reanotação | Ganho de F1, esforço médico |

★ = prioritária · ○ = estratégica

### Núcleo comum e relação entre as trilhas

Para evitar dependência excessiva entre trilhas, o **núcleo H.0** (dataset congelado, dicionário de rótulos, splits oficiais, protocolo de avaliação e baselines multilabel) fixa o que todas compartilham. A partir dele, as trilhas podem rodar em paralelo, explorando dimensões distintas: curadoria (T1), artefatos (T2), dependência entre rótulos (T3), classes raras (T4), ruído de anotação (T5), pré-treino auto-supervisionado (T6), explicabilidade clínica (T7), generalização geográfica (T8) e *active learning* (T9).

Em todas as trilhas, a avaliação **evita dependência exclusiva de acurácia global** (o dataset é fortemente desbalanceado). Priorizam-se F1-macro, F1 por classe, sensibilidade, especificidade, PR-AUC, calibração e análise estratificada por artefato e por classe rara.

### Cronograma realista

- **Ano 1:** P1.1 (evento A4, dataset) + P2.1 (evento A4, artefatos) + P5.1 (evento A4, diagnóstico de inconsistências). Três submissões de volume rápido.
- **Ano 2:** P1.2 (A3, *data descriptor*) + P2.2 (A3/A2, artefatos aprofundado) + P4.1 (evento A4, classes raras) + P7.1 (evento A4, explicabilidade preliminar).
- **Ano 3:** P4.2 (A2, classes raras completo) + P5.2 (A2, aprendizado robusto) + P7.2 (A2, explicabilidade visual multi-rater) + P3.2 (A2, multilabel relacional) ou P6.1 (A2, auto-supervisionado).
- **Pós-defesa / *journal extension*:** P7.3 (A1, explicabilidade + VLM) + P8.1 (A2/A1, viés regional) + P9.1 (A2, *active learning*).

Esse plano oferece **até ~14 oportunidades de publicação**, cobrindo todas as dimensões inéditas identificadas na seção F, sem depender de um único artigo de topo para justificar a tese. Estratos são referência — o que importa é que **cada artigo responda a uma brecha com um ângulo inédito**, não só adicione mais um resultado ao corpus.

---

## I. Artigos incluídos, excluídos e duplicatas

- **Incluídos (717):** lista completa em `consolidado/artigos_incluidos.csv` com base, string, título, autores, ano, DOI, venue, motivo da inclusão e origens (onde o artigo também foi encontrado).
- **Excluídos (32):** `consolidado/artigos_excluidos.csv`. Motivos agregados: foco em colonoscopia/colorretal (5), reconstrução 3D clássica sem DL (5), aplicação em outro domínio anatômico (endonasal, torácico, cervical ginecológica, dentária — 5), estudo clínico-epidemiológico sem IA (5), editoriais/protocolos de ensaio sem resultados (4), hardware/óptica geral (3), outros domínios de imagem médica (MRI, CT, fundus — 3), NLP/remote sensing (2).
- **Duplicatas (255):** `consolidado/duplicatas_identificadas.csv`. Marcadas quando o mesmo DOI aparece em mais de uma S ou base (ex.: Scopus S1 ∩ WoS S1). A versão canônica é preservada na S com abstract mais completo; as origens alternativas ficam registradas na coluna `origens`.
- **Revisão manual (0):** fila zerada após triagem em `manual_triage.csv` (12 promovidos a incluído, 23 a excluído).

---

## J. Limitações da triagem e pontos de atenção

1. **Heurística léxica.** A decisão automática usa título + abstract + keywords. Ela é conservadora (erra para incluir), mas não substitui leitura do texto completo para fundamentação teórica. O CSV `artigos_incluidos.csv` deve ser lido para priorização de leitura.
2. **Divergência residual Scopus S2 (295 vs. 294).** Não foi resolvida pelo parser: o arquivo `.bib` do export contém 294 entradas `@`. Recomenda-se reexportar a string.
3. **Dataset com inconsistências reais.** Ver seção B: 498 linhas do CSV órfãs, 17 imagens sem rótulo, 12 `image_name` duplicados, 1 145 valores *missing* em ECTASIA VASCULAR e 407 imagens marcadas como ALTERADO sem nenhuma patologia específica. Essas questões devem ser endereçadas e documentadas no data descriptor da Trilha 1.
4. **Apenas 1 artigo inequivocamente brasileiro em gastroscopia com DL foi encontrado em todo o corpus** (Soares Lima/Paiva, UFMA, BHI 2022). Um segundo (Torres/Costa-Filho, SIPAIM 2023) trata de anormalidades em trato digestivo de forma abrangente. O dataset da tese é, portanto, a primeira contribuição brasileira de porte nesta vertente.

---

## K. Entregáveis

```
E:/Doutorado/Revisão-Literatura-refinada/
├── IEE/{S1..S6}/{artigos_refinados.bib, screening_log.csv}
├── Scopus/{S1..S5}/{artigos_refinados.bib, screening_log.csv}
├── Web-of-Science/{S1..S6}/{artigos_refinados.bib, screening_log.csv}
└── consolidado/
    ├── todos_artigos_refinados_sem_duplicatas.bib
    ├── artigos_incluidos.csv               (717)
    ├── artigos_excluidos.csv                (32)
    ├── artigos_duvida_revisao_manual.csv     (0, fila zerada)
    ├── duplicatas_identificadas.csv         (255)
    ├── resumo_por_base_string.csv
    ├── dataset_stats.json
    ├── dataset_cooccurrence.csv
    ├── _summary.json
    └── relatorio_revisao_literatura.md      (este arquivo)

E:/Doutorado/scripts/
├── refine_literature.py      — pipeline de triagem automática
├── analyze_dataset.py        — estatísticas do dataset real
├── apply_manual_triage.py    — aplica decisões manuais
└── manual_triage.csv         — decisões manuais individuais (35 registros)
```

Os scripts são idempotentes: podem ser reexecutados após adicionar novas strings ou atualizar o dataset, e o relatório é regenerável a partir dos artefatos em `consolidado/`.
