## Usuários
- **Cadastro**: Usuários devem ser cadastrados com nome, e-mail e senha únicos.
- **Login**: Realizado com e-mail e senha. Retorna um token JWT para autenticação.

## Livros
- **Cadastro**: Apenas usuários autenticados podem cadastrar livros com título, autor e número de páginas.
- **Listagem**: Usuários autenticados podem listar apenas os livros que cadastraram.

## Leitura
- **Atualização de Status**: Usuários autenticados podem atualizar o status de leitura (ex.: página atual).
- **Consulta de Status**: Usuários autenticados podem consultar o status de leitura de um livro.

## Avaliações
- **Cadastro**: Usuários autenticados podem avaliar livros com nota e comentário (opcional).
- **Listagem**: Avaliações de um livro podem ser visualizadas por qualquer usuário.

## Autenticação
- **Token JWT**: Necessário para acessar rotas protegidas. Deve ser enviado no cabeçalho `Authorization`.