# MarkAPI

O **MarkAPI** é um sistema de conversão bidirecional de documentos científicos. O sistema transforma arquivos XML no formato SciELO em documentos PDF e DOCX utilizando o módulo de geração da biblioteca packtools, com suporte completo a metadados de autores, informações do periódico e conteúdo do artigo, incluindo tabelas e figuras. Na direção inversa, o sistema converte documentos DOCX em XML estruturado, extraindo referências bibliográficas, identificando metadados e organizando o conteúdo conforme padrões científicos. O processamento utiliza os modelos LLaMA e Google Gemini, executando as conversões de forma automática.

## Funcionalidades Principais

- **Conversão XML → PDF/DOCX**: Transformação automática de artigos científicos em formatos de publicação
- **Validação Técnica**: Verificação da conformidade do XML com padrões estabelecidos
- **Relatórios Detalhados**: Geração de arquivos de diagnóstico para identificação e correção de problemas no XML
- **Arquivo Intermediário**: Produção de arquivo DOCX editável para ajustes manuais
- **Conversão DOCX → XML**: Marcação automática de documentos DOCX
- **Referências → XML**: Marcação automática de referências textuais

## Guias e Tutoriais

### Configuração
- [**Instalação e Configuração**](link-instalacao) - Como instalar e configurar o ambiente MarkAPI

### Conversão
- [**Converter XML para PDF**](https://github.com/scieloorg/markapi/wiki/Converter-XML-para-PDF)
- [**Converter DOCX para XML**](https://github.com/scieloorg/markapi/wiki/Converter-DOCX-para-XML) 
- [**Marcação de referências**](https://github.com/scieloorg/markapi/wiki/Marca%C3%A7%C3%A3o-de-refer%C3%AAncias)

### Validação e Relatórios  
- [**Interpretar Relatórios de Validação**](https://github.com/scieloorg/markapi/wiki/Valida%C3%A7%C3%A3o-de-Conte%C3%BAdo-e-Registro-de-Exce%C3%A7%C3%B5es) - Como usar os arquivos de exceções e validação para corrigir problemas

