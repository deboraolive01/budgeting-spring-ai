# 💰 Budgeting - API Inteligente de Controle Financeiro

## 📌 Sobre o projeto

O Budgeting é uma API desenvolvida com Spring Boot e Spring AI para auxiliar no controle de transações financeiras.

A aplicação permite cadastrar e consultar transações financeiras por categoria e também utiliza recursos de Inteligência Artificial para processar comandos de voz relacionados a gastos.

O fluxo de IA permite:

- Receber um arquivo de áudio;
- Transcrever o áudio para texto;
- Utilizar Inteligência Artificial para interpretar o comando;
- Executar funções reais da aplicação através de Tool Calling;
- Criar ou consultar transações financeiras;
- Gerar uma resposta em áudio para o usuário.

## 🚀 Tecnologias utilizadas

- Java 21
- Spring Boot
- Spring AI
- OpenAI
- Spring Data JPA
- Hibernate
- MySQL
- Gradle
- REST API
- Lombok

## 🗂️ Categorias de transações

A aplicação possui categorias para organização das transações:

- GROCERIES - Mercado e compras
- PHARMA - Farmácia
- AUTO - Automóvel
- ENTERTAINMENT - Entretenimento

## ✨ Melhoria implementada

Como evolução do projeto original, foi adicionada uma nova categoria de transação financeira:

`ENTERTAINMENT`

Essa categoria permite classificar gastos relacionados a entretenimento, como cinema, jogos, streaming, shows e outras atividades semelhantes.

A melhoria amplia as possibilidades de organização e consulta das transações financeiras por categoria.

## ⚙️ Como executar o projeto

### Pré-requisitos

Para executar a aplicação, é necessário ter instalado:

- Java 21
- MySQL
- IntelliJ IDEA ou outra IDE compatível
- Uma chave de API da OpenAI

### Configuração do banco de dados

Crie um banco de dados MySQL chamado:

`budgeting`

Configure as informações de conexão no arquivo:

`src/main/resources/application.properties`

Exemplo:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/budgeting
spring.datasource.username=root
spring.datasource.password=SUA_SENHA
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver