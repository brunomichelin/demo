# Sistema de Gestão de Obras — Demo

Aplicação monolítica de gestão de obras construída com **Spring Boot, Jakarta Faces/PrimeFaces e JPA**. O sistema integra planejamento por etapas e tarefas, versões de orçamento, lançamento e validação de custos, entregas com evidências, relatórios exportáveis, chat, usuários/auditoria e módulos de demonstração.

> Este README descreve a arquitetura observada no código-fonte. Consulte também [`API.md`](API.md) para o catálogo resumido dos endpoints e regras REST.

## Sumário

- [Visão geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Tecnologias](#tecnologias)
- [Domínio funcional](#domínio-funcional)
- [Telas web](#telas-web)
- [Segurança e papéis](#segurança-e-papéis)
- [API REST](#api-rest)
- [Diagramas UML de sequência](#diagramas-uml-de-sequência)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Pré-requisitos](#pré-requisitos)
- [Configuração](#configuração)
- [Como executar](#como-executar)
- [Docker e Docker Compose](#docker-e-docker-compose)
- [Testes](#testes)
- [Regras importantes](#regras-importantes)

## Visão geral

A aplicação possui duas interfaces principais:

- **Telas XHTML/PrimeFaces**, administradas por CDI/JSF e servidas por `*.xhtml`.
- **API REST em `/api/v1`**, utilizada pelas telas operacionais e por clientes externos.

A persistência é feita por Spring Data JPA com PostgreSQL por padrão e suporte adicional a MySQL/RDS. Evidências de pagamentos e entregas são armazenadas como arquivos vinculados às entidades correspondentes.

## Arquitetura

```mermaid
flowchart LR
    Browser[Navegador] --> JSF[Jakarta Faces / PrimeFaces]
    Browser --> Rest[Cliente REST / Fetch]
    JSF --> Beans[Beans CDI / XHTML]
    Rest --> Security[Spring Security + JWT]
    Beans --> Controllers[Controllers REST]
    Security --> Filter[Filtro JWT]
    Filter --> Controllers
    Controllers --> Services[Serviços]
    Services --> Repositories[Spring Data JPA]
    Repositories --> DB[(PostgreSQL / MySQL)]
```

- **Apresentação:** XHTML, PrimeFaces, CDI/Weld e JSF 4.
- **Aplicação:** controllers REST, beans JSF, autorização por método e regras de negócio em serviços.
- **Persistência:** entidades JPA, repositórios Spring Data e banco relacional.
- **Segurança:** Spring Security, BCrypt, JWT de acesso e refresh token em cookies.
- **Exportação:** JSON, PDF via iText e XLSX via Apache POI.

A inicialização de JSF é configurada em `DemoApplication`: registra `FacesServlet`, Weld, `PrimeFaces.THEME=redmond`, multipart e o listener JSF.

## Tecnologias

- Java 26
- Spring Boot 4.1.0
- Spring Web MVC / Spring Data JPA / Spring Data REST
- Spring Security
- JJWT 0.11.5
- Jakarta Faces 4.1.2
- PrimeFaces 14.0.18 / Weld 6.0.4
- PostgreSQL e MySQL
- Apache POI / iText
- Resilience4j
- Lombok
- Maven, WAR
- Docker e Docker Compose
- JUnit 5 e Mockito

## Domínio funcional

### Obras e planejamento

- Cadastro e consulta de obras, clientes e usuários vinculados.
- Etapas ordenadas, com datas previstas e status.
- Tarefas por etapa, predecessoras, responsáveis e estados do cronograma.
- Vínculo de cada usuário a uma ou mais obras.

### Orçamento

- Cada obra pode ter várias versões de orçamento.
- Itens são associados a etapas e insumos.
- O valor unitário pode ser herdado do preço de referência do insumo.
- Versões podem ser congeladas; alterações exigem uma nova versão.

### Custos

- Lançamentos têm quantidade, valor unitário, tarefa opcional e evidências.
- Novos lançamentos começam como `PENDENTE`.
- Somente ADMIN ou FINANCEIRO podem validar lançamentos.
- Apenas lançamentos `VALIDADO` entram no custo realizado dos relatórios.

### Entregas

- Uma entrega pertence a uma etapa.
- A entrega pode receber evidências por upload multipart.
- ADMIN/GESTOR aprovam ou rejeitam a entrega.
- A aprovação exige que todas as tarefas da etapa estejam concluídas.

### Relatórios

- Custos orçados versus custos realizados por etapa.
- Insumos por etapa e quantidade orçada/realizada.
- Tarefas por etapa e percentual de conclusão.
- Prazos e cronograma por etapa e tarefa.
- Exportação JSON, PDF e XLSX.

### Demais módulos

- Cadastro e aprovação de usuários.
- Auditoria de operações relevantes.
- Chat entre usuários autenticados.
- Biblioteca pessoal de livros com busca no catálogo CBL.
- Catálogo de vinhos e módulos educacionais.
- Insumos, fornecedores e histórico de preços.
- Simulação financeira SAC/PRICE em tela JSF.

## Telas web

| Tela | Finalidade | Perfis principais |
|---|---|---|
| `login.xhtml`, `cadastro.xhtml` | Autenticação e solicitação de cadastro | Público |
| `index.xhtml`, `gestao.xhtml` | Entrada e painel das obras vinculadas | Usuários autenticados |
| `obras.xhtml`, `detailObra.xhtml` | Gestão da obra | ADMIN, GESTOR |
| `Etapa.xhtml`, `detailEtapa.xhtml` | Etapas | Gestão e equipe |
| `Tarefa.xhtml`, `detailTarefa.xhtml` | Tarefas | Gestão e equipe |
| `orcamento.xhtml` | Versões e itens de orçamento | ADMIN, GESTOR, ORCAMENTISTA |
| `custos.xhtml` | Registro e validação de custos | ADMIN, GESTOR, MESTRE_OBRA, TECNICO_OBRA, FINANCEIRO |
| `entregas.xhtml` | Entregas e evidências | Gestão, equipe operacional e CLIENTE |
| `relatorios.xhtml` | Relatórios e exportações | Perfis vinculados à obra |
| `desempenho.xhtml` | Avanço, cronograma e desvio financeiro | Gestão, equipe e CLIENTE |
| `usuarios.xhtml`, `auditoria.xhtml` | Administração | ADMIN |
| `livros.xhtml` | Biblioteca pessoal e catálogo CBL | Usuário autenticado |
| `financiamento.xhtml` | Simulação SAC/PRICE e FGTS | Usuário autenticado |

## Segurança e papéis

Os papéis disponíveis são:

- `ADMIN`
- `GESTOR`
- `ENGENHEIRO`
- `ORCAMENTISTA`
- `MESTRE_OBRA`
- `TECNICO_OBRA`
- `FINANCEIRO`
- `CLIENTE`

Novos cadastros são criados com o status `PENDENTE` e não autenticam até serem aprovados por um administrador. Além do papel, os endpoints sensíveis verificam se o usuário está autorizado para a obra, etapa, versão ou lançamento solicitado.

A sessão é híbrida: o filtro JWT aceita o header `Authorization: Bearer` ou o cookie `access_token`. O refresh token fica em cookie HTTP-only restrito ao caminho `/auth/refresh`.

## API REST

A API principal usa o prefixo `/api/v1`. Os endpoints públicos são:

- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/refresh`

Grupos principais:

- `/api/v1/usuarios`
- `/api/v1/insumos`
- `/api/v1/fornecedores`
- `/api/v1/obras`, etapas e tarefas
- `/api/v1/obras/{id}/orcamento/versoes`
- `/api/v1/etapas/{id}/itens-orcamento`
- `/api/v1/etapas/{id}/lancamentos`
- `/api/v1/lancamentos/{id}/validacao`
- `/api/v1/etapas/{id}/entrega`
- `/api/v1/obras/{id}/relatorios/*`
- `/api/v1/auditoria`
- `/api/v1/livros`
- `/api/v1/chats`

Consulte [`API.md`](API.md) para a tabela completa de endpoints e formas de acesso.

## Diagramas UML de sequência

Os diagramas abaixo usam Mermaid e representam os principais fluxos implementados.

### Cadastro, login e emissão de JWT

```mermaid
sequenceDiagram
    actor Usuario
    participant Auth as AuthController
    participant Provider as AuthenticationProvider
    participant Repo as UsuarioRepository
    participant Token as TokenService

    Usuario->>Auth: POST /auth/register
    Auth->>Repo: existsByEmailIgnoreCase
    Auth->>Repo: save(usuario PENDENTE)
    Repo-->>Auth: usuário criado
    Auth-->>Usuario: 201 Cadastro recebido

    Usuario->>Auth: POST /auth/login
    Auth->>Provider: authenticate(email, senha)
    Provider->>Repo: findByEmailIgnoreCase
    Repo-->>Provider: usuário + senhaHash
    Provider-->>Auth: Authentication aprovado
    Auth->>Token: gerarToken(email)
    Auth->>Token: gerarRefreshToken(email)
    Token-->>Auth: access + refresh
    Auth-->>Usuario: cookies HTTP-only + LoginResponse
```

### Renovação de token

```mermaid
sequenceDiagram
    actor Cliente
    participant Auth as AuthController
    participant Token as TokenService
    participant Repo as UsuarioRepository

    Cliente->>Auth: POST /auth/refresh + refresh_token
    Auth->>Token: validarRefreshToken
    Token-->>Auth: email
    Auth->>Repo: findByEmailIgnoreCase
    Repo-->>Auth: usuário ativo
    Auth->>Token: gerar novos tokens
    Auth-->>Cliente: novos cookies + LoginResponse
```

### Criação de obra e etapas

```mermaid
sequenceDiagram
    actor Gestor
    participant UI as Tela Obra / Etapa
    participant API as GestaoObraApiController
    participant Authz as ObraAuthorization
    participant Etapa as EtapaService
    participant Repo as EtapaRepository
    participant DB as Banco JPA

    Gestor->>UI: informar dados da obra/etapas
    UI->>API: POST /api/v1/obras/{id}/etapas
    API->>Authz: podeAcessarObra
    Authz-->>API: autorizado
    API->>Etapa: criarEtapas(obraId, request)
    Etapa->>Repo: saveAll(etapas)
    Repo->>DB: INSERT etapas
    DB-->>Repo: entidades persistidas
    Repo-->>Etapa: etapas
    Etapa-->>API: EtapaResponse[]
    API-->>UI: HTTP 201
    UI-->>Gestor: etapas cadastradas
```

### Ciclo de orçamento

```mermaid
sequenceDiagram
    actor Orcamentista
    participant API as GestaoObraApiController
    participant Orc as OrcamentoService
    participant Repo as Orcamento / ItemRepository
    participant Insumo as InsumoRepository
    participant DB as Banco JPA

    Orcamentista->>API: POST /obras/{obraId}/orcamento/versoes
    API->>Orc: criarVersao
    Orc->>Repo: save(nova versão)
    Repo->>DB: INSERT orçamento

    Orcamentista->>API: POST .../itens-orcamento?versaoId
    API->>Orc: adicionarItem
    Orc->>Repo: localizar etapa/versão
    Orc->>Insumo: obter preço de referência
    Insumo-->>Orc: preço unitário
    Orc->>Repo: save(item)
    Repo->>DB: INSERT item

    Orcamentista->>API: POST /orcamento/versoes/{id}/congelar
    API->>Orc: congelar
    Orc->>Repo: validar versão e atualizar estado
    Repo->>DB: UPDATE orçamento congelado
    Orc-->>API: versão congelada
```

### Lançamento e validação de custo

```mermaid
sequenceDiagram
    actor Operador
    participant API as GestaoObraApiController
    participant Lanc as LancamentoCustoService
    participant Authz as ObraAuthorization
    participant Repo as LancamentoRepository
    participant Evid as EvidenciaRepository
    actor Financeiro

    Operador->>API: POST /etapas/{id}/lancamentos
    API->>Authz: podeAcessarEtapa
    Authz-->>API: autorizado
    API->>Lanc: registrar(etapa, dados)
    Lanc->>Repo: save(PENDENTE)
    Repo-->>Lanc: lançamento criado
    Lanc-->>API: lançamento PENDENTE

    Operador->>API: POST .../lancamentos/{id}/evidencias
    API->>Lanc: adicionarEvidencias(multipart)
    Lanc->>Evid: save(arquivo, metadados)
    Evid-->>Lanc: evidências

    Financeiro->>API: PATCH /lancamentos/{id}/validacao
    API->>Authz: podeAcessarLancamento
    API->>Lanc: validar(status)
    Lanc->>Repo: atualizar para VALIDADO
    Repo-->>Lanc: lançamento validado
    Lanc-->>API: resultado
```

### Registro e aprovação de entrega

```mermaid
sequenceDiagram
    actor Equipe
    participant API as GestaoObraApiController
    participant Ent as EntregaService
    participant Tarefa as TarefaRepository
    participant Evid as EvidenciaEntregaRepository
    actor Gestor

    Equipe->>API: POST /etapas/{id}/entrega
    API->>Ent: registrar(etapa, dados)
    Ent->>Ent: salvar entrega/evidências
    Ent-->>API: entrega registrada

    Equipe->>API: POST .../entrega/evidencias
    API->>Ent: adicionarEvidencias
    Ent->>Evid: save(arquivos)

    Gestor->>API: PATCH .../entrega/aprovacao
    API->>Ent: aprovar(etapa)
    Ent->>Tarefa: consultar tarefas da etapa
    Tarefa-->>Ent: estados das tarefas
    alt Todas concluídas
        Ent->>Ent: atualizar status da entrega
        Ent-->>API: entrega aprovada
    else Existe tarefa pendente
        Ent-->>API: aprovação rejeitada
    end
```

### Geração de relatórios e exportação

```mermaid
sequenceDiagram
    actor Usuario
    participant UI as RelatoriosBean
    participant API as GestaoObraApiController
    participant Rel as RelatorioService
    participant Exp as RelatorioExportService
    participant Repos as Repositories JPA

    Usuario->>UI: selecionar obra/versão/formato
    UI->>API: GET /obras/{id}/relatorios/{tipo}
    API->>Rel: calcular relatório
    Rel->>Repos: carregar orçamento, itens, custos, tarefas e entregas
    Repos-->>Rel: dados consolidados
    Rel-->>API: resposta JSON

    opt PDF ou XLSX
        API->>Exp: exportar(dados, formato)
        Exp-->>API: bytes do arquivo
        API-->>UI: attachment PDF/XLSX
    end

    API-->>UI: conteúdo JSON ou arquivo
    UI-->>Usuario: visualizar/baixar
```

### Fluxo de uma tela JSF operacional

```mermaid
sequenceDiagram
    actor Usuario
    participant XHTML as Tela XHTML / PrimeFaces
    participant Bean as Bean CDI
    participant API as REST /api/v1
    participant Sec as Spring Security
    participant Service as Service
    participant JPA as Repositories JPA

    Usuario->>XHTML: executar ação
    XHTML->>Bean: chamar método do bean
    Bean->>API: requisição HTTP protegida
    API->>Sec: validar JWT/cookie e autorização
    Sec-->>API: identidade e autoridade
    API->>Service: executar caso de uso
    Service->>JPA: consultar/persistir dados
    JPA-->>Service: resultado
    Service-->>API: resposta/erro
    API-->>Bean: JSON
    Bean-->>XHTML: atualizar modelo e componentes
    XHTML-->>Usuario: resultado visual
```

## Estrutura do projeto

```text
src/
├── main/
│   ├── java/com/example/demo/
│   │   ├── beans/          # Beans CDI usados pelas telas XHTML
│   │   ├── config/         # Segurança, JWT e configuração da aplicação
│   │   ├── controllers/    # Endpoints REST
│   │   ├── dtos/           # Contratos de entrada e saída
│   │   ├── models/         # Entidades JPA e enums
│   │   ├── repositories/   # Spring Data JPA
│   │   └── services/       # Regras de negócio e exportação
│   ├── resources/          # application.properties/yaml
│   └── webapp/             # Páginas XHTML e recursos JSF
└── test/java/com/example/demo/
    ├── controllers/        # Testes de controllers
    ├── services/impl/      # Evidências, etapas, relatórios e serviços
    └── biologia/           # Testes do módulo demonstrativo
```

Entidades centrais:

- `Obra`, `Etapa`, `Tarefa`, `Entrega`
- `Orcamento`, `ItemOrcamento`
- `LancamentoCusto`, `EvidenciaPagamento`, `EvidenciaEntrega`
- `Insumo`, `Fornecedor`, `HistoricoPrecoInsumo`
- `Usuario`, `Auditoria`, `DocObra`
- `Conversa`, `Mensagem`, `Livro`, `Vinho`, `Aluno`

## Pré-requisitos

- JDK 26
- Maven 3.9+ ou Maven Wrapper
- Docker Desktop, opcional para PostgreSQL/container
- PostgreSQL, ou variável `DATASOURCE_URL` apontando para outro banco suportado

## Configuração

### Banco de dados padrão

O `application.properties` usa PostgreSQL local:

```properties
spring.datasource.url=${DATASOURCE_URL:jdbc:postgresql://localhost:5432/productsDB}
spring.datasource.username=${DATASOURCE_USERNAME:admin}
spring.datasource.password=${DATASOURCE_PASSWORD:admin}
spring.jpa.hibernate.ddl-auto=update
server.port=${PORT:8080}
```

### Variáveis de segurança e autenticação

Defina pelo menos um segredo JWT com 32 bytes ou mais:

```powershell
$env:API_SECURITY_TOKEN_SECRET="substitua-por-uma-chave-secreta-com-32-bytes-ou-mais"
```

Variáveis suportadas pelo código incluem:

- `API_SECURITY_TOKEN_SECRET`: segredo de assinatura dos JWT.
- `ADMIN_USERNAME` e `ADMIN_PASSWORD`: usuário administrativo da configuração Spring.
- `APP_BOOTSTRAP_USER_EMAIL`: e-mail do usuário inicial criado no container.
- `APP_BOOTSTRAP_USER_NAME`: nome do usuário inicial.
- `APP_BOOTSTRAP_USER_PASSWORD_HASH`: hash BCrypt da senha inicial.
- `APP_BOOTSTRAP_USER_ROLE`: papel inicial, por exemplo `ADMIN`.
- `APP_BOOTSTRAP_USER_PHONE`: telefone opcional.
- `DATASOURCE_URL`, `DATASOURCE_USERNAME`, `DATASOURCE_PASSWORD`.
- `PORT`: porta HTTP da aplicação.

O usuário inicial de bootstrap só é criado na inicialização quando o e-mail ainda não existe.

## Como executar

### PostgreSQL local com Docker Compose

Na raiz do projeto:

```powershell
docker compose up -d postgres
```

Credenciais padrão criadas pelo Compose:

- banco: `productsDB`
- usuário: `admin`
- senha: `admin`
- porta: `5432`

### Executar com Maven Wrapper

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

PowerShell, usando um banco/configuração alternativa:

```powershell
$env:DATASOURCE_URL="jdbc:postgresql://localhost:5432/productsDB"
$env:DATASOURCE_USERNAME="admin"
$env:DATASOURCE_PASSWORD="admin"
$env:API_SECURITY_TOKEN_SECRET="chave-secreta-local-com-pelo-menos-32-bytes"
.\mvnw.cmd spring-boot:run
```

Aplicação disponível em `http://localhost:8080` por padrão.

### Gerar o WAR

```powershell
.\mvnw.cmd clean package
```

O artefato gerado será `target/demo.war`.

Para executar diretamente:

```powershell
java -jar target/demo.war
```

## Docker e Docker Compose

O `Dockerfile` usa uma imagem Maven com JDK 26 para compilar o WAR e Eclipse Temurin 26 JRE para executá-lo.

```powershell
docker build -t demo-gestao-obras .
docker run --rm -p 10000:10000 `
  -e PORT=10000 `
  -e DATASOURCE_URL="jdbc:postgresql://host.docker.internal:5432/productsDB" `
  -e DATASOURCE_USERNAME="admin" `
  -e DATASOURCE_PASSWORD="admin" `
  -e API_SECURITY_TOKEN_SECRET="chave-secreta-local-com-pelo-menos-32-bytes" `
  demo-gestao-obras
```

A imagem expõe a porta `10000`; configure `PORT=10000` para combinar com a porta exposta.

## Testes

Executar toda a suíte:

```powershell
.\mvnw.cmd test
```

Os testes cobrem, entre outros cenários:

- autenticação e cadastro;
- evidências de pagamento e entrega;
- etapas e reordenação;
- cálculos e exportação de relatórios;
- catálogo de livros;
- controller de vinhos;
- inicialização da aplicação;
- módulo de espécies demonstrativo.

Relatórios Surefire ficam em `target/surefire-reports`.

## Regras importantes

- Quantidades e valores devem ser positivos.
- Itens não podem ser adicionados a uma versão congelada.
- Para revisar um orçamento congelado, cria-se uma nova versão.
- Lançamentos iniciam como `PENDENTE`; somente `VALIDADO` integra o custo realizado.
- Uma entrega só pode ser aprovada quando todas as tarefas da etapa estão concluídas.
- Cadastros removidos usam exclusão lógica.
- A documentação da API está em [`API.md`](API.md).

