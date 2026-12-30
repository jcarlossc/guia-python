# Guia completo Python: tudo que um programador Python deve saber
Abaixo está um roteiro abrangente de conhecimentos que um programador Python deve desenvolver, desde os fundamentos da linguagem até arquitetura de software, engenharia de dados, APIs, testes, DevOps e desenvolvimento profissional.

Organizei o conteúdo como um mapa de estudos, dividido por níveis e áreas de especialização. A ideia é servir como checklist de aprendizado e também como referência para avaliar seus conhecimentos.

Não é necessário dominar absolutamente tudo para trabalhar com Python. Alguns assuntos são fundamentais para qualquer programador; outros dependem da área de atuação.

## 1. Fundamentos da linguagem Python
* História, características e filosofia do Python (PEP 20).
* Instalação e configuração do Python.
* Interpretador Python.
* Versões do Python e compatibilidade.
* Sintaxe e indentação: sintaxe é o conjunto de regras de escrita da linguagem e a indentação (o recuo no início da linha) faz parte dessa sintaxe para definir blocos de código.
* Palavras reservadas.
* Identificadores e convenções de nomenclatura.
* Variáveis e constantes.
* Tipagem dinâmica e forte.
* Tipagem nominal e estrutural.
* Inferência de tipos.
* Comentários.
* Docstrings.
* Entrada e saída (input, print).
* Formatação de strings (f-strings).
* Operadores aritméticos.
* Operadores relacionais.
* Operadores lógicos.
* Operadores de identidade.
* Operadores de associação.
* Operadores bit a bit.
* Precedência de operadores.
* Conversão de tipos (casting).
* Truthy e Falsy.
* Estruturas condicionais (if, elif, else).
* Estruturas de repetição (for, while).
* break, continue e pass: instruções `pass`, `continue` e `break` em Python são usadas para alterar o fluxo de um loop de diferentes maneiras. Aqui está o que você precisa saber para usá-las de forma eficaz.
* Desempacotamento de variáveis: desempacotar (ou unpacking) é extrair os elementos de uma estrutura iterável — como tupla, lista, string ou dicionário — e atribuí-los a várias variáveis em uma única linha, seguindo a ordem dos itens.
* Operador walrus (:=): atribui um valor a uma variável e já retorna esse valor para ser usado dentro da mesma expressão.
* Pattern Matching (match/case).
## 2. Tipos de dados e estruturas de dados
### Tipos primitivos
* int
* float
* complex
* bool
* str
* NoneType
* bytes
* bytearray
* memoryview
### Estruturas nativas
* list
* tuple
* set
* frozenset
* dict
* range
### Estruturas especializadas
* collections.Counter
* collections.defaultdict
* collections.deque
* collections.OrderedDict
* collections.ChainMap
* collections.namedtuple
* heapq
* bisect
* array
* queue.Queue
* queue.PriorityQueue
* queue.LifoQueue
### Conceitos importantes
* Mutabilidade e imutabilidade.
* Objetos e referências.
* Cópia rasa (shallow copy).
* Cópia profunda (deep copy).
* Indexação e fatiamento (slicing).
* Compreensões de listas.
* Compreensões de dicionários.
* Compreensões de conjuntos.
* Iteráveis e iteradores.
* Estruturas de dados aninhadas.
* Complexidade de operações.
## 3. Funções e programação funcional
* Definição de funções (def).
* Parâmetros e argumentos.
* Argumentos posicionais.
* Argumentos nomeados.
* Argumentos padrão.
* *args e **kwargs.
* Retorno de funções.
* Funções anônimas (lambda).
* Escopo local e global.
* Escopo LEGB.
* Closures.
* Funções de primeira classe.
* Funções de ordem superior.
* Funções recursivas.
* Decoradores.
* Decoradores com parâmetros.
* Geradores (yield).
* Generator Expressions.
* Funções puras.
* Imutabilidade.
* map().
* filter().
* reduce().
* zip().
* enumerate().
* any() e all().
* sorted() e reversed().
### Módulo functools
* lru_cache
* cache
* partial
* partialmethod
* reduce
* wraps
* singledispatch
* singledispatchmethod
* total_ordering
* cached_property
## 4. Programação orientada a objetos (POO)
* Classes e objetos.
* Instâncias.
* Atributos de instância.
* Atributos de classe.
* Métodos de instância.
* Métodos de classe (@classmethod).
* Métodos estáticos (@staticmethod).
* Construtores (__init__).
* self e cls.
* Encapsulamento.
* Abstração.
* Herança.
* Polimorfismo.
* Composição.
* Agregação.
* Associação.
* Sobrescrita de métodos.
* Sobrecarga e alternativas em Python.
* Classes abstratas (ABC).
* Interfaces e Protocols.
* Properties (@property).
* Métodos especiais (dunder methods).
* MRO (Method Resolution Order).
* Herança múltipla.
* Mixins.
* Classes imutáveis.
* Dataclasses.
* Slots (__slots__).
* Enumerações (Enum).
* Descritores.
* Metaclasses.
## 5. Tipagem e validação de dados
* Type Hints.
* Anotações de variáveis.
* Anotações de parâmetros e retornos.
* typing.Any.
* Optional.
* Union.
* Literal.
* Callable.
* Iterable.
* Iterator.
* Generator.
* Sequence.
* Mapping.
* TypedDict.
* Protocol.
* TypeVar.
* Generics.
* ParamSpec.
* Self.
* Tipos genéricos.
* Tipagem estática.
* Mypy.
* Pyright.
* Ruff.
* Pydantic.
* Validação de dados.
* Serialização e desserialização.
* Modelos de entrada e saída.
* Validação de configurações.
## 6. Tratamento de exceções e erros
* Exceções e erros.
* try.
* except.
* else.
* finally.
* raise.
* raise from.
* Exceções personalizadas.
* Hierarquia de exceções.
* Captura específica de exceções.
* Tratamento de múltiplas exceções.
* Context Managers.
* with.
* contextlib.
* ExitStack.
* suppress.
* Estratégias de recuperação de erros.
* Retry e backoff exponencial.
* Logging de exceções.
## 7. Módulos, pacotes e organização de projetos
* Imports absolutos e relativos.
* import.
* from ... import.
* __init__.py.
* __name__.
* __main__.
* sys.path.
* Módulos internos e externos.
* Pacotes Python.
* Organização modular.
* Separação de responsabilidades.
* Arquitetura em camadas.
* Estrutura src.
* pyproject.toml.
* requirements.txt.
* Arquivos de configuração.
* Variáveis de ambiente.
* Arquivo .env.
* .gitignore.
* Versionamento de pacotes.
* Publicação no PyPI.
* Poetry.
* uv.
* pip.
* venv.
## 8. Programação avançada e recursos internos
* Modelo de objetos do Python.
* Gerenciamento de memória.
* Garbage Collector.
* Contagem de referências.
* Ciclos de referência.
* GIL (Global Interpreter Lock).
* Stack e Heap.
* Namespace.
* Reflexão e introspecção.
* getattr() e setattr().
* hasattr() e callable().
* isinstance() e issubclass().
* inspect.
* dis.
* ast.
* copy.
* weakref.
* gc.
* sys.
* itertools.
* operator.
* functools.
* contextlib.
## 9. Manipulação de arquivos e diretórios
* Leitura e escrita de arquivos.
* Modos de abertura (r, w, a, x).
* Arquivos binários.
* Codificação de caracteres.
* UTF-8.
* Tratamento de caminhos.
* pathlib.
* os.
* shutil.
* glob.
* tempfile.
* io.
* fileinput.
* Arquivos CSV.
* Arquivos JSON.
* Arquivos YAML.
* Arquivos XML.
* Arquivos TOML.
* Arquivos INI.
* Arquivos ZIP e TAR.
* Arquivos PDF.
* Arquivos Excel.
* Arquivos Parquet.
* Arquivos Feather.
* Arquivos Pickle.
* Manipulação de imagens.
* Leitura e escrita de arquivos grandes (streaming).
## 10. Expressões regulares
* Conceitos de Regex.
* Caracteres especiais.
* Classes de caracteres.
* Quantificadores.
* Grupos de captura.
* Grupos nomeados.
* Alternância.
* Lookahead.
* Lookbehind.
* Âncoras.
* Flags.
* Substituição de padrões.
* Validação de textos.
* Módulo re.
* Módulo regex (biblioteca externa).
## 11. Banco de dados e SQL
### Fundamentos de bancos de dados
* Conceitos de bancos relacionais.
* Bancos não relacionais.
* Tabelas, linhas e colunas.
* Chaves primárias.
* Chaves estrangeiras.
* Restrições e integridade referencial.
* Normalização.
* Desnormalização.
* Relacionamentos.
* Índices.
* Views.
* Stored Procedures.
* Triggers.
* Transações.
* ACID.
* Locks.
* Concorrência.
* Isolamento de transações.
### SQL
* SELECT.
* INSERT.
* UPDATE.
* DELETE.
* WHERE.
* ORDER BY.
* GROUP BY.
* HAVING.
* JOIN.
* Subqueries.
* CTE.
* UNION.
* CASE WHEN.
* Funções de agregação.
* Funções de janela (Window Functions).
* Índices e otimização de consultas.
* EXPLAIN e análise de planos de execução.
### Bancos e integração com Python
* SQLite.
* PostgreSQL.
* MySQL.
* SQL Server.
* Oracle.
* MongoDB.
* Redis.
* SQLAlchemy.
* Alembic.
* Psycopg.
* PyMySQL.
* PyMongo.
* Redis-py.
* Connection Pool.
* ORM.
* Query Builder.
* Migrações de banco.
* Repositórios e sessões.
* Controle de transações.
## 12. Desenvolvimento de APIs e aplicações web
Fundamentos de redes e web
* Modelo cliente-servidor.
* HTTP e HTTPS.
* TCP/IP.
* DNS.
* Portas e sockets.
* Requisições e respostas.
* Métodos HTTP.
* Status Codes.
* Headers.
* Cookies.
* Sessões.
* CORS.
* JSON.
* REST.
* GraphQL.
* WebSocket.
* Server-Sent Events (SSE).
### Bibliotecas e frameworks
* Requests.
* HTTPX.
* FastAPI.
* Flask.
* Django.
* Starlette.
* aiohttp.
* Pydantic.
* Uvicorn.
* Gunicorn.
### Desenvolvimento profissional de APIs
* Criação de endpoints.
* CRUD.
* Validação de requisições.
* Serialização.
* Documentação OpenAPI.
* Swagger.
* Autenticação.
* Autorização.
* JWT.
* OAuth 2.0.
* API Keys.
* Rate Limiting.
* Paginação.
* Filtros.
* Versionamento de API.
* Middleware.
* Tratamento global de exceções.
* Cache.
* Testes de integração.
* Monitoramento de APIs.
## 13. Concorrência, paralelismo e programação assíncrona
* Programação síncrona.
* Programação assíncrona.
* Concorrência.
* Paralelismo.
* Threads.
* Processos.
* Threading.
* Multiprocessing.
* Concurrent Futures.
* ThreadPoolExecutor.
* ProcessPoolExecutor.
* Asyncio.
* Coroutines.
* async e await.
* Tasks.
* Futures.
* Event Loop.
* Async Context Managers.
* Async Iterators.
* Async Generators.
* Async Queues.
* Locks.
* Semaphores.
* Race Conditions.
* Deadlocks.
* Producer-Consumer.
* Comunicação entre processos.
* I/O Bound.
* CPU Bound.
* Limitações do GIL.
* Free-threaded Python.
## 14. Testes de software e qualidade
### Tipos de testes
* Testes unitários.
* Testes de integração.
* Testes funcionais.
* Testes de sistema.
* Testes de regressão.
* Testes de aceitação.
* Testes de carga.
* Testes de desempenho.
* Testes de contrato.
### Ferramentas
* unittest.
* pytest.
* pytest-cov.
* pytest-mock.
* pytest-asyncio.
* Hypothesis.
* Factory Boy.
* Faker.
* Coverage.
* Tox.
### Técnicas e conceitos
* Fixtures.
* Parametrização.
* Mocks.
* Stubs.
* Spies.
* Monkeypatch.
* Test Doubles.
* Testes de exceções.
* Testes de integração com banco.
* Testes de APIs.
* Cobertura de código.
* Cobertura de branches.
* Testes determinísticos.
* Isolamento de testes.
* Pirâmide de testes.
* TDD.
* BDD.
## 15. Engenharia de software e arquitetura
Esta área é especialmente importante para deixar de escrever scripts isolados e começar a desenvolver aplicações profissionais.
### Princípios e boas práticas
* Clean Code.
* DRY.
* KISS.
* YAGNI.
* SOLID.
* Separation of Concerns.
* Single Responsibility.
* Dependency Injection.
* Inversion of Control.
* High Cohesion.
* Low Coupling.
* Fail Fast.
* Defensive Programming.
* Composition over Inheritance.
### Padrões de projeto (Design Patterns)
1. Criacionais
* Factory Method.
* Abstract Factory.
* Builder.
* Prototype.
* Singleton.
2. Estruturais
* Adapter.
* Bridge.
* Composite.
* Decorator.
* Facade.
* Flyweight.
* Proxy.
3. Comportamentais
* Chain of Responsibility.
* Command.
* Iterator.
* Mediator.
* Memento.
* Observer.
* State.
* Strategy.
* Template Method.
* Visitor.
### Arquiteturas de software
* Arquitetura em camadas.
* MVC.
* MVP.
* MVVM.
* Clean Architecture.
* Hexagonal Architecture.
* Ports and Adapters.
* Domain-Driven Design (DDD).
* Event-Driven Architecture.
* Microservices.
* Monólitos modulares.
* CQRS.
* Event Sourcing.
* Arquitetura orientada a serviços (SOA).
## 16. Logging, observabilidade e monitoramento
* Módulo logging.
* Níveis de log.
* Loggers.
* Handlers.
* Formatters.
* Logging estruturado.
* Rotação de logs.
* Logs em JSON.
* Rastreamento de erros.
* Stack Trace.
* Métricas.
* Tracing distribuído.
* Health Checks.
* OpenTelemetry.
* Prometheus.
* Grafana.
* Sentry.
* Monitoramento de aplicações.
* Monitoramento de recursos.
## 17. Segurança em Python
* Princípios de segurança da informação.
* OWASP Top 10.
* Validação e sanitização de entradas.
* SQL Injection.
* XSS.
* CSRF.
* SSRF.
* Autenticação segura.
* Autorização.
* Hashing.
* Salt.
* Criptografia simétrica.
* Criptografia assimétrica.
* HTTPS e TLS.
* Gestão de segredos.
* Variáveis de ambiente.
* Proteção de credenciais.
* Controle de permissões.
* Dependências vulneráveis.
* Bandit.
* pip-audit.
* Safety.
* Segurança de APIs.
* LGPD e proteção de dados.
## 18. Git, GitHub e controle de versão
* Git.
* GitHub.
* GitLab.
* Bitbucket.
* Repositórios.
* Commits.
* Branches.
* Merge.
* Rebase.
* Cherry-pick.
* Pull Requests.
* Code Review.
* Tags.
* Releases.
* Versionamento Semântico.
* Conventional Commits.
* Git Flow.
* Resolução de conflitos.
* .gitignore.
* GitHub Actions.
* CI/CD.
* Release automation.
* Pre-commit.
## 19. CI/CD, DevOps e infraestrutura
* Integração contínua.
* Entrega contínua.
* Implantação contínua.
* Pipelines automatizados.
* GitHub Actions.
* GitLab CI.
* Jenkins.
* Docker.
* Docker Compose.
* Imagens e containers.
* Dockerfile.
* Volumes.
* Redes de containers.
* Kubernetes.
* Helm.
* Linux.
* Shell Script.
* Bash.
* SSH.
* Nginx.
* Gunicorn.
* Servidores.
* Cloud Computing.
* AWS.
* Azure.
* Google Cloud.
* Terraform.
* Ansible.
* Infraestrutura como código (IaC).
* Configuração por ambiente.
* Deploy.
* Rollback.
* Estratégias Blue-Green e Canary.
## 20. Filas, mensageria e processamento distribuído
* Conceitos de filas.
* Producer-Consumer.
* Message Brokers.
* Mensageria.
* Pub/Sub.
* Event Streaming.
* RabbitMQ.
* Apache Kafka.
* Redis Streams.
* Celery.
* RQ.
* Dramatiq.
* Apache Pulsar.
* Dead Letter Queue.
* Retry.
* Idempotência.
* Processamento em lote.
* Processamento em tempo real.
* Sistemas distribuídos.
* Consistência eventual.
* Tolerância a falhas.
## 21. Desenvolvimento de interfaces gráficas (GUI)
* Fundamentos de interfaces gráficas.
* Eventos e callbacks.
* Layouts.
* Componentes visuais.
* Formulários.
* Validação de campos.
* Gerenciamento de estado.
* Threads em interfaces gráficas.
* Tkinter.
* CustomTkinter.
* PySide6.
* PyQt6.
* Kivy.
* Flet.
* Streamlit.
* Dash.
* NiceGUI.
## 22. Desenvolvimento de aplicações científicas e análise de dados
* NumPy.
* Pandas.
* Polars.
* SciPy.
* SymPy.
* Matplotlib.
* Seaborn.
* Plotly.
* Bokeh.
* Statsmodels.
* Scikit-learn.
* Jupyter Notebook.
* JupyterLab.
* Análise exploratória de dados (EDA).
* Estatística descritiva.
* Estatística inferencial.
* Probabilidade.
* Álgebra linear.
* Séries temporais.
* Visualização de dados.
* Feature Engineering.
* Machine Learning.
* Deep Learning.
* PyTorch.
* TensorFlow.
* XGBoost.
* LightGBM.
* MLflow.
* MLOps.
2## 3. Engenharia de dados
* ETL.
* ELT.
* Pipelines de dados.
* Ingestão de dados.
* Transformação de dados.
* Qualidade de dados.
* Validação de dados.
* Data Cleaning.
* Data Warehouse.
* Data Lake.
* Lakehouse.
* Modelagem dimensional.
* Star Schema.
* Snowflake Schema.
* Data Marts.
* CDC (Change Data Capture).
* Batch Processing.
* Stream Processing.
* Apache Airflow.
* Prefect.
* Dagster.
* Apache Spark.
* PySpark.
* Apache Flink.
* DuckDB.
* dbt.
* Great Expectations.
* Pandera.
* Delta Lake.
* Apache Iceberg.
* Apache Parquet.
* Data Governance.
* Data Lineage.
* Data Catalog.
## 24. Inteligência artificial e integração com LLMs
* Fundamentos de IA.
* Machine Learning.
* Redes neurais.
* Processamento de linguagem natural.
* LLMs.
* Engenharia de prompts.
* Tokens.
* Embeddings.
* Vetores.
* Bancos vetoriais.
* RAG.
* Fine-tuning.
* Function Calling.
* Structured Outputs.
* Agentes de IA.
* LangChain.
* LangGraph.
* LlamaIndex.
* Hugging Face.
* OpenAI API.
* Google Gemini API.
* Ollama.
* ChromaDB.
* FAISS.
* Qdrant.
* Avaliação de respostas de LLM.
* Segurança e proteção contra prompt injection.
## 25. Web Scraping e automação
* Requests.
* BeautifulSoup.
* lxml.
* Scrapy.
* Selenium.
* Playwright.
* HTTPX.
* APIs de terceiros.
* Paginação.
* Autenticação em serviços externos.
* Tratamento de limites de requisições.
* Rate Limits.
* Retry.
* Backoff.
* Automação de tarefas.
* Agendamento de tarefas.
* APScheduler.
* Automação de planilhas.
* Automação de documentos.
* Automação de processos empresariais.
## 26. Protocolos e integrações especializadas
* REST.
* SOAP.
* GraphQL.
* WebSocket.
* SSE.
* gRPC.
* Protocol Buffers.
* MQTT.
* AMQP.
* TCP.
* UDP.
* FTP.
* SFTP.
* OAuth.
* OpenID Connect.
* Webhooks.
* Binance API.
* Integração com serviços financeiros.
* Integração com ERPs.
* Integração com CRMs.
## 27. Desempenho e otimização
* Complexidade de algoritmos.
* Notação Big O.
* Análise de tempo.
* Análise de espaço.
* Profiling.
* Identificação de gargalos.
* Otimização de memória.
* Otimização de CPU.
* Otimização de I/O.
* Cache.
* Memoization.
* Lazy Evaluation.
* Generators.
* Vetorização.
* NumPy Optimization.
* Cython.
* Numba.
* PyPy.
* multiprocessing.
* Processamento assíncrono.
* Benchmarking.
* timeit.
* cProfile.
* tracemalloc.
* py-spy.
## 28. Algoritmos e ciência da computação
Estruturas de dados
* Arrays.
* Listas encadeadas.
* Pilhas.
* Filas.
* Filas circulares.
* Deques.
* Hash Tables.
* Árvores.
* Árvores binárias.
* Árvores AVL.
* Árvores Red-Black.
* Heaps.
* Tries.
* Grafos.
* Matrizes esparsas.
### Algoritmos
* Busca linear.
* Busca binária.
* Busca em profundidade (DFS).
* Busca em largura (BFS).
* Ordenação por bolha.
* Selection Sort.
* Insertion Sort.
* Merge Sort.
* Quick Sort.
* Heap Sort.
* Counting Sort.
* Radix Sort.
* Recursão.
* Backtracking.
* Programação dinâmica.
* Algoritmos gulosos.
* Dijkstra.
* Bellman-Ford.
* Floyd-Warshall.
* Kruskal.
* Prim.
* A*.
* Algoritmos de hashing.
## 29. Documentação e manutenção de software
* PEP 8.
* PEP 257.
* PEP 484.
* PEP 585.
* PEP 604.
* PEP 695.
* Docstrings profissionais.
* Comentários técnicos.
* README.md.
* CHANGELOG.md.
* CONTRIBUTING.md.
* LICENSE.
* Documentação de APIs.
* Sphinx.
* MkDocs.
* pdoc.
* Versionamento Semântico.
* Depreciação de funcionalidades.
* Compatibilidade entre versões.
* Refatoração.
* Manutenção de código legado.
## 30. Ferramentas que um programador Python deve conhecer
| Categoria | Ferramentas |
| --------- | ----------- |
| IDEs e editores | VS Code, PyCharm, Cursor |
| Ambientes | venv, Poetry, uv, Conda |
| Qualidade | Ruff, Flake8, Pylint |
| Tipagem | Mypy, Pyright |
| Testes | pytest, unittest |
| Cobertura | pytest-cov, Coverage |
| Formatação | Ruff Formatter, Black |
| Segurança | Bandit, pip-audit |
| Versionamento | Git, GitHub |
| CI/CD | GitHub Actions, GitLab CI |
| Containers | Docker, Podman |
| Banco de dados | DBeaver, pgAdmin |
| Documentação | MkDocs, Sphinx |
| Debug | pdb, debugpy |
| Monitoramento | Grafana, Prometheus |
| Automação | Taskipy, Make |
## 31. Competências profissionais 
Além de conhecer Python, um programador precisa desenvolver competências para trabalhar em projetos reais.
* Pensamento lógico.
* Resolução de problemas.
* Decomposição de problemas complexos.
* Leitura de documentação oficial.
* Capacidade de pesquisar soluções.
* Leitura de código de terceiros.
* Análise de requisitos.
* Levantamento de requisitos funcionais e não funcionais.
* Modelagem de sistemas.
* Diagramas UML.
* Diagramas de classes.
* Diagramas de sequência.
* Diagramas de atividades.
* Modelagem de processos.
* Comunicação técnica.
* Code Review.
* Trabalho em equipe.
* Metodologias ágeis (Scrum e Kanban).
* Gestão de projetos.
* Estimativa de tarefas.
* Planejamento de entregas.
* Resolução de problemas em produção.
## 32. Ordem recomendada de aprendizado
A lista anterior é extensa. Para evitar estudar assuntos aleatoriamente, recomendo esta sequência:
### 1. Nível 1 — Fundamentos
* Python básico,
* estruturas de dados,
* funções,
* módulos,
* arquivos e
* exceções.
### 2. Nível 2 — Python intermediário
* POO,
* decorators,
* generators,
* iterators,
* comprehensions,
* typing e
* functools.
### 3. Nível 3 — Desenvolvimento profissional
* SOLID,
* Design Patterns,
* arquitetura,
* Git,
* SQL,
* SQLAlchemy,
* testes e
* logging.
### 4. Nível 4 — Desenvolvimento avançado
* Concorrência,
* asyncio,
* APIs,
* segurança,
* performance e
* CI/CD.
### 5. Nível 5 — Especialização
* Engenharia de dados,
* ciência de dados,
* IA,
* desenvolvimento web,
* automação ou
* sistemas distribuídos.
### 6. Nível 6 — Arquitetura e produção
* Docker,
* Cloud,
* Kubernetes,
* observabilidade,
* escalabilidade e
* sistemas distribuídos.

