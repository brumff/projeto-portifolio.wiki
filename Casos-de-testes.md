# Caso de Teste

Baseado na ISO-29119-3.

---

## Caso de Teste 1

**Título:** Cadastrar usuário com sucesso com nome, e-mail e senha válidas  
**Prioridade:** Baixa  
**Rastreabilidade:** US01  
**Pré-Condições:** O e-mail informado não deve existir no banco de dados.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de cadastro de usuário.     | Tela de cadastro é apresentada                                    |
| Passo 2 | Preencher os campos com os dados válidos.              | N/A                                                                |
| Passo 3 | Clicar no botão "Cadastrar".                           | Exibir mensagem de sucesso que o usuário foi criado com sucesso   |

**Pós-Condições:** O novo usuário deve estar registrado no banco de dados.

---

## Caso de Teste 2

**Título:** Cadastrar usuário com falha deixando campo com nome, e-mail e senha vazios.  
**Prioridade:** Baixa  
**Rastreabilidade:** US01  
**Pré-Condições:** *(nenhuma)*

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de cadastro de usuário.     | Tela de cadastro é apresentada                                    |
| Passo 2 | Deixar todos os campos vazios.                         | N/A                                                                |
| Passo 3 | Clicar no botão "Cadastrar".                           | Exibir mensagem de erro que os campos são obrigatórios e o cadastro não é realizado. |

**Pós-Condições:** Nenhum novo registro de usuário deve ser criado.

---

## Caso de Teste 3

**Título:** Cadastrar usuário com falha informando e-mail já cadastrado no sistema  
**Prioridade:** Baixa  
**Rastreabilidade:** US01  
**Pré-Condições:** O e-mail já deve estar cadastrado no sistema.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de cadastro de usuário.     | Tela de cadastro é apresentada                                    |
| Passo 2 | Preencho os campos, e-mail já deve estar cadastrado no sistema. | N/A                                                        |
| Passo 3 | Clicar no botão "Cadastrar".                           | Exibir mensagem de erro informando que o e-mail já está cadastrado e o cadastro não é realizado. |

**Pós-Condições:** Nenhum novo registro de usuário deve ser criado.

---

## Caso de Teste 4

**Título:** Realizar login credenciais válidas.  
**Prioridade:** Baixa  
**Rastreabilidade:** US02  
**Pré-Condições:** O usuário já está cadastrado no sistema com e-mail e senha válidos.

**Passos:**

| Passo   | Ação                                      | Resultados Esperados                                               |
|---------|-------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de login.      | Tela de login é apresentada                                       |
| Passo 2 | Preencher os campos com e-mail e senha válidos. | N/A                                                           |
| Passo 3 | Clicar no botão "Entrar".                 | Exibir mensagem de sucesso e deve ser redirecionado para listagem de livros. |

**Pós-Condições:** *(nenhuma)*

---

## Caso de Teste 5

**Título:** Realizar login com e-mail e senha não cadastrados no sistema.  
**Prioridade:** Baixa  
**Rastreabilidade:** US02  
**Pré-Condições:** Informar e-mail e senha não cadastrados no sistema.

**Passos:**

| Passo   | Ação                                      | Resultados Esperados                                               |
|---------|-------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de login.      | Tela de login é apresentada                                       |
| Passo 2 | Preencher os campos com e-mail e senha não cadastrados no sistema. | N/A                                                           |
| Passo 3 | Clicar no botão "Entrar".                 | Exibir mensagem de erro e não é realizado login.                  |

**Pós-Condições:** O usuário permanece na tela de login.

---

## Caso de Teste 6

**Título:** Tentar realizar login não informando e-mail e senha.  
**Prioridade:** Baixa  
**Rastreabilidade:** US02  
**Pré-Condições:** *(nenhuma)*

**Passos:**

| Passo   | Ação                                      | Resultados Esperados                                               |
|---------|-------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de login.      | Tela de login é apresentada                                       |
| Passo 2 | Deixar todos os campos vazios.            | N/A                                                                |
| Passo 3 | Clicar no botão "Entrar".                 | Exibir mensagem de erro e não é realizado login.                  |

**Pós-Condições:** O usuário permanece na tela de login.

---

## Caso de Teste 7

**Título:** Realizar cadastro dos livros preenchendo os campos de cadastro corretamente.  
**Prioridade:** Baixa  
**Rastreabilidade:** US03  
**Pré-Condições:** O usuário está logado no sistema.

**Passos:**

| Passo   | Ação                                      | Resultados Esperados                                               |
|---------|-------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de cadastro de livros. | Tela de cadastro de livros é apresentada.                  |
| Passo 2 | Preencher todos os campos obrigatórios com dados válidos. | N/A                                                           |
| Passo 3 | Clicar no botão "Cadastrar".              | Exibir mensagem de sucesso.                                       |

---

## Caso de Teste 8

**Título:** Realizar cadastro do livro sem estar logado no sistema.  
**Prioridade:** Baixa  
**Rastreabilidade:** US03  
**Pré-Condições:** JWT de autenticação não é informado.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar diretamente a tela ou endpoint de cadastro de livros. | N/A                                                        |
| Passo 2 | Preencher todos os campos obrigatórios com dados válidos. | N/A                                                           |
| Passo 3 | Clicar no botão "Cadastrar".                           | Exibir mensagem de erro e cadastro do livro não é realizado.      |

