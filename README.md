<h1 align="center">🍽️ GastroHub</h1>
<p align="center">Usuários, endereços e autenticação para uma plataforma de restaurantes.</p>
<p align="center">
  <img src="https://img.shields.io/badge/Java-21-2563EB?style=flat-square" alt="Java: 21">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.2.12-0F766E?style=flat-square" alt="Spring Boot: 3.2.12">
  <img src="https://img.shields.io/badge/MySQL-8.0-2563EB?style=flat-square" alt="MySQL: 8.0">
  <img src="https://img.shields.io/badge/Entrega-FIAP%20%C2%B7%20Fase%201-475569?style=flat-square" alt="Entrega: FIAP · Fase 1">
</p>

<p align="center"><a href="#visão-geral">Visão geral</a> · <a href="#arquitetura">Arquitetura</a> · <a href="#como-executar">Execução</a> · <a href="#endpoints">API</a> · <a href="#testes">Testes</a></p>

---

## Visão geral

Backend desenvolvido em equipe para o **Tech Challenge Fase 1 da FIAP**, na pós-graduação em Arquitetura e Desenvolvimento Java.

A entrega concentra o gerenciamento de usuários e endereços, autenticação JWT, validações e documentação da API. Pedidos, cardápio e operação de restaurantes fazem parte da visão de evolução do produto.

## Funcionalidades

- Cadastro de usuários com perfis de cliente e dono de restaurante.
- Autenticação stateless com JWT e hash de senhas com BCrypt.
- Consulta paginada, busca por nome, atualização e remoção de usuários.
- CRUD de endereços vinculados a usuários.
- Validação de unicidade de e-mail e login.
- Respostas de erro com `ProblemDetail`.
- Migrations Flyway, Swagger/OpenAPI e collection Postman.
- Notificação por e-mail após criação de usuário, por evento da aplicação.

## Arquitetura

O código é organizado por domínio, com responsabilidades compartilhadas em `config` e `infra`.

| Módulo | Responsabilidade |
| --- | --- |
| `user` | Cadastro, consultas, autenticação, eventos e validações de usuários. |
| `address` | Endereços, DTOs e operações de persistência. |
| `notification` | Listener de evento e serviços de envio de e-mail. |
| `health` | Endpoint `/ping`. |
| `infra` | Segurança, filtros JWT e tratamento de exceções. |
| `config` | Configuração transversal da aplicação. |

Os serviços separam comandos e consultas por interfaces (**CQRS-lite**, sem bancos separados). MapStruct faz o mapeamento de DTOs, e as regras de unicidade usam **Strategy**. A notificação usa eventos internos do Spring; não há broker de mensageria neste fluxo.

## Tecnologias

| Tecnologia | Versão / uso |
| --- | --- |
| Java / Spring Boot | 21 / 3.2.12 |
| MySQL / Flyway | Banco 8.0 e evolução de schema |
| Spring Data JPA / Hibernate | Persistência relacional |
| Spring Security / JWT | Autenticação e perfis de acesso |
| SpringDoc | 2.3.0 |
| MapStruct / Lombok | Mapeamento e apoio ao desenvolvimento |
| JUnit / Mockito / MockMvc | Testes unitários e de integração |
| Docker Compose / Maven Wrapper | Execução e build |

## Como executar

### Com Docker Compose

Pré-requisitos: Git e Docker com Compose.

```bash
git clone https://github.com/vineog23-boop/gastrohub.git
cd gastrohub
```

Crie um `.env` local na raiz, usando `.env.example` como referência:

```dotenv
DB_ROOT_PASSWORD=defina_uma_senha_local
DB_NAME=gastro_hub_db
DB_USER=gastro
DB_PASSWORD=defina_outra_senha_local
DB_PORT=3306
MAIL_USER=seu_email
MAIL_PASSWORD=sua_senha_de_app
JWT_SECRET=sua_chave_secreta_para_desenvolvimento
JWT_EXPIRATION=86400000
```

Substitua os valores demonstrativos pelas configurações locais. Configure uma chave JWT compatível com o provedor da aplicação e credenciais SMTP para testar notificações.

```bash
docker compose up --build
```

| Serviço | Endereço |
| --- | --- |
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| MySQL visto pela máquina | `localhost:3309` |
| MySQL visto pelo container da aplicação | `mysql:3306` |

