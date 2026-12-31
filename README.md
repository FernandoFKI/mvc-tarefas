# mvc-tarefas

Lista de tarefas em Node.js com Express, EJS e MySQL, organizada no padrão MVC. Foi um trabalho do curso técnico de Informática para Internet (ITB Brasílio Flores de Azevedo), em abril de 2026.

## O que faz

- Lista as tarefas ativas, com nome, prazo e situação (Cancelada, Pendente, Iniciada, Finalizada ou Atrasada)
- Cadastra e edita tarefas no mesmo formulário
- Valida o formulário com `express-validator`: nome entre 5 e 45 caracteres, prazo de hoje em diante, situação de 0 a 4
- Exclusão lógica: a tarefa não some do banco, só fica com `status_tarefa = 0` e sai da lista

## Tecnologias

Node.js, Express 4, EJS, mysql2 (pool de conexões com `promise()`), express-validator, Moment.js e dotenv.

## Como rodar

Precisa do Node.js e de um MySQL.

1. Crie o banco rodando `config/script_bd.sql` no MySQL (cria o banco `lista-tarefas` e a tabela `tarefas`). O `config/script_clever.txt` tem só a tabela e alguns dados, pra colar num banco que já existe (foi usado no Clever Cloud).
2. Crie um arquivo `.env` na raiz (ele está no `.gitignore`) com:

   ```
   APP_PORT=3000
   DB_HOST=localhost
   DB_PORT=3306
   DB_USER=root
   DB_PASSWORD=
   DB_NAME=lista-tarefas
   ```

3. Instale e rode:

   ```bash
   npm install
   node app.js
   ```

4. Abra `http://localhost:3000`.

## Rotas

| Método | Rota | O que faz |
| --- | --- | --- |
| GET | `/` | lista as tarefas ativas |
| GET | `/nova-tarefa` | formulário de cadastro |
| GET | `/editar?id=N` | formulário de edição |
| POST | `/nova-tarefa` | salva (cadastro ou edição) |
| GET | `/excluir-logico?id=N` | exclusão lógica |
| GET | `/teste-create`, `/teste-delete`, `/teste-delete-logico` | rotas de teste da aula (insert direto, delete físico do id 4, delete lógico do id 3) |

## Estrutura

```text
app.js                  sobe o Express e liga as rotas
app/routes/router.js    rotas e regras de validação
app/models/             consultas SQL (findAll, findById, create, update, deleteLogical, deletePhysical)
app/controllers/        vazio por enquanto (a lógica ficou nas rotas)
app/views/pages/        index.ejs (lista) e cadastro.ejs (formulário)
config/                 pool de conexão e scripts do banco
```

## O que eu aprendi

- Separar model, rotas e views, e por que o SQL fica no model
- Usar `?` nas consultas (consulta parametrizada) em vez de juntar texto
- Validar no servidor com `express-validator` e devolver o formulário preenchido com os erros
- A diferença entre exclusão lógica e física

## Limitações conhecidas

- Excluir e as rotas `/teste-*` são `GET`, então qualquer link ou robô que abrir o endereço apaga ou cria dado. O certo é `POST` com confirmação, e as rotas de teste não deveriam ir pro ar.
- Erros só vão pro `console.log`: a página fica carregando se o banco cair.
- Não tem testes automáticos.

## Autor

João Fernando ([@FernandoFKI](https://github.com/FernandoFKI)).
