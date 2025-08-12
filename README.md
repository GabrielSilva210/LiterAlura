📚 Literalura – Biblioteca Digital Interativa
Aplicação Java para busca, gerenciamento e análise de livros e autores utilizando a API Gutendex e persistência de dados com Spring Boot + JPA.

🚀 Tecnologias Utilizadas
Java ☕

Spring Boot 🌱

Spring Data JPA / Hibernate 🗄️

PostgreSQL 🐘

API Gutendex 🌍

✨ Recursos do Sistema
🔍 Pesquisa de livros por título diretamente na API Gutendex

📝 Cadastro automático dos resultados no banco de dados

📜 Listagem de livros e autores salvos

📅 Filtro de autores vivos em um ano específico

🌐 Pesquisa por idioma dos livros

📊 Estatísticas sobre livros e autores cadastrados

🏆 Top 10 livros mais baixados

🛠️ Como Executar o Projeto
Clonar o repositório

bash
git clone git@github.com:seuusuario/literalura.git
cd literalura
Configurar o banco de dados no arquivo application.properties:

properties

spring.application.name=literalura
spring.datasource.url=jdbc:postgresql://${DB_HOST}/literalura
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=org.postgresql.Driver
hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update
Rodar a aplicação

bash
```mvn spring-boot:run```

🏛️ Estrutura do Sistema

Principal

Classe responsável por gerenciar o fluxo da aplicação e interações do usuário.
Funções principais:

Exibe o menu de opções

Recebe entradas do usuário

Faz chamadas para a API Gutendex

Persiste dados no banco

Executa consultas e estatísticas

Book
Representa um livro na aplicação.

Armazena título, autores, idiomas e número de downloads

Relaciona-se com Person (autores)

Protege contra duplicidade de títulos

Contém método toString() para exibição formatada

Person
Representa um autor.

Nome, ano de nascimento e falecimento

Associação com livro (Book)

Métodos de formatação para indicar se o autor está vivo ou não

BookRepository
Interface para manipulação de dados dos livros no banco.

Busca por título

Pesquisa por idioma

Retorna top 10 por downloads

PersonRepository
Interface para manipulação de dados dos autores.

Busca por nome

Filtra autores vivos em um ano específico

Lista autores em ordem alfabética

📞 Contato

Gabriel Silva

📧 gabrielgtsgoncalves@gmail.com

🌐 https://www.linkedin.com/in/gabriel-gon%C3%A7alves-2337b526a/

