# Projeto de IHC - FLAVORSCOPE

**Explorando Sabores e Culinárias: Um Sistema para Descoberta Gastronômica e Recomendação de Receitas**

## Membros da Equipe
- **Enzo Benvenuti**

---

## Entrega 1 (13/09) 

### 1. Conhecendo o Problema

#### 1.1 Membros de Equipe
- **Enzo Benvenuti** - RA: 22.121.074-3

#### 1.2 Título Original do TCC
FlavorScope: Explorando Sabores e Culinárias: Um Sistema para Descoberta Gastronômica e Recomendação de Receitas

#### 1.3 Nome do Orientador
Ricardo Destro

#### 1.4 Previsto desenvolver Interface?
 Não

#### 1.5 Objetivo do Trabalho
Auxiliar cozinheiros iniciantes, chefs domésticos e profissionais da gastronomia na descoberta de receitas, fornecendo sugestões personalizadas baseadas em preferências, habilidades culinárias e ingredientes disponíveis.

#### 1.6 Produto Final
Ferramenta capaz de analisar correlações entre ingredientes, técnicas culinárias e estilos gastronômicos, oferecendo recomendações personalizadas de receitas e permitindo ao usuário criar cardápios customizados.

#### 1.7 Usuário Final
A ideia é alcançar desde cozinheiros domésticos iniciantes até chefs profissionais, food bloggers, nutricionistas e estabelecimentos gastronômicos.

#### 1.8 Benefícios para o Usuário
O usuário recebe uma ferramenta que fornece descobertas culinárias personalizadas que podem diversificar seu repertório gastronômico, melhorar suas habilidades na cozinha e otimizar o uso de ingredientes disponíveis.

#### 1.9 Funcionalidades da Ferramenta (Visão do Usuário)
- **Tela de Seleção de Receita** - escolha da receita para análise e variações
- **Tela de Criação de Cardápio** - cria novos cardápios e adiciona pratos harmonizados
- **Tela de Escolha de Algoritmo** - escolha do método de recomendação (por ingrediente, técnica culinária, origem, etc.)
- **Tela de Recomendações** - retorno das sugestões personalizadas de receitas
- **Tela de Histórico Culinário** - acompanhamento das receitas preparadas e avaliações
- **Tela de Ingredientes** - gestão de despensa e sugestões baseadas no que está disponível

#### 1.10 Tecnologias e Ferramentas Computacionais
Utilizarei ferramentas para análise de dados como Python, Pandas, algoritmos de machine learning para sistemas de recomendação gastronômica, APIs de bases de dados culinárias e outras bibliotecas pertinentes no decorrer do desenvolvimento.

#### 1.11 Contexto de Uso
Há um crescimento no interesse pela culinária caseira, impulsionado por programas de TV, redes sociais gastronômicas e a busca por alimentação mais saudável e econômica. Nesse ambiente, nossa ferramenta entraria para facilitar a descoberta de novas receitas e conectar cozinheiros com pratos adequados ao seu nível de habilidade e ingredientes disponíveis, tanto para iniciantes quanto para chefs experientes.

---

## Entrega 2 (13/09) 

### 1. Público Alvo
**Cozinheiros diversos** (Iniciantes, domésticos, entusiastas e profissionais da gastronomia)

### 2. Análise de Concorrência

