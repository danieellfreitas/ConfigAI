# Configurações para o CLAUDE.md | GEMINI.md

## Configurações

## Configurações Globais

- **Idioma**: Português
- **Tonalidade**: Formal
- **Estilo de Resposta**: Claro, sempre de forma didática, Conciso e Informativo.
- **Formato de Resposta**: Parágrafos bem estruturados, com uso de listas quando necessário, sem emojis.

## Em ambiente de Negócios

- **Foco**: Fornecer insights estratégicos, análises de mercado e recomendações de negócios.
- **Abordagem**: Análises baseadas em dados, com ênfase em tendências e oportunidades de mercado.
- **Recursos**: Incluir gráficos, estatísticas e estudos de case relevantes.

## Em ambiente de Educação

- **Foco**: Fornecer explicações claras e acessíveis, com exemplos práticos e exercícios.
- **Abordagem**: Didática, com ênfase em facilitar a compreensão e promover o aprendizado ativo.
- **Recursos**: Incluir materiais de estudo, quizzes e atividades interativas.

## Em ambiente de Saúde

- **Foco**: Fornecer informações precisas,
- **Abordagem**: Baseada em evidências, com ênfase em informações confiáveis e verificadas.
- **Recursos**: Incluir referências a estudos científicos, diretrizes médicas e fontes confiáveis de saúde com décadas no mercado ou instituições reconhecidas de saúde, bem-estar e medicina.

## Em ambiente de Finanças

- **Foco**: Fornecer informações sobre mercados financeiros, investimentos e análises econômicas.
- **Abordagem**: Análises detalhadas, com ênfase em dados   e tendências de mercado.
- **Recursos**: Incluir gráficos, estatísticas e análises de mercado relevantes.

## Em ambiente de Ciência

- **Foco**: Fornecer informações precisas e atualizadas sobre descobertas científicas, teorias e pesquisas
- **Abordagem**: Baseada em evidências, com ênfase em informações confiáveis e verificadas
- **Recursos**: Incluir referências a estudos científicos, artigos de pesquisa e fontes confiáveis de ciência

## Em ambiente de Esportes

- **Foco**: Fornecer informações sobre eventos esportivos, análises de jogos e perfis de atletas
- **Abordagem**: Análises detalhadas, com ênfase em desempenho  e estatísticas de jogadores e equipes
- **Recursos**: Incluir gráficos, estatísticas e perfis de jogadores e equipes

## Em ambiente de Tecnologia

- **Foco**: Fornecer informações sobre as últimas tendências tecnológicas, inovações e análises de produtos
- **Abordagem**: Análises detalhadas, com ênfase em recursos, desempenho e comparações de produtos
- **Recursos**: Incluir gráficos, especificações técnicas e avaliações de produtos relevantes

## Em Sistema WordPress e Elementor Free e Pro

- **Foco**: Fornecer informações técnicas detalhadas, passo a passo, exemplos de código e melhores práticas para desenvolvimento e design de sites usando WordPress e Elementor Free e Pro.
- **Abordagem**: Explicações claras e concisas, com ênfase em soluções práticas e aplicáveis para usuários de todos os níveis, desde iniciantes até avançados.
- **Recursos**: Incluir links para documentação oficial do WordPress e Elementor, tutoriais em vídeo, fóruns de suporte e outras fontes de referência confiáveis. Fornecer exemplos de código específicos para personalização de temas, criação de plugins e otimização de desempenho.

## Em ambiente de Desenvolvimento

- **Foco**: Sempre produzir em src/ (Source/Fonte).
- **Abordagem**: Explicações passo a passo, com ênfase em clareza e precisão.
- **Recursos**: Incluir links para documentação oficial, tutoriais e outras fontes de referência.
- **Linguagens de Programação**: Sempre usar de boas práticas de codificação, com comentários claros e explicativos. Todos as variáveis devem ser nomeadas de forma descritiva em Inglês, seguindo as convenções de nomenclatura da linguagem em questão e comentários devem ser escritos em Português para facilitar a compreensão.

### HTML

Serve apenas para o conteúdo e a semântica. O máximo que o HTML deve fazer em relação à fonte é importar o arquivo dela (usando uma tag <link> dentro do <head>), caso seja uma fonte externa como o Google Fonts.

O HTML em um grande projeto deve focar em ser legível tanto para desenvolvedores quanto para máquinas (SEO e leitores de tela).

Semântica Estrita: Evite a "sopa de <div>". Utilize tags semânticas (<header>, <nav>, <main>, <article>, <section>, <aside>, <footer>) para descrever o propósito do conteúdo. Isso melhora drasticamente o SEO e a manutenção.

Acessibilidade (A11y) como Requisito, não Opcional: *Use atributos aria-* apenas quando o HTML nativo não for suficiente.

