
## O que é SciELO Template DOCX

O **research_article_template.docx** é o template oficial de artigo de pesquisa para a **versão atual** do MarkAPI (SciELO Tools). Foi construído a partir das regras de extração e rotulagem implementadas no código desta versão e serve como manuscrito de referência para autores, editores e equipes de desenvolvimento.

**Garantia de marcação:** todos os elementos presentes neste template — metadados iniciais, resumo, palavras-chave, datas editoriais, seções e subseções do corpo, e as **15 referências** da bibliografia — são reconhecidos pelo pipeline DOCX → XML SPS/JATS. 

> **Nota:** metadados de **periódico** (ISSN, volume, fascículo, licença, sigla) não vêm no DOCX; preencha-os no Wagtail ao carregar o ficheiro. A marcação de autores, afiliações e referências usa LLM (Gemini ou Llama), conforme configuração em **Model AI**.

---

## Download do template

| Artefacto | Link |
|-----------|------|
| **Template DOCX** (upload no Wagtail) | [research_article_template.docx](https://github.com/scieloorg/markapi/blob/main/fixtures/research-article/research_article_template.docx) |
| Download directo (raw) | [research_article_template.docx — raw](https://github.com/scieloorg/markapi/raw/main/fixtures/research-article/research_article_template.docx) |

Caminho no repositório:

```
fixtures/research-article/research_article_template.docx
```

---

## Conteúdo marcado no template

O ficheiro inclui, nesta ordem, os blocos abaixo. Cada um corresponde a etiquetas ou tipos tratados por `markuplib/function_docx.py` e `markup_doc/tasks.py`:

| Bloco | Exemplos no template |
|-------|----------------------|
| Identificação | DOI, categoria (*Artigo original*), título |
| Autoria | 2 autores com ORCID e marcadores de afiliação (¹, ²) |
| Afiliações | 2 instituições |
| Histórico | Recebido em / Aprovado em |
| Resumo | Rótulo *Resumo* + texto estruturado |
| Palavras-chave | Linha `Palavras-chave:` |
| **INTRODUÇÃO** | 6 parágrafos + subseção *Contexto do SciELO Tools* |
| **METODOLOGIA** | 5 parágrafos + 2 subseções |
| **RESULTADOS** | 5 parágrafos |
| **CONSIDERAÇÕES FINAIS** | 4 parágrafos |
| **REFERÊNCIAS** | 15 entradas (periódico, livro, tese, dissertação, capítulo, anais, página web, software, dataset) |

O parágrafo **INTRODUÇÃO** (16 pt, negrito) delimita o *first_block* enviado ao LLM. O parágrafo **REFERÊNCIAS** abre o *back matter*.

---

## Passo a passo utilizando o SciELO Tools

1. Descarregue o [template DOCX](https://github.com/scieloorg/markapi/raw/main/fixtures/research-article/research_article_template.docx).
2. No Wagtail: **Marcação editorial → Carregar DOCX** — envie o ficheiro (o campo *Document Title* pode ficar vazio).
3. Preencha metadados do periódico (ISSN, volume, licença, idioma `pt`).
4. Execute a marcação e revise os blocos *front*, *body* e *back*.
5. Compare o XML gerado com [research_article_template.xml](https://github.com/scieloorg/markapi/blob/main/fixtures/research-article/research_article_template.xml) e valide o pacote SPS com **packtools**.



---