## 33. Como avaliar seu nível de conhecimento
| Nível | O que consegue fazer |
| ----- | -------------------- |
| Iniciante | Criar scripts e resolver problemas básicos. |
| Júnior | Desenvolver aplicações simples, organizadas e testáveis. |
| Pleno | Desenvolver sistemas completos, APIs, integrações e arquiteturas. |
| Sênior | Projetar soluções complexas, definir padrões e tomar decisões arquiteturais. |
| Especialista | Dominar profundamente um domínio técnico e suas soluções. |

Esses níveis são referências, não critérios universais de contratação.

## 34. Projetos práticos para consolidar o conhecimento
### Sugiro construir projetos progressivamente mais complexos:
1. Calculadora com tratamento de exceções.
2. Gerenciador de tarefas com POO.
3. Sistema CRUD com SQLite.
4. API REST com FastAPI e Pydantic.
5. Sistema de vendas com SQLAlchemy.
6. Pipeline ETL com Pandas e SQLAlchemy.
7. Pipeline assíncrono com WebSocket.
8. Consumidor de APIs externas com retry e backoff.
9. Sistema de mensageria com RabbitMQ.
10. Pipeline de dados com Prefect.
11. Aplicação containerizada com Docker.
12. Sistema completo com CI/CD, testes, logging e monitoramento.
35. Minha recomendação para seu desenvolvimento
Considerando seus estudos e projetos com Python, SQLAlchemy, Pydantic, Poetry, pytest, mypy, Ruff, Prefect e integração com Binance/WebSocket, eu priorizaria aprofundar os seguintes assuntos:
1. Arquitetura de software e Clean Architecture.
2. SOLID e Design Patterns.
3. Programação assíncrona com asyncio.
4. Concorrência e paralelismo.
5. SQL avançado e otimização de consultas.
6. Testes unitários, integração e cobertura.
7. CI/CD com GitHub Actions.
8. Docker e Docker Compose.
9. Sistemas distribuídos e mensageria.
10. Engenharia de dados e pipelines.
Uma observação importante: não confunda conhecer muitas bibliotecas com dominar Python. Um bom programador precisa entender os fundamentos da linguagem, saber estruturar aplicações, testar, depurar, documentar e manter o próprio código.