A porta `DB_PORT=3306` é a interna do MySQL; o Compose publica a porta **3309** na máquina. O volume `mysql_data` preserva os dados do banco.

### Aplicação fora do Docker

Com **JDK 21**, inicie apenas o banco:

```bash
docker compose up mysql -d
```

Configure no ambiente da aplicação `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` e `SPRING_DATASOURCE_PASSWORD` de acordo com o banco criado. Use a URL `jdbc:mysql://localhost:3309/gastro_hub_db` e informe também `MAIL_USER`, `MAIL_PASSWORD`, `JWT_SECRET` e `JWT_EXPIRATION`.

O arquivo `.env` é consumido pelo Compose; ele não é carregado automaticamente pelo Maven.

```bash
bash ./mvnw spring-boot:run
```

No Windows: `.\mvnw.cmd spring-boot:run`.

O repositório contém `application.properties` e `application.yml`, com diferenças na configuração de JPA. Consolidar esses arquivos e padronizar Flyway como responsável pelo schema é uma melhoria pendente.

## Endpoints

| Método | Path | Descrição | Auth |
| --- | --- | --- | --- |
| GET | `/ping` | Health check da API | Público |
| POST | `/api/v1/users` | Cria um usuário | Público |
| GET | `/api/v1/users` | Lista usuários com paginação | Público |
| GET | `/api/v1/users/{id}` | Busca usuário por ID | Público |
| GET | `/api/v1/users/search?nome={nome}` | Busca usuários por nome | Público |
| PUT | `/api/v1/users/{id}` | Atualiza dados do usuário | Bearer JWT (`ROLE_CLIENTE` ou `ROLE_DONO_RESTAURANTE`) |
| DELETE | `/api/v1/users/{id}` | Remove usuário | Bearer JWT (`ROLE_DONO_RESTAURANTE`) |
| POST | `/api/v1/auth/login` | Autentica usuário e retorna token JWT | Público |
| PATCH | `/api/v1/auth/password/{userID}` | Troca de senha | Público |
| POST | `/api/v1/address` | Cria endereço para o usuário autenticado | Bearer JWT |
| GET | `/api/v1/address` | Lista endereços | Bearer JWT |
| GET | `/api/v1/address/{id}` | Busca endereço por ID | Bearer JWT |
| PUT | `/api/v1/address/{id}` | Atualiza endereço | Bearer JWT |
| DELETE | `/api/v1/address/{id}` | Remove endereço | Bearer JWT |

A tabela descreve as regras configuradas atualmente. Em especial, a troca de senha está sob o caminho público `/api/v1/auth/**`; revisar seu contrato de autorização é uma pendência antes de uso fora do contexto acadêmico.

## Documentação da API

Use o Swagger para consultar corpos de requisição, respostas e exemplos de erro. A collection está em [GastroHub.postman_collection.json](GastroHub.postman_collection.json).

Os erros de negócio incluem tipo, título, status, detalhe, instância, código e timestamp. A documentação interativa é a referência dos contratos para cada operação.

## Testes

```bash
bash ./mvnw test
```

No Windows: `.\mvnw.cmd test`. Para uma classe específica:

```bash
bash ./mvnw test -Dtest=UserServiceImplTest
```

O código versionado possui **23 cenários unitários** em services/validators e **6 testes com contexto Spring**, incluindo 5 cenários em `ApiIntegrationTest`. Os testes de integração usam H2. Essa contagem descreve a suíte; o resultado de execução deve ser consultado no build, não inferido a partir do README.

## Próximos passos

- Consolidar configurações locais e de container.
- Ampliar os testes de autorização, endereços e notificações.
- Revisar a proteção da troca de senha.
- Evoluir o domínio de restaurantes conforme os requisitos das próximas fases.

## Equipe e contexto

João Marcos · Felipe Scholl · Rafael Soares · Gabriel Ribeiro · Vinícius Oliveira.

Este repositório integra o portfólio de Vinícius e preserva a autoria coletiva. O projeto de origem está em [Joaomacosdev/gastrohub](https://github.com/Joaomacosdev/gastrohub).

Os documentos [PLANEJAMENTO.md](PLANEJAMENTO.md) e [DECISOES_ARQUITETURAIS.md](DECISOES_ARQUITETURAIS.md) preservam registros históricos de abril de 2026. Consulte este README para o estado atual.

## Licença

Consulte [LICENSE](LICENSE).
