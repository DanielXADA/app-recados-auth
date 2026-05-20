# Sistema de Recados (JWT + Docker + PostgreSQL)

Uma aplicação Full-Stack desenvolvida para demonstrar a criação de uma API segura e um Frontend interativo, totalmente orquestrados em contêineres Docker.

## Tecnologias Utilizadas
* **Backend:** Node.js, Express
* **Banco de Dados:** PostgreSQL
* **Segurança:** Autenticação com JWT (JSON Web Token) e Criptografia com Bcrypt
* **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
* **DevOps/Infraestrutura:** Docker, Docker Compose e Nginx

## Como rodar o projeto localmente
1. Clone este repositório.
2. Na raiz do projeto, suba os contêineres com o comando: `docker compose up --build`
3. Acesse o frontend no navegador: `http://localhost:8080`