**Pós-Condições:** Nenhum livro deve ser registrado.

---

## Caso de Teste 9

**Título:** Tentar realizar o cadastro do livro sem preencher campos.  
**Prioridade:** Baixa  
**Rastreabilidade:** US03  
**Pré-Condições:** O usuário está logado.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de cadastro de livros.      | Tela de cadastro de livros é apresentada                          |
| Passo 2 | Deixar todos os campos em branco.                      | N/A                                                                |
| Passo 3 | Clicar no botão "Cadastrar".                           | Exibir mensagem de erro e cadastro do livro não é realizado.      |

**Pós-Condições:** Nenhum livro deve ser registrado.

---

## Caso de Teste 10

**Título:** Listar livros que o usuário cadastrou.  
**Prioridade:** Baixa  
**Rastreabilidade:** US04  
**Pré-Condições:** O usuário está logado e possui livros cadastrados.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de listagem de livros.      | Visualizar os livros cadastrados.                                 |

**Pós-Condições:** *(nenhuma)*

---

## Caso de Teste 11

**Título:** Tentar verificar a listagem sem estar logado.  
**Prioridade:** Baixa  
**Rastreabilidade:** US04  
**Pré-Condições:** O usuário não está logado.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de listagem de livros.      | Apresenta mensagem de erro e não é apresentada a listagem.        |

**Pós-Condições:** Nenhuma informação de livros deve ser exibida.

---

## Caso de Teste 12

**Título:** Atualizar status página da leitura com usuário logado.  
**Prioridade:** Baixa  
**Rastreabilidade:** US05  
**Pré-Condições:** O usuário está logado e possui um livro cadastrado.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de atualização de leitura.  | Tela de leitura é apresentada.                                    |
| Passo 2 | Informar a nova página.                                | N/A                                                                |
| Passo 3 | Clicar no botão "Cadastrar".                           | Apresenta mensagem de sucesso e a página é atualizada.            |

**Pós-Condições:** O status da leitura do livro deve refletir a nova página informada.

---

## Caso de Teste 13

**Título:** Atualizar status página da leitura sem usuário logado.  
**Prioridade:** Baixa  
**Rastreabilidade:** US05  
**Pré-Condições:** O usuário não está logado.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de atualização de leitura.  | Tela de leitura é apresentada.                                    |
| Passo 2 | Informar a nova página.                                | N/A                                                                |
| Passo 3 | Clicar no botão "Cadastrar".                           | Apresenta mensagem de erro e não é realizada atualização.         |

**Pós-Condições:** Nenhuma alteração deve ser feita no status da leitura.

---

## Caso de Teste 14

**Título:** Atualizar status página da leitura sem preencher campos.  
**Prioridade:** Baixa  
**Rastreabilidade:** US05  
**Pré-Condições:** O usuário está logado.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de atualização de leitura.  | Tela de leitura é apresentada.                                    |
| Passo 2 | Deixar todos os campos em branco.                      | N/A                                                                |
| Passo 3 | Clicar no botão "Cadastrar".                           | Apresenta mensagem de erro e não é realizada atualização.         |

**Pós-Condições:** Nenhuma alteração deve ser feita no status da leitura.

---

## Caso de Teste 15

**Título:** Consultar status da leitura com usuário logado.  
**Prioridade:** Baixa  
**Rastreabilidade:** US06  
**Pré-Condições:** O usuário está logado e possui livros com status de leitura registrados.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de consultar leitura.       | Tela de leitura é apresentada.                                    |
| Passo 2 | Selecionar ou informar o livro                         | Apresenta o status atual da leitura                               |

**Pós-Condições:** *(nenhuma)*

---

## Caso de Teste 16

**Título:** Consultar status da leitura sem o usuário logado.  
**Prioridade:** Baixa  
**Rastreabilidade:** US06  
**Pré-Condições:** O usuário não está logado.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Tentar acessar a funcionalidade de consulta de leitura.| Apresentar mensagem de erro                                       |

**Pós-Condições:** Nenhuma informação deve ser exibida.

---

## Caso de Teste 17

**Título:** Avaliar livro com nota e informar comentário com usuário logado.  
**Prioridade:** Baixa  
**Rastreabilidade:** US07  
**Pré-Condições:** O usuário está logado.

**Passos:**

| Passo   | Ação                                                   | Resultados Esperados                                               |
|---------|--------------------------------------------------------|--------------------------------------------------------------------|
| Passo 1 | Acessar a tela ou endpoint de avaliação de livros.     | Tela de avaliação é apresentada.                                  |
| Passo 2 | Informar a nota e o comentário.                        | N/A                                                                |
| Passo 3 | Clicar em “Enviar avaliação”                           | Apresenta mensagem de sucesso e avaliação é registrada no livro.  |

**Pós-Condições:** A avaliação deve estar associada ao livro e ao usuário.

---

---

> _Material extraído do curso **Liderança em Testes de Software** com Júlio de Lima. Saiba mais em [www.juliodelima.com.br](https://www.juliodelima.com.br)._