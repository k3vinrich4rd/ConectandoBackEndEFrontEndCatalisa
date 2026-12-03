# Conectando Back-end e Front-end (Catalisa)
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Consumindo uma API criada com a linguagem Java utilizando Visual Studio Code. 

## O que pratiquei aqui
- API Java com `UsuarioController` e `EnderecoController` consumida por um front em HTML + JavaScript puro (`FrontEnd/`)
- Entidades `UsuarioModel` e `EnderecoModel` com enum de tipo de endereço (residencial/comercial)
- Perfis Spring: `dev` (PostgreSQL) e `test` (H2 em arquivo, com console)

## Stack
- Back-end: Java 11 · Spring Boot 2.7.4 · JPA · Bean Validation · PostgreSQL / H2 · Lombok · Maven
- Front-end: HTML e JavaScript (`FrontEnd/js`)

## Como rodar
Back-end (perfil `dev` pede PostgreSQL em `localhost:5432`, banco `backendfrontend`; o perfil `test` usa H2):
```bash
cd BackEnd
./mvnw spring-boot:run
```
Depois abra `FrontEnd/index.html` no navegador.

## Por onde começar a ler
- [`BackEnd/src/main/java/com/example/backEnd/controller/UsuarioController.java`](BackEnd/src/main/java/com/example/backEnd/controller/UsuarioController.java) — API de usuários
- [`FrontEnd/js/usuario.js`](FrontEnd/js/usuario.js) — chamadas do front à API
- [`FrontEnd/index.html`](FrontEnd/index.html) — tela inicial

## O que eu faria diferente hoje
- Configurar CORS de forma explícita e consumir a API com `fetch` tratando erros e loading.
- Usar DTOs com `record` e não expor a entidade JPA direto na API.
