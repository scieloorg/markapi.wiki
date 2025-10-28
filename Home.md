# SciELO XML Tools

O **SciELO XML Tools** é um sistema de gestão e processamento de documentos científicos, desenvolvido para a plataforma SciELO, que automatiza o processamento e validação de artigos acadêmicos em formato XML seguindo o padrão JATS/SciELO PS.

**Público-alvo**: Editores científicos, equipes editoriais e profissionais de publicação acadêmica.

## Processamentos Automatizados

O sistema realiza três tipos de processamento:

1. **DOCX → XML**: Transforma manuscritos Word em XML estruturado
2. **Referências → XML**: Extrai e marca referências bibliográficas em XML
3. **XML → PDF**: Gera versão final para publicação

## Funcionalidades Complementares

- **Validação Técnica**: Verifica conformidade do XML com padrões JATS/SciELO PS
- **Relatórios de Diagnóstico**: Identifica e documenta problemas no XML para correção
- **Arquivo Intermediário**: Gera DOCX editável para ajustes manuais antes do processamento final

## Guias e Tutoriais

- [**Instalação e Configuração**](https://github.com/scieloorg/markapi/wiki/Instalacao) - Preparação do ambiente de trabalho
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
- **DOC**: DOCX (documento Word original)
- **REF**: Referências bibliográficas
- **PRC**: Processamento automatizado
- **XML**: XML estruturado (formato intermediário)
- **VLD**: Validação de conformidade
- **CRR**: Correção e ajustes
- **PDF**: PDF final publicável