# SciELO XML Tools

O **SciELO XML Tools** é um sistema de gestão e processamento de documentos científicos, desenvolvido para a plataforma SciELO, que automatiza o processamento e validação de artigos acadêmicos em formato XML seguindo o padrão JATS/SciELO PS.

**Público-alvo**: Editores científicos, equipes editoriais e profissionais de publicação acadêmica.

## Processamentos Automatizados

O sistema realiza três tipos de processamento:

1. **DOCX → XML**: Converte manuscritos Word em versão preliminar de XML estruturado
2. **Referências → XML**: Extrai e marca referências bibliográficas em versão preliminar de XML estruturado
3. **XML → PDF**: Converte XML em versão preliminar de PDF

## Funcionalidades Complementares

- **Validação Técnica**: Verifica conformidade do XML com padrões JATS/SciELO PS
- **Relatórios de Diagnóstico**: Identifica e documenta problemas no XML para correção
- **Arquivo Intermediário**: Gera DOCX editável para ajustes manuais antes do processamento final

## Guias e Tutoriais

- [**Instalação e Configuração**](https://github.com/scieloorg/markapi/wiki/Guia-de-Instala%C3%A7%C3%A3o-do-MarkAPI) - Preparação do ambiente de trabalho
- [**Processamento DOCX → XML**](https://github.com/scieloorg/markapi/wiki/Converter-DOCX-para-XML) - Transformação de documentos Word em XML estruturado
- [**Marcação de Referências**](https://github.com/scieloorg/markapi/wiki/Marca%C3%A7%C3%A3o-de-refer%C3%AAncias) - Processamento automático de referências bibliográficas
- [**Geração XML → PDF**](https://github.com/scieloorg/markapi/wiki/Converter-XML-para-PDF) - Criação da versão final para publicação
- [**Relatórios de Validação**](https://github.com/scieloorg/markapi/wiki/Valida%C3%A7%C3%A3o-de-Conte%C3%BAdo-e-Registro-de-Exce%C3%A7%C3%B5es) - Interpretação e correção de problemas no XML

## Fluxograma do Processo
```mermaid
graph LR
    A[DOC]
    C[REF]
    B[PRC]
    D[XML]
    E{VLD}
    F[CRR]
    G[PDF]
    
    A --> B
    C --> B
    B --> D
    D --> E
    E -->|S| G
    E -->|N| F
    F --> D
```

**Legenda:**
- **DOC**: Manuscrito original no formato DOCX
- **REF**: Referências bibliográficas extraídas do manuscrito (texto)
- **PRC**: Conversão automatizada de DOCX e referências em XML estruturado preliminar
- **XML**: Documento XML estruturado preliminar seguindo padrões JATS/SciELO PS
- **VLD**: Validação técnica de conformidade com padrões JATS/SciELO PS
- **CRR**: Processo de correção e refinamento manual do XML com base nos diagnósticos de validação
- **PDF**: Documento PDF preliminar gerado a partir do XML para revisão e aprovação
