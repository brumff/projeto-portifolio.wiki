## Usuários
- **US01 - Cadastro**: Usuários devem ser cadastrados com nome, e-mail e senha únicos.
- **US02 - Login**: Realizado com e-mail e senha. Retorna um token JWT para autenticação.

## Livros
- **US03 - Cadastro**: Apenas usuários autenticados podem cadastrar livros com título, autor e número de páginas.
- **US04 - Listagem**: Usuários autenticados podem listar apenas os livros que cadastraram.

## Leitura
- **US05 - Atualização de Status**: Usuários autenticados podem atualizar o status de leitura (ex.: página atual).
- **US06 - Consulta de Status**: Usuários autenticados podem consultar o status de leitura de um livro.

## Avaliações
- **US07 - Cadastro**: Usuários autenticados podem avaliar livros com nota e comentário (opcional).
- **US08 - Listagem**: Avaliações de um livro podem ser visualizadas por qualquer usuário.
