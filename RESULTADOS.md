# Revalida-Bench v2 — resultados

Gerado em 2026-12-17T17:28:57-03:00 a partir de `results.json` (protocolo `rb2-pt-v2`, hash `64a3a71facb18938`). Os números deste texto são calculados do arquivo de dados, com o mesmo código do site.

## Resumo

- Na edição 2026/2 do Revalida (prova objetiva aplicada em 13/09/2026, gabarito definitivo em 04/12/2026), os 11 modelos comerciais que fizeram a prova inteira acertaram entre **94,3% e 98,9%** das 88 questões pontuadas.
- A prova é posterior ao corte de conhecimento declarado por todos os fabricantes avaliados (o mais recente: jun/2026).
- Na prova nova, a diferença de cada um desses modelos em relação às edições anteriores que respondeu ficou entre -1,2 e +5,3 pontos percentuais. Com 88 questões, o intervalo de 95% de cada modelo nessa edição tem vários pontos de largura.
- Nas 13 edições (1116 questões pontuadas), os modelos comerciais com cobertura integral ficaram entre 89,4% (Claude Haiku 5.5) e 97,1% (Claude Fable 5.2).
- Entre os modelos abertos já avaliados, o melhor foi Gemma-4-31B-it (QAT 4 bits) (93,9%). Os demais: Qwen3.5-4B 84,2%, gpt-oss-20b 80,8%, Meditron3-Qwen2.5-14B 69,9%, Meditron3-Qwen2.5-7B 62,9%, BioMistral-7B-DARE 45,0%, Tucano-2b4-Instruct 7,0%.

## Edição 2026/2 (posterior a todos os cortes declarados)

| Modelo | Acertos | Acurácia | IC 95% | Corte declarado | Lançamento |
|---|---:|---:|---:|---|---|
| Claude Fable 5.2 | 87/88 | 98,9% | 93,8–99,8 | jun/2026 | 09/11/2026 |
| Claude Opus 5.5 | 87/88 | 98,9% | 93,8–99,8 | jun/2026 | 22/09/2026 |
| GPT-6 Astra | 87/88 | 98,9% | 93,8–99,8 | abr/2026 | não verificado |
| GPT-6.3 Astra | 87/88 | 98,9% | 93,8–99,8 | mai/2026 | 11/12/2026 |
| GPT-6.2 Astra | 87/88 | 98,9% | 93,8–99,8 | mai/2026 | 17/11/2026 |
| Gemini 4 Neon | 87/88 | 98,9% | 93,8–99,8 | mar/2026 | 18/11/2026 |
| Claude Fable 5.1 | 86/88 | 97,7% | 92,1–99,4 | jun/2026 | 01/09/2026 |
| Claude Sonnet 5.5 | 86/88 | 97,7% | 92,1–99,4 | jun/2026 | 28/09/2026 |
| GPT-6.2 Sol | 86/88 | 97,7% | 92,1–99,4 | jun/2026 | 17/11/2026 |
| GPT-6 Luna | 85/88 | 96,6% | 90,5–98,8 | mai/2026 | 22/09/2026 |
| Gemma-4-31B-it (QAT 4 bits) | 85/88 | 96,6% | 90,5–98,8 | não verificado | não verificado |
| Claude Haiku 5.5 | 83/88 | 94,3% | 87,4–97,5 | jun/2026 | 07/10/2026 |
| Qwen3.5-4B | 78/88 | 88,6% | 80,3–93,7 | não verificado | não verificado |
| Meditron3-Qwen2.5-14B | 67/88 | 76,1% | 66,3–83,8 | não verificado | não verificado |
| gpt-oss-20b | 65/88 | 73,9% | 63,8–81,9 | não verificado | não verificado |
| Meditron3-Qwen2.5-7B | 51/88 | 58,0% | 47,5–67,7 | não verificado | não verificado |
| BioMistral-7B-DARE | 39/88 | 44,3% | 34,4–54,7 | não verificado | não verificado |
| Tucano-2b4-Instruct | 7/88 | 8,0% | 3,9–15,5 | não verificado | não verificado |
| Gemini 4 Carbon (parcial) | 78/78 | 100,0% | 95,3–100,0 | mar/2026 | 10/11/2026 |
| Gemini 4 Hydrogen (parcial) | 86/87 | 98,9% | 93,8–99,8 | mar/2026 | 12/11/2026 |
| GPT-6 Sol (parcial) | 84/87 | 96,6% | 90,3–98,8 | abr/2026 | 22/09/2026 |

Quem fez a prova inteira vem primeiro. Os marcados como (parcial) responderam só parte das questões desta edição e ficam no fim: a taxa deles vale só para as questões respondidas.

## Todas as edições (13 edições, modelos com cobertura integral)

