## Índice

1. [Introdução](#introdução)
2. [Acesso ao Sistema](#acesso-ao-sistema)
3. [Processamento de Documentos DOCX](#processamento-de-documentos-docx)
4. [Sistema de Referências Bibliográficas](#sistema-de-referências-bibliográficas)
5. [Gestão de Modelos de IA](#gestão-de-modelos-de-ia)
6. [Visualização de Resultados](#visualização-de-resultados)
7. [Monitoramento de Tarefas](#monitoramento-de-tarefas)
8. [Casos de Uso Práticos](#casos-de-uso-práticos)
9. [Perguntas Frequentes](#perguntas-frequentes)
10. [Solução de Problemas](#solução-de-problemas)

---

## Introdução

O MarkAPI agora possui funcionalidades que automatizam o processamento de documentos acadêmicos e científicos. O sistema pode:

- **Converter documentos Word** (.docx) em XML estruturado automaticamente
- **Extrair e organizar referências bibliográficas** de forma inteligente
- **Identificar metadados** como autores, títulos, datas e palavras-chave
- **Estruturar conteúdo** seguindo padrões científicos

**Tecnologias utilizadas:**
- **LLaMA**: Modelo de linguagem local para processamento de texto
- **Google Gemini**: IA em nuvem para análise avançada
- **Processamento automático**: Sem intervenção manual necessária

---

## Acesso ao Sistema

### 1. Como Acessar

1. Abra seu navegador
2. Acesse: `http://seu-servidor:8009/admin`
3. Faça login com suas credenciais
4. Procure pelas novas seções no menu lateral:
   - **Markup Docx** (processamento de documentos)
   - **Referência** (referências bibliográficas)  
   - **Llama models** (configuração de IA)
   - **MarkupXML** (resultados processados)

### 2. Permissões Necessárias

Certifique-se de que seu usuário tem permissões para:
- Criar e editar documentos
- Acessar funcionalidades de IA
- Visualizar resultados de processamento

---

## Processamento de Documentos DOCX

### O que faz?

Converte automaticamente documentos Word em formato XML estruturado, extraindo:
- Metadados do documento
- Estrutura hierárquica (títulos, seções)
- Referências bibliográficas
- Palavras-chave e resumos

### Como usar?

#### Passo 1: Upload do Documento

1. No menu lateral, clique em **"Markup Docx"**
2. Clique no botão **"Adicionar novo documento"**
3. Preencha os campos:
   - **Título**: Nome descritivo do seu documento
   - **Arquivo**: Selecione seu arquivo .docx
   - **Descrição** (opcional): Notas sobre o documento

#### Passo 2: Aguardar Processamento

1. Após o upload, o documento aparecerá com status **"PROCESSING"**
2. O processamento pode levar de **2 a 15 minutos** dependendo:
   - Tamanho do documento
   - Complexidade do conteúdo
   - Número de referências

#### Passo 3: Verificar Resultado

1. Quando concluído, o status mudará para **"PROCESSED"**
2. O XML resultante aparecerá na seção **"MarkupXML"**

### Tipos de Documento Suportados

**Funcionam bem:**
- Artigos científicos
- Dissertações e teses
- Relatórios técnicos
- Documentos acadêmicos estruturados

**Limitações:**
- Documentos com muitas imagens podem demorar mais
- Tabelas complexas podem precisar de revisão
- Documentos com formatação muito específica

---

## Sistema de Referências Bibliográficas

### O que faz?

Analisa automaticamente citações bibliográficas em texto livre e extrai informações estruturadas como:
- Nomes dos autores
- Título da publicação
- Revista ou editora
- Ano de publicação
- DOI, ISBN ou URLs
- Volume, número e páginas

### Como usar?

#### Passo 1: Adicionar Referência

1. No menu lateral, clique em **"Referência"**
2. Clique em **"Adicionar nova referência"**
3. No campo **"Citação Mista"**, cole sua referência. Por exemplo:

```
Silva, J., Santos, M. (2023). Inteligência artificial na medicina: 
uma revisão sistemática. Revista Brasileira de Medicina, 45(3), 
123-145. DOI: 10.1234/rbm.2023.45.3.123
```

#### Passo 2: Processamento Automático

1. Clique **"Salvar"**
2. O sistema mudará o status para **"CREATING"**
3. A IA processará a referência automaticamente
4. Quando concluído, o status mudará para **"READY"**

#### Passo 3: Verificar Dados Extraídos

1. Abra a referência processada
2. Na seção **"Cited Elements"** você verá:
   - Autores identificados
   - Título extraído
   - Dados da publicação
   - Metadados adicionais

### Formatos de Referência Suportados

#### Artigos de Revista
```
Sobrenome, N., Sobrenome2, N. (Ano). Título do artigo. 
Nome da Revista, volume(número), páginas. DOI: xxx
```

#### Livros
```
Sobrenome, N. (Ano). Título do livro. Editora, Cidade, páginas.
```

#### Capítulos de Livro
```
Sobrenome, N. (Ano). Título do capítulo. In: Editor, N. (Ed.), 
Título do livro (pp. XX-XX). Editora, Cidade.
```

#### Sites e URLs
```
Organização. (Ano). Título da página. Disponível em: URL. 
Acesso em: data.
```

---

## Gestão de Modelos de IA

### O que são?

Os modelos de IA são os "cérebros" que processam seus documentos. O sistema usa:
- **LLaMA**: Modelo local, mais privado
- **Google Gemini**: Modelo em nuvem, mais rápido

### Como configurar?

#### Verificar Modelos Disponíveis

1. Vá para **"Llama models"** no menu
2. Você verá os modelos configurados
3. Verifique se o status está **"Downloaded"** ou **"Ready"**

#### Configurar Chaves de API

1. Abra o modelo existente
2. Preencha o campo **"API KEY Gemini"** com sua chave do Google
3. Para obter a chave:
   - Acesse: https://makersuite.google.com/app/apikey
   - Crie uma conta Google (se não tiver)
   - Gere uma nova chave de API
   - Cole no campo correspondente

#### Status dos Modelos

- **"No model"**: Modelo não baixado
- **"Download error"**: Erro no download, contate administrador
- **"Downloaded"**: Pronto para uso
- **"Processing"**: Modelo sendo carregado

---

## Visualização de Resultados

### MarkupXML - Documentos Processados

1. Acesse **"MarkupXML"** no menu
2. Aqui você encontra todos os documentos processados
3. Cada entrada mostra:
   - **Título original**
   - **Data de processamento**
   - **Status** (processado, erro, etc.)
   - **Link para download** do XML

### Como interpretar o XML?

O XML gerado contém:

```xml
<article>
  <metadata>
    <title>Título extraído automaticamente</title>
    <authors>
      <author>Nome do Autor</author>
    </authors>
    <keywords>palavra-chave1, palavra-chave2</keywords>
  </metadata>
  
  <body>
    <section title="Introdução">
      <paragraph>Conteúdo da seção...</paragraph>
    </section>
  </body>
  
  <references>
    <reference id="1">
      <citation>Referência formatada</citation>
    </reference>
  </references>
</article>
```

### Download e Uso

1. Clique no documento desejado
2. Use o botão de **download** para salvar o XML
3. O arquivo pode ser usado em:
   - Sistemas de publicação
   - Bases de dados acadêmicas
   - Outros sistemas de gestão documental

---

## Monitoramento de Tarefas

### Flower - Monitor de Processamento

Para acompanhar o progresso das tarefas:

1. Acesse: `http://seu-servidor:5559`
2. Use as credenciais fornecidas pelo administrador
3. Você verá:
   - **Tasks**: Tarefas em execução
   - **Workers**: Processos ativos
   - **Status**: Sucesso, falha ou em andamento

### Interpretando o Status

**Na interface Tasks:**
- **SUCCESS**: Tarefa concluída com sucesso
- **FAILURE**: Erro no processamento
- **PENDING**: Aguardando execução
- **STARTED**: Em execução

**Tipos de tarefa:**
- `markup_doc.tasks.get_labels`: Extração de metadados
- `reference.tasks.process_citation`: Processamento de referências

---

## Casos de Uso Práticos

### Caso 1: Pesquisador Acadêmico

**Situação:** Você tem 50 artigos em Word que precisam ser convertidos para publicação

**Solução:**
1. Faça upload de cada documento via **"Markup Docx"**
2. Aguarde o processamento automático
3. Baixe os XMLs resultantes da seção **"MarkupXML"**
4. Use os XMLs em seu sistema de publicação

**Tempo estimado:** 2-5 minutos por documento

### Caso 2: Bibliotecário

**Situação:** Precisa catalogar referências bibliográficas de diversos formatos

**Solução:**
1. Cole cada referência no sistema **"Referência"**
2. O sistema extrai automaticamente autores, títulos, datas
3. Exporte os dados estruturados para seu catálogo
4. Revise e complemente se necessário

**Tempo estimado:** 30 segundos por referência

### Caso 3: Editor de Revista

**Situação:** Recebe submissões em Word e precisa padronizar formato

**Solução:**
1. Processe todas as submissões via **"Markup Docx"**
2. O sistema extrai metadados automaticamente
3. Use os XMLs para alimentar seu sistema editorial
4. Identifique problemas de formatação rapidamente

**Benefício:** Reduz tempo de edição em 70%

---

## Perguntas Frequentes

### Sobre Processamento de Documentos

**P: Quanto tempo demora para processar um documento?**
R: Entre 2 a 15 minutos, dependendo do tamanho e complexidade. Documentos de 10-20 páginas levam cerca de 5 minutos.

**P: Posso processar documentos em outros idiomas?**
R: Sim, o sistema suporta português, inglês, espanhol e outros idiomas principais.

**P: O que acontece se meu documento tem tabelas e imagens?**
R: Tabelas são preservadas na estrutura XML. Imagens são referenciadas mas não incluídas no XML final.

**P: Posso editar o resultado após o processamento?**
R: O XML pode ser baixado e editado externamente. Mudanças não refletem no sistema.

### Sobre Referências

**P: O sistema reconhece todos os formatos de citação?**
R: Reconhece os formatos mais comuns (ABNT, APA, MLA). Formatos muito específicos podem precisar de ajuste manual.

**P: Posso corrigir erros na extração?**
R: Sim, você pode editar os campos extraídos manualmente após o processamento automático.

**P: Como funciona com referências incompletas?**
R: O sistema extrai o que consegue identificar e marca campos em branco para preenchimento manual.

### Sobre Segurança

**P: Meus documentos ficam seguros?**
R: Sim, o processamento é feito localmente no servidor. Apenas metadados podem ser enviados para APIs externas se configurado.

**P: Outras pessoas podem ver meus documentos?**
R: Não, cada usuário vê apenas seus próprios documentos, respeitando as permissões do sistema.

---

## Solução de Problemas

### Problema: Documento fica "processando" indefinidamente

**Possíveis causas:**
- Documento muito grande (>50MB)
- Formato não suportado
- Erro nos modelos de IA

**Soluções:**
1. Verifique o tamanho do arquivo
2. Certifique-se que é um .docx válido
3. Contate o administrador se persistir

### Problema: Referência não é processada corretamente

**Possíveis causas:**
- Formato de citação muito diferente do padrão
- Caracteres especiais problemáticos
- Referência incompleta

**Soluções:**
1. Tente reformatar a referência seguindo os exemplos
2. Remova caracteres especiais
3. Complete informações em branco manualmente

### Problema: Não consigo acessar o Flower

**Possíveis causas:**
- Credenciais incorretas
- Serviço não iniciado
- Problema de rede

**Soluções:**
1. Verifique as credenciais com o administrador
2. Confirme a URL: `http://servidor:5559`
3. Contate suporte técnico

### Problema: Qualidade do XML não está boa

**Possíveis causas:**
- Documento original mal formatado
- Muitos elementos visuais
- Estrutura irregular

**Soluções:**
1. Revise a formatação do documento original
2. Use estilos de título consistentes
3. Simplifique tabelas complexas antes do upload

---

## Histórico de Versões

| Versão | Data | Mudanças |
|--------|------|----------|
| 2.0 | Out/2025 | Adição de funcionalidades de IA completas |
| 1.5 | Set/2025 | Processamento básico de documentos |
| 1.0 | Ago/2025 | Versão inicial do sistema |

---

**Última atualização:** Outubro 2025  
**Licença:** MIT