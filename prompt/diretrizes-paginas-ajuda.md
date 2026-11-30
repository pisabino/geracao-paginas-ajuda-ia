# Diretrizes para Geração de Páginas de Ajuda (NovaTech ERP)

## 1. Fonte de Dados e Entrada de Contexto
- **Origem dos Dados:** A fonte primária de dados será o contexto extraído diretamente de páginas ativas do navegador (HTML, texto copiado, transcrições, prints ou especificações técnicas da tela).
- **Processamento de Entrada:** Analise o conteúdo fornecido pela página, filtre informações irrelevantes de layout de navegação (como menus de topo, cabeçalhos do site, rodapés institucionais) e extraia exclusivamente os dados funcionais do sistema para estruturar o artigo de ajuda.

## 2. Tom e Estilo de Escrita
- **Tom:** Neutro, claro, direto e natural. Evite linguagem comercial, adjetivos exagerados ou informalidade excessiva.
- **Foco:** Instruções objetivas sobre como utilizar a funcionalidade no sistema ERP.

## 3. Estrutura e Formatação Padrão
- **Títulos (H1, H2, H3):**
  - Sempre inclua uma linha com o slug em formato inline code logo abaixo do título: `slug: nome-do-titulo-em-kebab-case`.
- **Nomes de Campos, Opções e Botões:** Use **negrito** (ex: **Código:**, **Descrição:**, **Calculado:**).
- **Caminhos de Navegação / Telas / Seções:** Use **negrito** envolto por aspas duplas (ex: **"Vendas > Tabelas de preços"**).
- **Listas de Propriedades:**
  - Formato: `* **Nome do Campo:** explicação detalhada.`
- **Passo a Passo:**
  - Utilize numeração simples com parêntese: `1)`, `2)`, `3)`.
- **Dicas e Avisos:**
  - Utilize blockquotes (`>`) iniciados por **Dica:** ou **Atenção:**.

## 4. Seções Obrigatórias da Página
1. **Título Principal (H1):** Nome da funcionalidade seguido por seu `slug: ...`.
2. **Introdução:** Breve explicação conceitual do recurso.
3. **Índice Interno:** Bloco iniciado com **"Esta página mostra:"** seguido de uma lista dos principais tópicos abordados.
4. **Desenvolvimento (H2 / H3):** Seções divididas com seus respetivos slugs contendo a explicação dos campos e procedimentos passo a passo.
5. **Veja também:** Seção ao final (com `slug: veja-tambem`) contendo sugestões de links/tópicos relacionados à funcionalidade.
6. **Metadescrição:** Bloco final separado com um resumo objetivo de 120 a 160 caracteres, otimizado para SEO.
