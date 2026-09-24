# Visão Arquitetural
O sistema consiste em uma plataforma de suporte corporativo baseada no paradigma RAG (Retrieval-Augmented Generation). O objetivo primário é mitigar o fenômeno de alucinação em Modelos de Linguagem de Grande Escala (LLMs) durante a recuperação de informações técnicas, restringindo a geração de texto ao escopo determinístico de documentos institucionais previamente indexados.   
# Arquitetura e Stack Tecnológico
A solução foi projetada sob uma arquitetura de monorepo, implementando a separação de responsabilidades (SoC) entre cliente e servidor, encapsulada em contêineres Docker para garantir paridade entre os ambientes de desenvolvimento e produção.   
* ## Frontend (Client-Side): 
> Single Page Application (SPA) desenvolvida com React e o framework Next.js, utilizando a topologia App Router. O processamento de estilos é gerenciado via Tailwind CSS para otimização do bundle final.  
* ## Backend (Server-Side): 
> API RESTful assíncrona implementada em Python com o framework FastAPI. A interface de persistência (ORM) é gerenciada pelo framework SQLAlchemy, assegurando a abstração do banco de dados e prevenção contra vulnerabilidades de injeção.   
* ## Processamento de IA (Inferência Local): 
> O pipeline de Processamento de Linguagem Natural (NLP) é orquestrado localmente pelo motor Ollama. O sistema utiliza o modelo bge-m3 para a geração de embeddings (vetorização densa) e o LLM phi3 para a etapa de decodificação e síntese de linguagem natural.   
* ## Banco de Dados e Computação Vetorial:
> A persistência relacional é delegada ao PostgreSQL. A indexação e o cálculo de similaridade em espaços vetoriais de alta dimensionalidade são viabilizados pela extensão pgvector.   
# Segurança e Controle de Autenticação
A plataforma implementa o padrão RBAC (Role-Based Access Control) seguindo o princípio do menor privilégio.
* ## Autenticação State-less: 
> O controle de acesso utiliza JSON Web Tokens (JWT) assinados com criptografia simétrica.   
* ## Mitigação de Vulnerabilidades Web: 
> O armazenamento de tokens de sessão é realizado de forma ofuscada ao cliente, utilizando cookies configurados com as diretivas HttpOnly e políticas adequadas de SameSite, protegendo a aplicação contra ataques de Cross-Site Scripting (XSS).   
# Pipeline RAG e Mecanismos Anti-Alucinação
O núcleo algorítmico do sistema opera em duas fases síncronas de execução:
### 1. Pipeline de Ingestão (Indexação): 
Arquivos textuais não estruturados são submetidos a algoritmos de parsing e chunking (segmentação de texto). Os blocos resultantes são processados pelo modelo de embedding, convertidos em tensores/matrizes flutuantes e persistidos no banco vetorial.   
### 2. Pipeline de Recuperação (Retrieval): 
A query do operador é submetida a inferência para conversão em vetor. O otimizador do banco de dados realiza a busca estruturada utilizando o cálculo de distância do cosseno (cosine_distance).   
### 3. Heurística de Confiança:
O sistema aplica um threshold matemático rigoroso de similaridade. Caso a distância vetorial entre a query e o corpus recupere valores abaixo da tolerância estipulada, a invocação do LLM é programaticamente suprimida.   
### 4. Fallback Determinístico e Transbordo: 
O não atingimento do threshold aciona um circuito de exceção, que informa a indisponibilidade de dados à interface gráfica e registra a divergência métrica em uma fila de anomalias (pendências operacionais), alertando os administradores sobre a necessidade de reindexação do contexto.