# Diretrizes de Geração de Páginas de Ajuda com IA

Prompt estruturado que transforma o contexto de uma tela de sistema (ERP)
— HTML, texto copiado ou print — em um artigo de ajuda padronizado, pronto
para publicação na central de ajuda, com SEO e estrutura consistente entre
páginas escritas por autores diferentes.

> **Contexto:** desenvolvido para a equipe de documentação de um ERP (aqui
> referido como **NovaTech ERP**, nome fictício — a lógica de negócio é a
> real, usada em produção). Projeto de portfólio da minha Pós-graduação em
> Automação Inteligente: RPA, IA e Hiperautomação (PUC Minas), ligado à
> minha transição de carreira para IA/Dados.

## Problema

Artigos de ajuda escritos manualmente por analistas diferentes saíam com
estrutura, tom e nível de detalhe inconsistentes — dificultando a leitura
do cliente e a manutenção/SEO da central de ajuda ao longo do tempo.

## Solução

Um prompt único que, a partir do conteúdo de uma tela do sistema, gera a
página de ajuda já na estrutura padrão:

- **Extração seletiva de contexto** — filtra ruído de navegação (menus,
  cabeçalhos, rodapés) e usa só os dados funcionais da tela.
- **Convenções fixas de formatação** — slug em `inline code` sob cada
  título, negrito para campos/botões, negrito+aspas para caminhos de
  navegação, passo a passo numerado com parêntese, avisos em blockquote.
- **Seções obrigatórias padronizadas** — título com slug, introdução,
  índice interno ("Esta página mostra:"), desenvolvimento por tópico,
  "Veja também" e metadescrição de 120–160 caracteres para SEO.

## Estrutura

```
prompt/diretrizes-paginas-ajuda.md → prompt completo, sanitizado
```

## Resultado

- Padronização de estrutura, tom e formatação entre páginas de ajuda
  escritas por autores diferentes.
- Metadescrição gerada por padrão, reduzindo retrabalho de SEO manual.

## Stack

Prompt engineering · convenções de documentação técnica.

---
*Nenhuma informação real de clientes, empresa ou ambiente de produção está
presente neste repositório.*
