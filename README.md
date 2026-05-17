# JDBC, ORM, JPA e Hibernate

# Persistência de Dados
Persistência é salvar dados permanentemente para que continuem existindo mesmo após o programa fechar.

Exemplo:
- salvar usuários;
- salvar pedidos;
- salvar produtos no banco.

---

# JDBC
JDBC é a API padrão do Java para conversar com o banco de dados.

Com JDBC:
- você abre conexão;
- escreve SQL manualmente;
- executa comandos;
- recebe resultados.

Problema:
- muito código repetitivo e manual.

---

# ORM (Object Relational Mapping)
ORM é o conceito de transformar:
- objetos Java ↔ tabelas do banco.

Mapeamentos:
- classe → tabela
- atributo → coluna
- objeto → linha da tabela

Objetivo:
- aproximar orientação a objetos do banco relacional.

---

# JPA (Java Persistence API)
JPA é uma especificação do Java para persistência de dados.

Ela define:
- regras;
- interfaces;
- anotações;
- padrão de funcionamento.

Importante:
- JPA não implementa nada;
- ela apenas define como persistência deve funcionar.

---

# Hibernate
Hibernate é um framework ORM que implementa a JPA.

Responsável por:
- gerar SQL;
- salvar objetos;
- buscar dados;
- atualizar registros;
- remover registros.

Ele automatiza persistência usando JDBC internamente.

---

# Relação entre eles

```txt
Java
 ↓
JPA (regras)
 ↓
Hibernate (implementação)
 ↓
JDBC (conexão SQL)
 ↓
Banco de Dados
```

---

# Entity
Entity é uma classe Java que representa uma tabela do banco.

Cada objeto:
- representa uma linha da tabela.

---

# EntityManager
Principal interface da JPA.

Responsável por:
- salvar;
- buscar;
- atualizar;
- remover entidades.

---

# Relacionamentos
Representam ligações entre entidades.

Exemplos:
- cliente possui pedidos;
- pedido possui produtos.

Tipos principais:
- OneToOne
- OneToMany
- ManyToOne
- ManyToMany

---

# JPQL
JPQL é a linguagem de consulta da JPA.

Diferença:
- consulta entidades Java;
- não tabelas diretamente.

---

# persistence.xml
Arquivo de configuração da JPA.

Define:
- banco;
- usuário;
- senha;
- provedor;
- entidades.

---

# Maven
Maven é uma ferramenta que gerencia projetos Java.

Funções:
- baixar dependências;
- compilar projeto;
- gerar build;
- organizar bibliotecas.

---

# pom.xml
Arquivo principal do Maven.

Define:
- dependências;
- plugins;
- configurações do projeto.

---

# Dependências
Bibliotecas externas usadas no projeto.

Exemplos:
- Hibernate
- Spring Boot
- MySQL Driver

---
