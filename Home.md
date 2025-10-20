# MarkAPI

O **MarkAPI** é um sistema de conversão de documentos científicos que transforma arquivos XML no formato SciELO em documentos PDF e DOCX. Utilizando o módulo de geração da biblioteca **packtools**, o sistema oferece suporte completo a metadados de autores, informações do periódico e todo o conteúdo do artigo, incluindo tabelas e figuras.

## Funcionalidades Principais

- **Conversão XML → PDF/DOCX**: Transformação automática de artigos científicos em formatos de publicação
- **Validação Técnica**: Verificação da conformidade do XML com padrões estabelecidos
- **Relatórios Detalhados**: Geração de arquivos de diagnóstico para identificação e correção de problemas no XML
- **Arquivo Intermediário**: Produção de arquivo DOCX editável para ajustes manuais

## Como Funciona

O processo de conversão gera pelo menos **quatro arquivos**:
- **2 arquivos de validação**: Identificação de erros e conformidade técnica
- **2 arquivos de conversão**: Documento DOCX intermediário e PDF final

A validação técnica analisa aspectos como conformidade de valores, presença de elementos obrigatórios, estrutura correta do XML e outros critérios necessários para uma conversão adequada.

## Guias e Tutoriais

### Configuração
- [**Instalação e Configuração**](link-instalacao) - Como instalar e configurar o ambiente MarkAPI

### Conversão
- [**Converter XML para PDF**](https://github.com/scieloorg/markapi/wiki/Converter-XML-para-PDF) - Passo a passo completo do processo de conversão

### Validação e Relatórios  
- [**Interpretar Relatórios de Validação**](https://github.com/scieloorg/markapi/wiki/Valida%C3%A7%C3%A3o-de-Conte%C3%BAdo-e-Registro-de-Exce%C3%A7%C3%B5es) - Como usar os arquivos de exceções e validação para corrigir problemas
