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

Times de documentação técnica normalmente têm mais de um autor escrevendo
artigos de ajuda ao longo do tempo. Sem um padrão explícito, cada artigo
acaba com estrutura, tom e nível de detalhe diferentes — o que dificulta a
leitura do cliente, exige revisão editorial manual antes de publicar e gera
retrabalho de SEO (metadescrição, hierarquia de títulos) artigo por artigo.
Isso se agrava quando a central de ajuda cresce e precisa ser mantida por
tempo indeterminado por pessoas diferentes.

## Solução

Um prompt único que, a partir do conteúdo de uma tela do sistema, gera a
página de ajuda já na estrutura padrão — eliminando a etapa manual de
formatação/padronização e deixando o autor livre para focar no conteúdo
técnico em si:

- **Extração seletiva de contexto** — filtra ruído de navegação (menus,
  cabeçalhos, rodapés) e usa só os dados funcionais da tela.
- **Convenções fixas de formatação** — slug em `inline code` sob cada
  título, negrito para campos/botões, negrito+aspas para caminhos de
  navegação, passo a passo numerado com parêntese, avisos em blockquote.
- **Seções obrigatórias padronizadas** — título com slug, introdução,
  índice interno ("Esta página mostra:"), desenvolvimento por tópico,
  "Veja também" e metadescrição de 120–160 caracteres para SEO.

## Fluxo de geração

```mermaid
flowchart TD
    A["Fonte: print / HTML / texto copiado da tela do ERP"] --> B["Filtrar ruído de navegação
    (menus, cabeçalhos, rodapés)"]
    B --> C["Extrair dados funcionais
    (campos, botões, caminhos de navegação)"]
    C --> D["Estruturar seções obrigatórias
    (Título+slug, Introdução, Índice, Desenvolvimento)"]
    D --> E{"Há tópico ou artigo
    relacionado conhecido?"}
    E -->|Sim| F["Incluir seção 'Veja também'"]
    E -->|Não| G["Omitir 'Veja também'"]
    F --> H["Gerar metadescrição SEO
    (120-160 caracteres)"]
    G --> H
    H --> I["Página de ajuda publicada"]
```

## Exemplo

*(pendente — será adicionado um caso real de uso, sanitizado, do time de
documentação em que trabalho)*

## Estrutura

```
prompt/diretrizes-paginas-ajuda.md → prompt completo, sanitizado
```

## Resultado

- Padronização de estrutura, tom e formatação entre páginas de ajuda
  escritas por autores diferentes, sem depender de revisão manual artigo a
  artigo para aplicar o padrão.
- Metadescrição gerada por padrão, eliminando a etapa manual de SEO por
  artigo.
- Reduz a curva de entrada para novos autores no time de documentação —
  o padrão fica explícito no prompt, não depende de memória/costume.

## Stack

Prompt engineering · convenções de documentação técnica.

---
*Nenhuma informação real de clientes, empresa ou ambiente de produção está
presente neste repositório.*
