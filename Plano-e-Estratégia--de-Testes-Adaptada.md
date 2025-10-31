# Plano e Estratégia de Testes Adaptada
_Baseado na ISO-29119-3_

## 1. Épico e Estimativa Geral de Esforço em Testes
- **Épico**: Gerenciamento de leitura  
- **Esforço**: Médio

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição                      | Esforço |
|--------|--------------------------------|---------|
| US01   | Cadastrar usuário              | Baixo   |
| US02   | Login usuário                  | Baixo   |
| US03   | Cadastro de livros             | Baixo   |
| US04   | Listagem de livros             | Baixo   |
| US05   | Atualização status da leitura | Baixo   |
| US06   | Consultar status da leitura    | Baixo   |
| US07   | Cadastro de avaliações         | Baixo   |
| US08   | Listagem das avaliações        | Baixo   |

## 3. Condições de Teste e Camadas

### US01: Cadastrar usuário

| ID    | Condição                                      | Resultado Esperado                                                                 | Camada |
|-------|-----------------------------------------------|-------------------------------------------------------------------------------------|--------|
| US01  | O usuário fornece nome, e-mail e senha válidos | Usuário é criado com sucesso. Se o e-mail já estiver em uso, retorna um erro.      | API    |

### US02: Login usuário

| ID    | Condição                                      | Resultado Esperado                                                                 | Camada |
|-------|-----------------------------------------------|-------------------------------------------------------------------------------------|--------|
| US02  | O usuário fornece e-mail e senha corretos      | Login com sucesso e retorno de token JWT. Se inválido, retorna erro.               | API    |

### US03: Cadastro de livros

| ID    | Condição                                                                 | Resultado Esperado                                                                 | Camada |
|-------|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------|--------|
| US03  | Usuário autenticado e fornece título, autor e número de páginas válidos | Livro cadastrado com sucesso. Se inválido ou não autenticado, retorna erro.        | API    |

### US04: Listagem de livros

| ID    | Condição                                      | Resultado Esperado                                                                 | Camada |
|-------|-----------------------------------------------|-------------------------------------------------------------------------------------|--------|
| US04  | Usuário logado acessa lista de livros          | Retorna livros cadastrados. Se não autenticado, retorna erro.                      | API    |

### US05: Atualização status da leitura

| ID    | Condição                                      | Resultado Esperado                                                                 | Camada |
|-------|-----------------------------------------------|-------------------------------------------------------------------------------------|--------|
| US05  | Usuário autenticado fornece ID do livro e página atual | Atualiza status da leitura. Se inválido ou não autenticado, retorna erro.     | API    |

### US06: Consultar status da leitura

| ID    | Condição                                      | Resultado Esperado                                                                 | Camada |
|-------|-----------------------------------------------|-------------------------------------------------------------------------------------|--------|
| US06  | Usuário autenticado fornece ID do livro        | Retorna status da leitura. Se não encontrado ou não autenticado, retorna erro.     | API    |

### US07: Cadastro de avaliações

| ID    | Condição                                                                 | Resultado Esperado                                                                 | Camada |
|-------|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------|--------|
| US07  | Usuário autenticado fornece ID do livro, nota e comentário opcional     | Avaliação cadastrada com sucesso. Se inválido ou não autenticado, retorna erro.    | API    |

### US08: Listagem das avaliações

| ID    | Condição                                      | Resultado Esperado                                                                 | Camada |
|-------|-----------------------------------------------|-------------------------------------------------------------------------------------|--------|
| US08  | Usuário fornece ID do livro                   | Retorna listagem de avaliações do livro.                                           | API    |

## 4. Missões de Teste Exploratório

Explore a Funcionalidade de Cadastro de avaliações
Com a Heurística de Testes de String com foco em Strings Longas, Caracteres Acentuados e Campos em Branco
Para descobrir se  o sistema lida corretamente com entradas inesperadas, garantindo que não ocorram falhas, truncamentos, erros de validação ou comportamentos inesperados.

## 5. Testes Não-Funcionais

| Tipo       | Teste                                                                 | Resultado Esperado |
|------------|-----------------------------------------------------------------------|--------------------|
| Performance| Simulação de 500 a 1.000 usuários simultâneos para avaliar desempenho |                    |

## 6. Automação de Testes

| ID  | Condição                                                                 | Resultado Esperado                                                                 | Camada |
|-----|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------|--------|
| 1   | Usuário fornece nome, e-mail e senha válidos                             | Usuário criado com sucesso                                                         | API    |
| 2   | Usuário fornece e-mail e senha corretos                                  | Login com sucesso e retorno de token JWT                                           | API    |
| 3   | Usuário autenticado fornece título, autor e número de páginas válidos    | Livro cadastrado com sucesso                                                       | API    |
| 4   | Usuário logado acessa lista de livros                                    | Retorna livros cadastrados                                                         | API    |
| 5   | Usuário autenticado fornece ID do livro e página atual                   | Atualiza status da leitura                                                         | API    |
| 6   | Usuário autenticado fornece ID do livro                                  | Retorna status da leitura                                                          | API    |
| 7   | Usuário autenticado fornece ID do livro, nota e comentário opcional      | Avaliação cadastrada com sucesso                                                   | API    |
| 8   | Usuário fornece ID do livro                                              | Retorna listagem de avaliações                                                     | API    |

## 7. Mapeamento dos Dados de Teste

| Dado               | Tipo         | Responsável             | Status |
|--------------------|--------------|--------------------------|--------|
| Usuário            | LocalStorage | Bruna Meira Fernandes    |        |
| Livro              | LocalStorage | Bruna Meira Fernandes    |        |
| Status do livro    | LocalStorage | Bruna Meira Fernandes    |        |
| Avaliação do livro | LocalStorage | Bruna Meira Fernandes    |        |


---

> _Material extraído do curso **Liderança em Testes de Software** com Júlio de Lima. Saiba mais em [www.juliodelima.com.br](https://www.juliodelima.com.br)._