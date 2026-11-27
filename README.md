<p align="center">
  <img src="cinemach/src/main/resources/static/img/cinematchlogo1-removebg-preview%20%281%29.png" alt="CineMatch" width="220">
</p>

<h1 align="center">CineMatch</h1>

<p align="center"><strong>Filmes, Conexões, Diversão.</strong></p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=syijcvS1PBU">🎥 Vídeo de demonstração</a>
</p>

---

## Sobre o projeto

O **CineMatch** é uma rede social de filmes inspirada em aplicativos de relacionamento. O usuário descobre filmes, indica o que curtiu e encontra pessoas com gostos parecidos, formando "matches" a partir dos filmes em comum.

O projeto nasceu de um problema comum: com tantos títulos nos streamings, escolher o que assistir vira uma tarefa cansativa. O CineMatch transforma essa escolha em uma experiência rápida, social e divertida.

> Projeto integrador do 4º semestre de Engenharia de Software da UNICEPLAC, desenvolvido pela equipe **Predestinados**.

## O que o sistema inclui

- **Autenticação e controle de acesso** com Spring Security, restringindo as rotas a usuários autenticados.
- **Busca de filmes por título** e listagem dinâmica de filmes na página inicial.
- **Integração com a API do IMDb** para dados dos filmes.
- **Sistema de match** entre usuários com gostos em comum.
- **Chat em tempo real** entre usuários.
- **API REST** em Java com Spring Boot.

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| Backend | Java, Spring Boot, Spring Security, Spring Data JPA |
| Banco de dados | MySQL |
| Frontend | HTML, CSS, JavaScript |
| Integração | API do IMDb |
| Ferramentas | Git e GitHub, Figma, VS Code, Postman |
| Metodologia | Scrum |

## Arquitetura

O backend segue uma arquitetura em camadas:

- `controller/`: mapeia as rotas e faz as validações iniciais.
- `service/`: concentra as regras de negócio.
- `repository/`: acesso ao banco de dados via JPA.
- `model/`: entidades do domínio (usuário, filme, etc.).

## Estrutura do repositório

```text
cinemach/
├── src/main/java/...        # Código Java (controller, service, repository, model)
├── src/main/resources/
│   ├── static/              # CSS, JavaScript e imagens
│   └── application.properties
└── pom.xml                  # [ou build.gradle: confirmar]
```

## Como rodar

### Pré-requisitos

- Java [versão] ou superior
- [Maven ou Gradle]
- MySQL [versão]
- Chave de acesso da API do IMDb [confirmar como obter]

### Passo a passo

1. Clone o repositório:

   ```bash
   git clone [URL do repositório]
   cd [pasta do projeto]
   ```

2. Crie o banco de dados no MySQL:

   ```sql
   CREATE DATABASE [nome_do_banco];
   ```

3. Configure o `application.properties` com os dados do banco e da API:

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/[nome_do_banco]
   spring.datasource.username=[usuario]
   spring.datasource.password=[senha]
   ```

4. Execute a aplicação:

   ```bash
   [./mvnw spring-boot:run  ou  ./gradlew bootRun]
   ```

5. Acesse em `http://localhost:[porta]`.

## Equipe Predestinados

| Integrante | Função |
| --- | --- |
| Thiago Henrikeh Evaristo de Faria | Desenvolvedor |
| João Pedro Frazão Silva | Desenvolvedor |
| Samuel Monteiro | Analista de Requisitos |
| Marcelo de Jesus Pereira da Silva Neto | Gerente de Projeto |
| César Augusto Rodrigues Santos | Documentação |
| Ícaro Lustosa de Carvalho | Documentação |

**Orientação:** Prof. Geovane da Costa Oliveira · UNICEPLAC, Engenharia de Software, 2025
