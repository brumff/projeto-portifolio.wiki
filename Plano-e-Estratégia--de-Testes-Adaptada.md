# Plano e Estratégia de Testes Adaptada

Baseado na ISO-29119-3.

## 1. Épico e Estimativa Geral de Esforço em Testes

**Gerenciamento de leitura**  
**Esforço:** Médio

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição                     | Esforço |
|--------|-------------------------------|---------|
| US01   | Cadastrar usuário             | Baixo   |
| US02   | Login usuário                 | Baixo   |
| US03   | Cadastro de livros            | Baixo   |
| US04   | Listagem de livros            | Baixo   |
| US05   | Atualização status da leitura| Baixo   |
| US06   | Consultar status da leitura  | Baixo   |
| US07   | Cadastro de avaliações        | Baixo   |
| US08   | Listagem das avaliações       | Baixo   |

## 3. Condições de Teste e Camadas

### US01: Cadastrar usuário

| ID | Condição                                           | Resultado Esperado                                                  | Camada |
|----|----------------------------------------------------|----------------------------------------------------------------------|--------|
| 01 | O usuário fornece nome, e-mail e senha válidos     | Usuário é criado com sucesso no sistema.                            | API    |
| 02 | O usuário não preenche nome, e-mail e senha.       | Apresenta mensagem de erro informando que são informações obrigatórias.| API |
| 03 | O usuário informa e-mail já cadastrado no sistema. | Apresenta mensagem de erro informando que e-mail já está cadastrado.| API    |

### US02: Login usuário

| ID | Condição                                      | Resultado Esperado                                  | Camada |
|----|-----------------------------------------------|------------------------------------------------------|--------|
| 01 | O usuário fornece e-mail e senha corretos     | Login é realizado com sucesso e retornado token JWT.| API    |
| 02 | O usuário fornece e-mail e senha incorretos   | Retorna um erro.                                    | API    |

### US03: Cadastro de livros

| ID | Condição                                                                 | Resultado Esperado                      | Camada |
|----|--------------------------------------------------------------------------|------------------------------------------|--------|
| 01 | O usuário está autenticado e fornece título, autor e número de páginas válidos.| Livro é cadastrado com sucesso.     | API    |
| 02 | O usuário não está autenticado e fornece título, autor e número de páginas válidos.| Retorna um erro                   | API    |
| 03 | O usuário está autenticado e fornece título, autor e número de páginas inválidos.| Retorna um erro.                  | API    |

### US04: Listagem de livros

| ID | Condição                                                   | Resultado Esperado                                      | Camada |
|----|------------------------------------------------------------|----------------------------------------------------------|--------|
| 01 | O usuário deve estar logado e acessar a lista de livros.   | Retorna a listagem de livros cadastrados pelo usuário.   | API    |
| 02 | O usuário não deve estar logado e acessar a lista de livros.| Retorna um erro.                                        | API    |

### US05: Atualização status da leitura

| ID | Condição                                                                 | Resultado Esperado                                                                 | Camada |
|----|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------|--------|
| 01 | O usuário está autenticado e fornece o ID do livro e a página atual.    | É atualizado o status da leitura e retorna os dados atualizados. Se os dados forem inválidos ou o usuário não estiver autenticado, retorna um erro | API |
| 02 | O usuário não está autenticado e fornece o ID do livro e a página atual.| Retorna um erro.                                                                   | API    |
| 03 | O usuário está autenticado e fornece o ID do livro e a página atual inválidos.| Retorna um erro.                                                              | API    |

### US06: Consultar status da leitura

| ID | Condição                                                  | Resultado Esperado                        | Camada |
|----|-----------------------------------------------------------|--------------------------------------------|--------|
| 01 | O usuário está autenticado e fornece o ID do livro        | É retornado o status da leitura. retorna um erro | API    |
| 02 | O usuário não está autenticado e fornece o ID do livro    | Retorna um erro                            | API    |

### US07: Cadastro de avaliações

| ID | Condição                                                                 | Resultado Esperado                                      | Camada |
|----|--------------------------------------------------------------------------|----------------------------------------------------------|--------|
| 01 | O usuário está autenticado e fornece o ID do livro, nota e, opcionalmente, um comentário.| A avaliação é cadastrada com sucesso e retorna os dados.| API |
| 02 | O usuário não está autenticado e fornece o ID do livro, nota e, opcionalmente, um comentário| Retorna um erro.                                      | API |
| 03 | O usuário está autenticado e fornece o ID do livro, nota e, opcionalmente, um comentário inválidos.| Retorna um erro | API |

### US08: Listagem das avaliações

| ID | Condição                      | Resultado Esperado                                      | Camada |
|----|-------------------------------|----------------------------------------------------------|--------|
| 01 | O usuário fornece o ID do livro.| Retorna com sucesso a listagem de avaliações do livro. | API    |

## 4. Missões de Teste Exploratório

**Explore a Funcionalidade de Cadastro de avaliações**  
Com a Heurística de Testes de String com foco em Strings Longas, Caracteres Acentuados e Campos em Branco  
Para descobrir se o sistema lida corretamente com entradas inesperadas, garantindo que não ocorram falhas, truncamentos, erros de validação ou comportamentos inesperados.

## 5. Testes Não-Funcionais

| Tipo       | Teste                                                                 | Resultado Esperado |
|------------|-----------------------------------------------------------------------|--------------------|
| Performance| Simulação de 500 a 1.000 usuários simultâneos para avaliar desempenho e estabilidade do sistema.| p(95)<1000, p(99)<2000 e  rate<0.01  |

## 6. Automação de Testes

| ID | Condição                                                                 | Resultado Esperado                                      | Camada |
|----|--------------------------------------------------------------------------|----------------------------------------------------------|--------|
| 1  | O usuário fornece nome, e-mail e senha válidos                           | Usuário é criado com sucesso no sistema.                | API    |
| 2  | O usuário fornece e-mail e senha corretos                                | Login é realizado com sucesso e retornado token JWT     | API    |
| 3  | O usuário está autenticado e fornece título, autor e número de páginas válidos.| Livro é cadastrado com sucesso                     | API    |
| 4  | O usuário deve estar logado e acessar a lista de livro.                 | Retorna a listagem de livros cadastrados pelo usuário.  | API    |
| 5  | O usuário está autenticado e fornece o ID do livro e a página atual.    | É atualizado o status da leitura e retorna os dados atualizados.| API |
| 6  | O usuário está autenticado e fornece o ID do livro                      | É retornado o status da leitura                         | API    |
| 7  | O usuário está autenticado e fornece o ID do livro, nota e, opcionalmente, um comentário| A avaliação é cadastrada com sucesso e retorna os dados.| API |
| 8  | O usuário fornece o ID do livro.                                         | Retorna com sucesso a listagem de avaliações do livro.  | API    |

## 7. Mapeamento dos Dados de Teste

| Dado               | Tipo         | Responsável             | Status |
|--------------------|--------------|--------------------------|--------|
| Usuário            | LocalStorage | Bruna Meira Fernandes    |        |
| Livro              | LocalStorage | Bruna Meira Fernandes    |        |
| Status do livro    | LocalStorage | Bruna Meira Fernandes    |        |
| Avaliação do livro | LocalStorage | Bruna Meira Fernandes    |        |

---

> _Material extraído do curso **Liderança em Testes de Software** com Júlio de Lima. Saiba mais em [www.juliodelima.com.br](https://www.juliodelima.com.br)._