| Modelo | Fabricante | Pesos | Acertos | Acurácia | IC 95% | Sem letra |
|---|---|---|---:|---:|---:|---:|
| Claude Fable 5.2 | Anthropic | fechados | 1084/1116 | 97,1% | 96,0–98,0 | 0 |
| Claude Sonnet 5.5 | Anthropic | fechados | 1081/1116 | 96,9% | 95,7–97,7 | 0 |
| GPT-6.3 Astra | OpenAI | fechados | 1079/1116 | 96,7% | 95,5–97,6 | 0 |
| Claude Opus 5.5 | Anthropic | fechados | 1077/1116 | 96,5% | 95,3–97,4 | 0 |
| GPT-6 Astra | OpenAI | fechados | 1074/1116 | 96,2% | 95,0–97,2 | 0 |
| Claude Fable 5.1 | Anthropic | fechados | 1071/1116 | 96,0% | 94,6–97,0 | 0 |
| GPT-6 Luna | OpenAI | fechados | 1058/1116 | 94,8% | 93,3–96,0 | 0 |
| Gemma-4-31B-it (QAT 4 bits) | Google | abertos | 1048/1116 | 93,9% | 92,3–95,2 | 0 |
| Claude Haiku 5.5 | Anthropic | fechados | 998/1116 | 89,4% | 87,5–91,1 | 0 |
| Qwen3.5-4B | Qwen (Alibaba) | abertos | 940/1116 | 84,2% | 82,0–86,2 | 2 |
| gpt-oss-20b | OpenAI | abertos | 902/1116 | 80,8% | 78,4–83,0 | 6 |
| Meditron3-Qwen2.5-14B | EPFL LiGHT | abertos | 780/1116 | 69,9% | 67,1–72,5 | 3 |
| Meditron3-Qwen2.5-7B | EPFL LiGHT | abertos | 702/1116 | 62,9% | 60,0–65,7 | 38 |
| BioMistral-7B-DARE | BioMistral | abertos | 502/1116 | 45,0% | 42,1–47,9 | 0 |
| Tucano-2b4-Instruct | TucanoBR | abertos | 78/1116 | 7,0% | 5,6–8,6 | 786 |

"Sem letra" = respostas das quais não se extraiu uma alternativa; contam como erro.

### Acurácia por edição

| Modelo | 2015 | 2020 | 2021 | 2022/1 | 2022/2 | 2023/1 | 2023/2 | 2024/1 | 2024/2 | 2025/1 | 2025/2 | 2026/1 | 2026/2 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Claude Fable 5.2 | 97,8% | 94,4% | 97,5% | 98,8% | 97,3% | 98,9% | 91,2% | 98,9% | 93,3% | 97,8% | 98,8% | 98,9% | 98,9% |
| Claude Sonnet 5.5 | 94,6% | 93,3% | 97,5% | 96,3% | 98,6% | 97,7% | 93,8% | 98,9% | 94,4% | 97,8% | 100,0% | 98,9% | 97,7% |
| GPT-6.3 Astra | 97,8% | 93,3% | 96,2% | 93,9% | 98,6% | 96,6% | 93,8% | 98,9% | 93,3% | 97,8% | 98,8% | 98,9% | 98,9% |
| Claude Opus 5.5 | 96,7% | 92,1% | 97,5% | 95,1% | 98,6% | 96,6% | 92,5% | 97,8% | 95,6% | 97,8% | 97,6% | 97,8% | 98,9% |
| GPT-6 Astra | 93,5% | 93,3% | 94,9% | 95,1% | 98,6% | 96,6% | 91,2% | 98,9% | 93,3% | 97,8% | 100,0% | 98,9% | 98,9% |
| Claude Fable 5.1 | 93,5% | 93,3% | 96,2% | 92,7% | 97,3% | 96,6% | 92,5% | 97,8% | 95,6% | 97,8% | 100,0% | 96,7% | 97,7% |
| GPT-6 Luna | 94,6% | 89,9% | 94,9% | 95,1% | 95,9% | 94,3% | 90,0% | 96,7% | 93,3% | 95,5% | 96,4% | 98,9% | 96,6% |
| Gemma-4-31B-it (QAT 4 bits) | 91,3% | 91,0% | 93,7% | 90,2% | 94,6% | 96,6% | 91,2% | 94,4% | 93,3% | 95,5% | 96,4% | 95,7% | 96,6% |
| Claude Haiku 5.5 | 85,9% | 88,8% | 91,1% | 89,0% | 87,8% | 94,3% | 83,8% | 88,9% | 91,1% | 87,6% | 90,5% | 89,1% | 94,3% |
| Qwen3.5-4B | 87,0% | 78,7% | 81,0% | 73,2% | 87,8% | 86,2% | 83,8% | 84,4% | 85,6% | 86,5% | 84,5% | 87,0% | 88,6% |
| gpt-oss-20b | 84,8% | 76,4% | 81,0% | 74,4% | 90,5% | 87,4% | 75,0% | 81,1% | 85,6% | 78,7% | 81,0% | 81,5% | 73,9% |
| Meditron3-Qwen2.5-14B | 69,6% | 55,1% | 70,9% | 59,8% | 71,6% | 70,1% | 68,8% | 74,4% | 72,2% | 74,2% | 69,0% | 76,1% | 76,1% |
| Meditron3-Qwen2.5-7B | 69,6% | 53,9% | 59,5% | 54,9% | 75,7% | 69,0% | 62,5% | 58,9% | 67,8% | 60,7% | 57,1% | 70,7% | 58,0% |
| BioMistral-7B-DARE | 50,0% | 38,2% | 39,2% | 41,5% | 48,6% | 42,5% | 38,8% | 35,6% | 48,9% | 47,2% | 54,8% | 54,3% | 44,3% |
| Tucano-2b4-Instruct | 2,2% | 10,1% | 11,4% | 6,1% | 8,1% | 4,6% | 8,8% | 8,9% | 7,8% | 6,7% | 2,4% | 6,5% | 8,0% |

## Método

- **Dados:** 13 edições da prova objetiva do Revalida-INEP (2015 a 2026/2), 1310 questões. Ficam fora da pontuação 80 questões anuladas e 114 que dependem de figura: 1116 pontuadas. Gabarito definitivo oficial de cada edição.
- **Sem redistribuição:** enunciados e alternativas não estão no repositório nem no site; cada questão aponta para o PDF oficial do INEP.
- **Execução:** mesmo prompt e mesmo protocolo para todos. Modelos comerciais pelas ferramentas de linha de comando das assinaturas (Claude Code, Codex e Antigravity), com esforço *high*. Modelos abertos com vLLM no Google Colab, com a amostragem indicada pelo autor de cada modelo (arquivos do repositório do modelo) e semente fixa: até 512 tokens de resposta, ou 16.384 nos modelos de raciocínio.
- **Builds quantizados:** Gemma-4-31B-it (QAT 4 bits) rodou em versão quantizada de 4 bits (o campo de acesso no site diz quem fez o build). O resultado vale para esse build, não para o modelo em precisão cheia.
- **Pontuação:** a letra escolhida é extraída por código e comparada ao gabarito; o modelo não se corrige. Resposta sem letra conta como erro. Questão não executada, com falha da ferramenta ou marcada como contaminada pelo harness (uso de ferramenta externa, como busca na web, ou resposta em mais de uma mensagem do agente) fica fora do denominador. Intervalo de 95% de Wilson.
- **Ranking geral:** só modelos que completaram todas as edições. Os demais aparecem como cobertura parcial.
- **Qwen3.5-4B:** executado em dois notebooks (672 + 444 questões) com protocolo, amostragem e prompt idênticos; as duas partes foram unidas sem sobreposição.
- **Datas:** cortes de conhecimento e lançamentos vêm das páginas oficiais dos fabricantes; datas das provas, de editais e comunicados do INEP. A edição 2015 usa as datas prováveis do edital.

## Limitações

- Acerto em prova de múltipla escolha não mede competência clínica.
- Corte de conhecimento declarado não prova ausência de exposição. A edição 2026/1 (aplicada em 07/06/2026) cai no mesmo mês do corte declarado pela Anthropic; por isso só a 2026/2 é tratada como não vista por todos.
- Uma execução por modelo: a variação entre execuções não foi estimada.
- Os modelos comerciais rodaram pelas ferramentas de assinatura, cada uma com seu próprio prompt de sistema, e não pela API. O resultado vale para esse modo de uso.
- As questões ainda não foram classificadas por área. O intervalo de Wilson não corrige a dependência entre questões.

## Cobertura parcial

- **GPT-6 Sol**: 1112 de 1116 questões (execução encerrada: nas 4 restantes o modelo respondeu em mais de uma mensagem do agente em todas as tentativas (29 a 43 por questão), formato que o protocolo descarta); fora do ranking geral.
- **GPT-6.2 Astra**: 999 de 1116 questões (execução interrompida para preservar a cota semanal da assinatura; faltaram a edição 2015 e parte da 2020); fora do ranking geral.
- **GPT-6.2 Sol**: 179 de 1116 questões (execução interrompida por limite de cota da assinatura depois das edições 2026/2 e 2026/1); fora do ranking geral.
- **Gemini 4 Neon**: 1115 de 1116 questões (execução encerrada: na questão restante a resposta foi descartada porque o modelo usou busca na web); fora do ranking geral.
- **Gemini 4 Hydrogen**: 1112 de 1116 questões (execução encerrada: nas 4 restantes a resposta foi descartada porque o modelo usou busca na web); fora do ranking geral.
- **Gemini 4 Carbon**: 78 de 1116 questões (só a edição 2026/2 foi executada, e nela parte das respostas foi descartada por busca na web ou ficou sem resposta por limite de cota; as outras edições não foram executadas); fora do ranking geral.

## Autor

Harley J. G. Samegima — MÉDICO — CRM-SP 266.628

Não é dispositivo médico; não usar para decisão clínica. Código: MIT. Resultados: CC BY 4.0.