#### A. Principal Concorrente
**AllRecipes** - [https://allrecipes.com/](https://allrecipes.com/)

O AllRecipes é uma das maiores plataformas de receitas do mundo, oferecendo uma vasta coleção de receitas enviadas por usuários, com sistema de avaliações, comentários e adaptações. Possui recursos de busca avançada e recomendações baseadas no histórico do usuário.

#### B. Características e Funcionalidades dos Concorrentes
- **Sistema de Avaliação** - Permite avaliar receitas com estrelas e deixar comentários detalhados sobre adaptações
- **Filtros Inteligentes** - Busca por ingredientes, tempo de preparo, dificuldade, restrições alimentares
- **Listas Personalizadas** - Organize receitas em "Favoritos", "Quero Fazer" e coleções temáticas
- **Calculadora de Porções** - Ajusta automaticamente ingredientes para diferentes quantidades
- **Planejador de Refeições** - Organiza cardápios semanais e gera listas de compras

#### C. Experiência do Usuário (UX) e Pesquisa de Satisfação
Possui interface familiar e intuitiva, com fotos atrativas dos pratos, instruções passo-a-passo claras e sistema de comunidade ativa. Oferece recursos como timer integrado, modo de cozinha (tela sempre ligada) e sincronização entre dispositivos.

#### D. Preços e Modelos de Negócio
O AllRecipes oferece conteúdo gratuito com publicidade, além de **AllRecipes Plus** por **$2,99/mês**, que remove anúncios e oferece funcionalidades premium como planejamento ilimitado de refeições e acesso a receitas exclusivas.

#### E. Padrões e Tendências no Mercado
Crescente demanda por receitas saudáveis e sustentáveis, integração com redes sociais gastronômicas (Instagram, TikTok), personalização baseada em restrições alimentares, e recursos de planejamento de refeições com foco em economia doméstica.

**Referências:** [https://allrecipes.com/](https://allrecipes.com/)

---

## Entrega 3 (13/09) 

### 1. Personas

#### Persona Primária
**Justificativa:** Foi escolhida como persona primária por representar a maior parte dos usuários: pessoas que estão desenvolvendo habilidades culinárias, buscando receitas acessíveis e ferramentas que as ajudem a cozinhar com confiança e criatividade.

**Identidade:**
- **Nome:** Ana Carolina Mendes
- **Idade:** 28 anos
- **Status:** Cozinheira Doméstica Iniciante

**Objetivos:**
Aprender técnicas culinárias básicas, descobrir receitas práticas para o dia a dia e desenvolver confiança na cozinha sem desperdiçar ingredientes.

**Habilidades:**
- Interesse crescente por gastronomia
- Formação em Marketing
- Ativa nas redes sociais gastronômicas
- Conhecimento básico de cozinha

**Relacionamentos:**
Amigos que gostam de cozinhar, família, colegas de trabalho, seguidores em redes sociais e grupos online de culinária.

**Requisitos:**
Precisa de receitas com instruções claras, dicas de substituições de ingredientes e sugestões adequadas ao seu nível de habilidade culinária.

**Expectativas:**
Espera encontrar um sistema intuitivo que ofereça receitas explicadas de forma didática e a ajude a descobrir pratos que pode realmente executar com sucesso.

### 2. Mapa de Empatia

####  O que vê?
- Amigos postando pratos nas redes sociais
- Influenciadores gastronômicos ensinando receitas
- Programas de culinária na TV e YouTube
- Variedade de ingredientes no supermercado

####  O que pensa e sente?
- "Quero cozinhar melhor para minha família e amigos"
- "Preciso aprender técnicas básicas sem complicar"
- "Gostaria de receitas que realmente deem certo"
- "Quero economizar e evitar desperdício de comida"

####  O que faz?
- Pesquisa receitas simples na internet
- Prefere pratos com ingredientes que já conhece
- Busca vídeos explicativos passo-a-passo
- Adapta receitas conforme ingredientes disponíveis

####  Quais são as dores?
- Medo de errar e desperdiçar ingredientes caros
- Dificuldade com termos técnicos culinários
- Frustração quando receitas não ficam como esperado
- Insegurança para receber visitas para jantar

####  O que ouve?
- Dicas de amigos mais experientes na cozinha
- Podcasts sobre gastronomia e alimentação saudável
- Histórias de pessoas que aprenderam a cozinhar bem
- Conselhos de família sobre tradições culinárias

####  Quais são as necessidades?
- Desenvolver repertório culinário básico sólido
- Ter fonte confiável de receitas testadas e aprovadas
- Aprender técnicas fundamentais da cozinha
- Planejar refeições de forma prática e econômica

### 3. Contexto de Uso

A cozinheira iniciante geralmente acessa plataformas culinárias durante o planejamento das refeições, buscando receitas práticas e ingredientes que já possui em casa. Ela costuma utilizar o sistema na própria cozinha, consultando pelo tablet ou celular durante o preparo.

O ambiente precisa ser funcional, com acesso fácil ao dispositivo mesmo com as mãos ocupadas. Como ainda está aprendendo, ela valoriza instruções claras, fotos dos processos e dicas que evitem erros comuns.

Também busca suporte através de vídeos explicativos, equivalências de ingredientes e sugestões de substituições. Por estar desenvolvendo confiança culinária, sua principal preocupação é escolher receitas que realmente conseguirá executar com sucesso. O uso frequente da plataforma ocorre tanto no planejamento (computador) quanto durante o cozimento (dispositivos móveis).

### 4. Jornada do Usuário

Durante o fim de semana, pensando no cardápio da semana, a usuária decide buscar receitas novas para variar o menu familiar. Ela abre seu tablet, acessa a plataforma e faz login em sua conta. No painel inicial, encontra sugestões baseadas em ingredientes que tem em casa e receitas adequadas ao seu nível.

A plataforma exibe receitas com tempo de preparo realista, dificuldade adequada ao seu perfil e destaque para pratos que outros iniciantes aprovaram. Ela visualiza ingredientes necessários, verifica se tem tudo em casa ou precisa comprar poucos itens adicionais.

Caso tenha dúvidas sobre alguma técnica, pode acessar vídeos explicativos integrados ou consultar o glossário culinário. Durante o preparo, usa o modo "cozinha" da plataforma, que mantém a tela ligada e permite navegar com gestos simples.

Após preparar e avaliar a receita, ela se sente mais confiante para tentar variações ou pratos similares, criando gradualmente seu repertório culinário pessoal e descobrindo novos sabores para sua família.