# 🧑‍💻 CRUD de Usuários com Node.js, Express e Sequelize

Este é um projeto simples de **Cadastro, Leitura, Atualização e Exclusão (CRUD)** de usuários, desenvolvido em Node.js com o framework Express. Ele utiliza o Sequelize como ORM (Object-Relational Mapper) para interagir com o banco de dados MySQL/MariaDB.

O projeto demonstra a estrutura básica de um backend web com validações simples de formulário e gerenciamento de sessão para mensagens de feedback.

---

## 🛠️ Tecnologias Utilizadas

| Categoria | Tecnologia | Versão |
| :--- | :--- | :--- |
| **Linguagem** | Node.js | 18+ |
| **Framework Web** | Express | 4.18.1 |
| **ORM** | Sequelize | 6.21.2 |
| **Driver DB** | mysql2 | 2.3.3 |
| **Template Engine**| express-handlebars (HBS) | 6.0.6 |
| **Desenvolvimento**| Nodemon | 3.1.11 |
| **Banco de Dados**| MySQL / MariaDB (via XAMPP) | - |

---

## ⚙️ Instruções para Usar o Projeto (Primeira Vez)

Siga estes passos para configurar e iniciar o projeto do zero:

### 1. Pré-requisitos

* **Node.js e NPM:** Instalados na sua máquina.
* **XAMPP:** Instalado para fornecer o ambiente MySQL. 
* **Dependências:** Execute `npm install` no terminal para baixar todos os pacotes.

### 2. Configuração do Banco de Dados (MySQL/XAMPP)

O projeto usa o banco de dados **node\_exemplo**.

1.  **Inicie o XAMPP:** Abra o Painel de Controle do XAMPP e **incialize o Apache e o MySQL** (eles ficarão verdes depois de inicializados).
2.  **Acesse o phpMyAdmin:** Clique em **"Admin"** do módulo MySQL no painel do XAMPP.
3.  **Crie o Banco de Dados:** Dentro do PHPMyAdmin, clique em **"Novo"** no canto esquerdo. Coloque o nome da base de dados como **`node_exemplo`** e clique em **Criar**.
4.  **Importe a Tabela:** Selecione o banco de dados **`node_exemplo`** que você acabou de criar clicando nele. Vá na aba **Importar**.
5.  **Execute o SQL:** Escolha o arquivo **`node_exemplo.sql`** que veio junto do projeto e clique no botão **Executar** abaixo.

**PRONTO!** O banco de dados está inicializado e com a tabela de usuários pronta.

### 3. Execução do Projeto

1.  **Abra o Projeto:** Abra a pasta do projeto no VS Code.
2.  **Abra o Terminal:** Aperte **`CTRL + '`** (aspas simples) para abrir o terminal integrado.
3.  **Inicie o Servidor:**
    * **Com Nodemon (Recomendado):**
        ```bash
        npm run dev
        ```
    * **Alternativa (Node puro):**
        ```bash
        node index.js
        ```
4.  **Acesse no Navegador:**
    Abra o projeto no navegador em: **`http://localhost:3000/`**

---

## 📋 Endpoints e Rotas

A aplicação usa o template engine Handlebars (HBS) para renderizar o frontend a partir do backend.

| Método | Rota | Função |
| :--- | :--- | :--- |
| `GET` | `/` | Página inicial com formulário de cadastro. |
| `POST` | `/cad` | Recebe dados e **cria** um novo usuário no DB após validações. |
| `GET` | `/users` | Lista todos os usuários cadastrados (**Read**). |
| `POST` | `/editar` | Rota para buscar e exibir a página de edição de um usuário específico. |
| `POST` | `/update` | **Atualiza** os dados de um usuário no DB. |
| `POST` | `/del` | **Exclui** um usuário do DB. |