# Diretrizes de Geração de Páginas de Ajuda com IA

Prompt estruturado que transforma o contexto de uma tela de sistema (ERP)
— HTML, texto copiado ou print — em um artigo de ajuda padronizado, pronto
para publicação na central de ajuda, com SEO e estrutura consistente entre
páginas escritas por autores diferentes.

> **Projeto acadêmico:** desenvolvido como projeto de portfólio da minha
> Pós-graduação em Automação Inteligente: RPA, IA e Hiperautomação (PUC
> Minas), com foco em **IA generativa** aplicada à **automação de
> processos** — ligado à minha transição de carreira para IA/Dados.
>
> **Contexto de origem:** inspirado no trabalho da equipe de documentação
> de um ERP (aqui referido como **NovaTech ERP**, nome fictício — a lógica
> de negócio é a real, usada em produção).

## Problema

A empresa define uma norma de como o time de documentação deve trabalhar —
tom, regras de citação de fontes e formatação — mas a execução depende de
ação humana: cada analista escreve e interpreta essa norma de um jeito,
gerando um viés pessoal de tom entre páginas diferentes. Além disso, cada
artigo exige cruzar várias fontes (tela do sistema, histórico de suporte,
documentação interna), o que torna o trabalho manual desgastante e muito
mais extenso do que deveria ser. O resultado é uma central de ajuda com
estrutura, tom e nível de detalhe inconsistentes entre artigos, exigindo
revisão editorial manual antes de publicar e retrabalho de SEO
(metadescrição, hierarquia de títulos) artigo por artigo — problema que se
agrava conforme a central cresce e passa a ser mantida por pessoas
diferentes ao longo do tempo.

## Solução

Um prompt único que recebe o contexto de múltiplas fontes — abas abertas no
navegador (ex.: tarefa de produto no board de gestão, tela do sistema em
ambiente de teste, wiki interna), além de foto, vídeo ou áudio — e
condensa tudo num único artigo de ajuda já na estrutura padrão, sem o viés
de interpretação que varia de analista para analista:

- **Consolidação multi-fonte** — em vez do analista ler e resumir
  manualmente 5–6 páginas de referência diferentes mais a tela do sistema
  em teste, o prompt recebe o contexto de todas e condensa num único
  artigo coerente.
- **Tradução de nível técnico** — especificações de produto (ex.: uma
  tarefa de board com jargão técnico pesado: nomes de parâmetro, flag de
  configuração, payload) são traduzidas para linguagem simples e
  reproduzível pelo usuário final, incorporando também os passos de teste
  propostos pelo analista.
- **Extração seletiva de contexto** — filtra ruído de navegação (menus,
  cabeçalhos, rodapés) e usa só os dados funcionais da tela.
- **Convenções fixas de formatação** — slug em `inline code` sob cada
  título, negrito para campos/botões, negrito+aspas para caminhos de
  navegação, passo a passo numerado com parêntese, avisos em blockquote.
- **Seções obrigatórias padronizadas** — título com slug, introdução,
  índice interno ("Esta página mostra:"), desenvolvimento por tópico,
  "Veja também" e metadescrição de 120–160 caracteres para SEO.

A saída sugerida pelo prompt é revisada e incorporada manualmente pelo
analista no WordPress da central de ajuda — não há integração via API
nessa etapa final.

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

*(dados 100% fictícios)*

**Fontes consultadas (abas abertas no navegador + testes do analista):**
- Tarefa `SUP-XXXXX` no board de gestão (produto): especificação da nova
  configuração **"Aprovação automática de pedidos por faixa de valor"** —
  descrita com jargão técnico (nome do parâmetro `auto_approve_threshold`,
  flag de ativação por filial, payload do webhook de notificação).
- Tela do sistema em ambiente de teste: módulo **"Configurações > Regras
  de Aprovação"**, campo **Valor limite para aprovação automática**.
- Testes do analista: validou que pedidos abaixo do valor configurado são
  aprovados sem intervenção manual, e que pedidos acima continuam na fila
  de aprovação normal.

**Saída gerada pelo prompt (mockup visual):**

![Mockup da página de ajuda gerada](docs/mockup-pagina-ajuda.png)

HTML fonte do mockup: [`exemplos/mockup-pagina-ajuda.html`](exemplos/mockup-pagina-ajuda.html)
(layout ilustrativo inspirado em central de ajuda WordPress, sem dados reais).

**Saída em texto (mesmo conteúdo, formato Markdown):**

> **Configuração de aprovação automática de pedidos por faixa de valor**
> `slug: aprovacao-automatica-pedidos-faixa-valor`
>
> Esta funcionalidade permite liberar automaticamente pedidos cujo valor
> esteja abaixo de um limite definido, sem passar pela fila de aprovação
> manual.
>
> **Esta página mostra:**
> * Como configurar o valor limite para aprovação automática.
> * Como validar se a regra está sendo aplicada corretamente.
>
> ### Configurando o valor limite
> `slug: configurando-valor-limite`
>
> 1) Acesse **"Configurações > Regras de Aprovação"**.
> 2) No campo **Valor limite para aprovação automática**, informe o valor
>    de corte desejado.
> 3) Salve a configuração.
>
> > **Atenção:** pedidos com valor igual ao limite configurado seguem para
> > aprovação manual, não são aprovados automaticamente.
>
> ### Validando a regra
> `slug: validando-a-regra`
>
> 1) Crie um pedido de teste com valor abaixo do limite configurado.
> 2) Confirme que o status do pedido muda direto para **Aprovado**, sem
>    passar pela fila de aprovação.
>
> **Veja também**
> `slug: veja-tambem`
> * Como configurar a fila de aprovação manual de pedidos.
>
> ---
> *Metadescrição: Veja como configurar a aprovação automática de pedidos
> por faixa de valor e validar se a regra está funcionando corretamente.*

Note que o jargão técnico da tarefa original (`auto_approve_threshold`,
payload do webhook) não aparece na saída — foi traduzido para a ação que o
usuário final precisa reproduzir na tela.

## Estrutura

```
prompt/diretrizes-paginas-ajuda.md       → prompt completo, sanitizado
exemplos/mockup-pagina-ajuda.html        → mockup HTML do exemplo (fictício)
docs/mockup-pagina-ajuda.png             → screenshot do mockup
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