O objetivo deve ser conseguir desenvolver um projeto profissional do início ao fim, e não simplesmente conhecer a sintaxe de centenas de ferramentas.

## diagramas de classes da UML (Linguagem de Modelagem Unificada)

Nos diagramas de classes da UML (Linguagem de Modelagem Unificada), os diferentes tipos de linhas e setas representam o nível de acoplamento e dependência entre as classes, indicando desde um uso rápido até uma relação de herança ou posse.
Abaixo estão os principais vínculos, organizados do mais forte para o mais fraco:

### 1. Herança e Implementação (Relação "É um")

* Generalização / Herança (Linha contínua com triângulo vazio na ponta): Indica que uma classe filha herda atributos e métodos de uma classe pai.
* No seu código: CalculadoraSoma ──▷ Calculadora.
* Realização / Implementação (Linha tracejada com triângulo vazio na ponta): Indica que uma classe concreta assina e implementa o contrato de uma interface ou classe puramente abstrata.
* No seu código: Soma ┄┄▷ Operacao.

### 2. Associação, Agregação e Composição (Relação "Tem um")

Esses vínculos mostram que uma classe guarda uma referência para outra como um atributo:
* Associação simples (Linha contínua, com ou sem seta aberta): Indica que uma classe conhece e se comunica com a outra de forma contínua (por exemplo, um Pedido guarda uma referência para um Cliente).
* Agregação (Linha contínua com losango vazio na ponta do todo): Representa uma relação "todo-parte" fraca, onde a parte pode existir sem o todo (ex.: um Departamento tem Professores; se o departamento fechar, os professores continuam existindo).
* Composição (Linha contínua com losango preenchido na ponta do todo): Representa uma relação "todo-parte" forte e exclusiva, onde o ciclo de vida da parte depende do todo (ex.: uma Casa é composta por Cômodos; se a casa for demolida, os cômodos deixam de existir).

