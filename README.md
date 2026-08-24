# PROJETOS DASHBOARDS ESTRUTURADOS

Plataforma de prospecção de parcerias internacionais de pesquisa da **UEA
(Universidade do Estado do Amazonas)** — projeto GERBRAS. Cruza os
pesquisadores da UEA com pesquisadores de universidades parceiras no
exterior por **similaridade semântica** entre linhas de pesquisa, e
publica o resultado em dashboards navegáveis.

## Dashboards ao vivo

| Dashboard | Link ao vivo | Repositório |
|---|---|---|
| **DASHBOARD PROSPECÇÃO** — matching internacional (Alemanha, Gana, Angola, Argélia, África do Sul, Moçambique, Reino Unido) | [willpine1992.github.io/dashboard-geral](https://willpine1992.github.io/dashboard-geral/) | [dashboard-geral](https://github.com/willpine1992/dashboard-geral) |
| **DASHBOARD CONVÊNIOS UEA** | [willpine1992.github.io/dasboard-covenios-uea](https://willpine1992.github.io/dasboard-covenios-uea/) | [dasboard-covenios-uea](https://github.com/willpine1992/dasboard-covenios-uea) |
| **DASHBOARD GCUB** | [willpine1992.github.io/dashboad-gcub](https://willpine1992.github.io/dashboad-gcub/) | [dashboad-gcub](https://github.com/willpine1992/dashboad-gcub) |

## Estrutura do projeto

O trabalho é organizado em quatro etapas, cada uma na sua própria pasta:

```
WEBSCRAPING/  →  PADRONIZAÇAO/  →  MATCHING/  →  DASHBOARD/
(dados brutos)   (padronização)    (ranking)      (visualização)
```

### `WEBSCRAPING/`
Dados brutos raspados ou puxados via API de cada instituição parceira —
uma subpasta por país/universidade (Alemanha, Gana, Angola, Argélia,
África do Sul, Moçambique, Reino Unido, GCUB...). Cada uma busca no
OpenAlex os pesquisadores estrangeiros cujos trabalhos batem com as
keywords de pesquisa de cada pesquisador da UEA.

### `DATA BASE UEA/`
Dados de origem da UEA: currículos Lattes por programa de pós-graduação
(`LATTES/`) e a base extraída deles — pesquisadores, linhas de pesquisa e
palavras-chave (`LATTES/data/gerbras.db`).

### `PADRONIZAÇAO/`
Padroniza os termos de pesquisa antes da comparação: tradução PT→EN
(`deep-translator`), remoção de conectivos/stopwords e lematização
(spaCy), tanto do lado da UEA (currículos em português) quanto do lado
estrangeiro (keywords em inglês do OpenAlex).

### `MATCHING/`
O mecanismo de comparação: embeddings semânticos via **Sentence-BERT**
(`all-MiniLM-L6-v2`) e similaridade de cosseno entre as keywords do
pesquisador da UEA e o título real de uma publicação do candidato
estrangeiro. Substitui a antiga lógica de contar quantas keywords batiam
literalmente — capta parceiros com pesquisa relacionada mesmo quando a
redação é diferente (sinônimos, termos técnicos equivalentes etc.).

### `DASHBOARD/`
Os dashboards finais, cada um seu próprio repositório Git exportado para
GitHub Pages (links na tabela acima).

## Pipeline de matching, em resumo

1. **Aquisição** (`WEBSCRAPING/<país>/etl/*_match.py`): para cada
   pesquisador da UEA, busca no OpenAlex candidatos estrangeiros cujos
   trabalhos citam as mesmas keywords.
2. **Padronização** (`PADRONIZAÇAO/padronizar.py`): traduz, limpa e
   lematiza os termos de ambos os lados.
3. **Ranking semântico em lote** (`MATCHING/rerank.py --batch`): carrega o
   modelo Sentence-BERT uma única vez por país e rankeia todos os
   pesquisadores de uma vez (rankear um a um seria lento demais).
4. **Publicação**: os matches são gravados no banco do GERBRAS e exportados
   para os dashboards em `DASHBOARD/`.
