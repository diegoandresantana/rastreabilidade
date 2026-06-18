# Rastreabilidade de Vegetais

Projeto desenvolvido em 2011 em Java voltado ao processo de rastreabilidade de vegetais.

## 👥 Autores

- Diego
- Luiz
- Douglas

## 📋 Descrição do Projeto

Sistema web para gestão e rastreabilidade de vegetais, permitindo o controle completo do ciclo de plantio até a colheita. O sistema gerencia lotes de vegetais, setores de plantio, históricos de operações, produtos, fornecedores, clientes e notas fiscais.

## 🏗️ Estrutura do Projeto

O projeto está dividido em três módulos:

| Módulo | Descrição |
|--------|-----------|
| `rastreabilidade` | Projeto principal com interface ZK Framework |
| `rastreabilidadeBasic` | Módulo básico com entidades e DAOs |
| `rastreabilidadeWeb` | Módulo web complementar |

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Java
- **Framework Web:** ZK Framework (ZUML)
- **Servidor de Aplicação:** Apache Tomcat 6.0
- **Banco de Dados:** PostgreSQL
- **ORM:** Hibernate
- **IDE:** Eclipse
- **JRE:** JRE 6

## 📦 Entidades do Sistema

O sistema gerencia as seguintes entidades:

- **LoteVegetal** - Controle de lotes de vegetais
- **LoteTerra** - Gestão de lotes de terra
- **SetorPlantio** - Setores onde ocorre o plantio
- **Produto** - Cadastro de produtos
- **TipoProduto** - Classificação de produtos
- **UnidadeMedida** - Unidades de medida
- **Historico** - Histórico de operações
- **TipoHistorico** - Tipos de histórico
- **Usuario** - Usuários do sistema
- **Cidade** - Cadastro de cidades
- **Uf** - Unidades federativas
- **Fornecedor** - Fornecedores
- **Cliente** - Clientes
- **NotaItem** - Itens de nota fiscal

## ⚙️ Pré-requisitos

- Java Development Kit (JDK) 6 ou superior
- Apache Tomcat 6.0 ou superior
- PostgreSQL instalado
- Eclipse IDE (recomendado)

## 🗄️ Configuração do Banco de Dados

1. Crie o banco de dados no PostgreSQL:

```sql
CREATE DATABASE rastreabilidade;
```

2. Configure as credenciais no arquivo `hibernate.cfg.xml`:

```xml
<property name="connection.driver_class">org.postgresql.Driver</property>
<property name="connection.url">jdbc:postgresql://localhost:5432/rastreabilidade</property>
<property name="connection.username">postgres</property>
<property name="connection.password">postgres</property>
```

## 🚀 Como Construir e Executar

### No Eclipse:

1. Importe os projetos para o Eclipse
2. Certifique-se de que todas as dependências estão configuradas no `.classpath`
3. Configure o servidor Tomcat no Eclipse
4. Execute o projeto no servidor Tomcat

### Acessando a Aplicação:

Após iniciar o servidor, acesse:
```
http://localhost:8080/rastreabilidade/
```

## 📁 Estrutura de Pacotes

```
src/
├── model/
│   ├── entity/hibernate/    # Entidades JPA/Hibernate
│   ├── dao/                 # Data Access Objects
│   ├── logic/               # Regras de negócio
│   ├── util/                # Utilitários
│   └── exceptions/          # Exceções personalizadas
└── pmcg/
    └── framework/           # Framework interno
```

## 🌐 Interface Web

O sistema utiliza ZK Framework com páginas ZUML (.zul) para interface do usuário, incluindo:

- Login (`login.zul`)
- Página central (`pgCentral.zul`)
- Cadastros e listagens diversos (forms/)

## 📝 Licença

Este projeto foi desenvolvido para fins educacionais/comerciais em 2011.

## 📞 Contato

Para mais informações, entre em contato com os autores.
