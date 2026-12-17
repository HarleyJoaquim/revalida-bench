# Revalida-Bench

Avaliação de modelos de linguagem nas provas objetivas do Revalida (INEP), de 2015 a 2026/2.

**Site:** https://harleyjoaquim.github.io/revalida-bench/ (português e inglês)

## Resultado principal

- Na edição 2026/2 do Revalida (prova objetiva aplicada em 13/09/2026, gabarito definitivo em 04/12/2026), os 11 modelos comerciais que fizeram a prova inteira acertaram entre **94,3% e 98,9%** das 88 questões pontuadas.
- A prova é posterior ao corte de conhecimento declarado por todos os fabricantes avaliados (o mais recente: jun/2026).

Tabelas completas, método e limitações: [RESULTADOS.md](RESULTADOS.md).

## O que há neste repositório

- [`docs/index.html`](docs/index.html): o site, em um arquivo só, sem dependência externa.
- [`docs/results.json`](docs/results.json): os dados do site. Para cada questão, o gabarito oficial e a letra extraída da resposta de cada modelo. Sem enunciados.
- [`RESULTADOS.md`](RESULTADOS.md): o mesmo conteúdo em tabelas, gerado do mesmo arquivo de dados.

## O que não há

- Enunciados e alternativas das provas. Cada edição em `results.json` aponta para o PDF oficial do INEP.
- O código do benchmark, que ainda não foi publicado.

## Avisos

- Não é dispositivo médico; não usar para decisão clínica.
- Acerto em prova de múltipla escolha não mede competência clínica.

## Licença

Resultados: CC BY 4.0. Código do site: MIT.

## Autor

Harley J. G. Samegima — MÉDICO — CRM-SP 266.628

---

**English.** Language-model evaluation on the multiple-choice exams of Revalida, the Brazilian national exam for revalidating foreign medical degrees (INEP), from 2015 to 2026/2. The site has an English version. This repository holds the static site and its data: the official answer key by question number and the letter extracted from each model's answer, with no question text. The benchmark code has not been published yet. Not a medical device; multiple-choice accuracy does not measure clinical competence.