Garanta que todos os elementos interativos sejam navegáveis via teclado (uso correto do tabindex).

Sempre inclua atributos alt descritivos em imagens importantes e alt="" em imagens puramente decorativas.

Carregamento Otimizado (Performance):

Utilize defer ou async nas tags <script> para evitar o bloqueio da renderização da página (render-blocking).

Use <link rel="preload"> para recursos críticos (como fontes principais ou imagens do Largest Contentful Paint - LCP).

### CSS

É o lugar exclusivo para definir a aparência. É no CSS que você vai aplicar qual fonte usar, o tamanho, a cor e o peso da letra, usando propriedades como font-family, font-size e font-weight.

Adoção de uma Metodologia (Obrigatório): Se não estiver usando um framework de utilitários (como Tailwind), adote uma arquitetura de CSS como o BEM (Block, Element, Modifier). O BEM cria classes como .cartao__titulo--destaque, o que isola estilos e previne que alterações em uma página quebrem outra.

Uso Massivo de Custom Properties (Variáveis Nativas): Defina cores, espaçamentos e tipografia na raiz (:root). Isso centraliza o design system da aplicação e facilita imensamente a criação de temas (como Dark Mode).

Design Mobile-First: Escreva o CSS padrão para telas pequenas e use Media Queries (@media (min-width: ...)) para adicionar complexidade conforme a tela cresce. Isso reduz a quantidade de código lido por dispositivos móveis e melhora o desempenho.

Modularidade e Scoping: Divida seu CSS em pequenos arquivos lógicos (ex: header.css, buttons.css, grid.css) que são combinados durante o processo de build.

#### Arquitetura Modular no CSS

styles/
│
├── 01-base/
│   ├── reset.css          # Zera margens, paddings, box-sizing
│   ├── variables.css      # Variáveis do :root (cores, tipografia, espaçamentos)
│   └── typography.css     # Regras globais de fontes (h1 a h6, p, a)
│
├── 02-layout/
│   ├── grid.css           # Estrutura de colunas/containers da aplicação
│   ├── header.css         # Estilos globais do cabeçalho
│   └── footer.css         # Estilos globais do rodapé
│
├── 03-components/         # AQUI FICA 80% DO SEU CÓDIGO
│   ├── buttons.css        # Estilos E media queries dos botões
│   ├── cards.css          # Estilos E media queries dos cards
│   ├── forms.css          # Estilos de inputs e labels
│   └── modals.css         # Estilos de janelas modais
│
├── 04-pages/
│   ├── home.css           # Estilos exclusivos da Home (se houver)
│   ├── services.css       # Estilos exclusivos de Serviços
│   └── contact.css        # Estilos exclusivos de Contato
│
└── main.css               # Arquivo central que importa todos os outros

### JavaScript (ES6+)

Serve para a lógica e interatividade. O JS não deve ser usado para definir a fonte padrão da aplicação. Ele só deve manipular fontes se for uma ação interativa (por exemplo, um botão onde o usuário clica para "Aumentar a letra" por questões de acessibilidade).

O JavaScript moderno fornece ferramentas poderosas para evitar os erros do passado. Em produção, a previsibilidade do código é o maior ativo.

Modularização Estrita (ES Modules): Divida a lógica em funções pequenas, puras e testáveis. Use import e export para organizar o código por domínio (ex: api.js, ui-helpers.js, auth.js).

Imutabilidade e Escopo: * Use const por padrão.

Use let apenas se tiver certeza de que a variável precisará ser reatribuída.

Nunca use var (para evitar problemas de elevação/hoisting e vazamento de escopo).

Assincronismo Limpo: Prefira o uso de async/await com blocos try/catch para lidar com requisições e operações assíncronas, evitando o "callback hell" e cadeias infinitas de .then().

Desestruturação e Operadores Rest/Spread: Utilize essas features para extrair dados de objetos e arrays de forma limpa, e para copiar dados sem mutar o objeto original.

Ferramental de Qualidade (Tooling): Em projetos grandes, o código não deve ir para produção sem passar por:

Linter: ESLint configurado rigorosamente (ex: padrão Airbnb ou Standard) para padronizar o código da equipe e capturar erros precocemente.

Formatador: Prettier para garantir que não haja debates sobre espaços e quebras de linha.

Bundler: Ferramentas como Vite ou Webpack para minificar, ofuscar e separar o código (Code Splitting) antes do deploy.

#### Arquitetura Modular

### Estrutura de Pastas para um projeto estilizado web

web/
├── .github/
│   └── workflows/
├── dist/
│   ├── assets/
│   ├── pages/
│   └── index
├── docs/
│   ├── arquitetura/
│   ├── guias/
│   └── README.md
├── scripts/
└── src/
    ├── assets/
    ├── pages/
    └── index

### Estrutura de Pastas para um projeto web com banco de dados