### 3. Dependência (Relação "Usa um")

* Dependência (Linha tracejada com seta aberta na ponta): É o vínculo mais fraco. Indica que uma classe usa a outra apenas pontualmente (como parâmetro de um método, variável local ou retorno), sem guardá-la como atributo fixo. Se a classe apontada mudar, a classe que aponta pode precisar de ajustes.
* No seu código: CalculadoraSoma ┄┄> Soma (ela apenas instancia e devolve Soma() dentro de um método, sem armazená-la).

### Resumo Visual Rápido

* Vínculo	Estilo da Linha	Ponta	Significado
* Herança	Contínua (───)	Triângulo vazio (▷)	"É um tipo de" (classe pai)
* Implementação	Tracejada (┄┄┄)	Triângulo vazio (▷)	"Implementa o contrato de" (interface)
* Associação	Contínua (───)	Sem ponta ou seta (>)	"Conhece / se comunica com"
* Agregação	Contínua (───)	Losango vazio (◇)	"Tem um" (partes independentes)
* Composição	Contínua (───)	Losango cheio (◆)	"É feito de" (partes dependentes)
* Dependência	Tracejada (┄┄┄)	Seta aberta (>)	"Usa temporariamente"

(Dica de leitura: uma linha tracejada sempre aponta para algo mais abstrato ou para um uso passageiro, enquanto uma linha contínua representa laços estruturais mais fortes e permanentes no código.)
