# Plano de Testes para a API Cinema API

## Introdução

Este plano de testes tem como objetivo assegurar a qualidade da API Cinema API, abrangendo funcionalidades de gerenciamento de filmes e reservas de ingressos. Serão utilizadas as ferramentas **Playwright** para desenvolvimento dos testes e **Jira** para gestão de tarefas e bugs.

## Estratégia de Testes

### Identificação de Áreas Críticas

Baseado nos requisitos funcionais e não funcionais fornecidos, as seguintes áreas foram identificadas como críticas:

- CRUD de filmes.
- Reserva de ingressos.
- Validações de campos obrigatórios e regras de negócio.
- Performance para requisitos não funcionais.
- Segurança de dados e autenticação.

## Mapa Mental
![mapa-mental-cinema-api](https://github.com/user-attachments/assets/9b43346b-34bc-4b17-9d63-cde2e04b8966)

## Matriz de Riscos

| #  | Risco | Descrição | Impacto | Probabilidade | Severidade | Ação de Mitigação |
|----|-------|-----------|---------|--------------|------------|------------------|
| 1  | Validação de Campos | Campos obrigatórios não validados corretamente no cadastro de filmes. | Alto | Alta | Crítico | Implementar validações no front e back-end. Testar com dados inválidos. |
| 2  | Duplicação de Títulos | Dois filmes com o mesmo título podem ser cadastrados. | Médio | Média | Moderado | Validar unicidade do título no banco de dados antes de criar um novo filme. |
| 3  | Falha na Exclusão de Filmes | Um filme pode não ser excluído corretamente, deixando dados inconsistentes. | Alto | Média | Crítico | Testar cenários de exclusão e garantir remoção dos dados relacionados. |
| 4  | Paginação Ineficiente | Lista de filmes pode não ser paginada corretamente, causando lentidão. | Médio | Alta | Moderado | Implementar paginação no back-end e testar com grandes volumes de dados. |
| 5  | Reserva de Ingressos Conflitante | Dois usuários podem reservar o mesmo assento simultaneamente. | Alto | Alta | Crítico | Implementar bloqueio de assentos durante a reserva (lock otimista/pessimista). |
| 6  | Falha na Autenticação | Usuários não autorizados podem acessar ou modificar dados. | Alto | Média | Crítico | Implementar autenticação/autorização robustas (JWT, OAuth). |
| 7  | Desempenho da API | API pode não suportar grande volume de requisições simultâneas. | Alto | Alta | Crítico | Testes de carga e estresse. Otimização de consultas ao banco de dados. |
| 9  | Falha na Atualização de Filmes | Atualizações podem não ser aplicadas corretamente, causando inconsistências. | Médio | Média | Moderado | Testar cenários de atualização para garantir persistência correta. |
| 10 | Reserva com Data Inválida | Um ingresso pode ser reservado para uma data no passado ou inválida. | Médio | Baixa | Moderado | Validar a data de apresentação antes de criar a reserva. |
| 11 | Falha na Listagem de Filmes | Lista de filmes pode não retornar todos os filmes cadastrados. | Médio | Baixa | Moderado | Testar listagem com diferentes cenários (filtros, paginação, etc.). |

## Matriz de Rastreabilidade

| Requisito | Caso de Teste | Coberto pela Automação? |
|-----------|--------------|------------------------|
| Criando um Novo Filme | Deve retornar erro ao criar um filme com a data de exibição vazia | Sim |
|  | Deve retornar erro ao criar um filme com a descrição vazia | Sim |
|  | Deve retornar erro ao criar um filme com a data de lançamento vazia | Sim |
|  | Deve retornar erro ao criar um filme com o título vazio | Sim |
|  | Deve retornar erro ao criar um filme com título duplicado | Sim |
|  | Criar um novo filme com sucesso com dados válidos | Sim |
| Listagem de Filmes | Deve listar todos os filmes cadastrados | Sim |
| Obtendo Detalhes de um Filme por ID | Deve retornar erro ao obter detalhes de um filme inexistente | Sim |
|  | Recuperar detalhes de um filme existente | Sim |
| Atualizando os Detalhes de um Filme por ID | Deve retornar erro ao atualizar um filme com o ID inválido | Sim |
|  | Deve retornar erro ao atualizar um filme com a data de exibição vazia | Sim |
|  | Deve retornar erro ao atualizar um filme com a descrição vazia | Sim |
|  | Deve retornar erro ao atualizar um filme com a data de lançamento vazia | Sim |
|  | Deve retornar erro ao atualizar um filme com o título vazio | Sim |
|  | Deve atualizar um filme existente com dados válidos | Sim |
| Excluindo um Filme por ID | Tentar excluir um filme inexistente | Sim |
|  | Excluir um filme com sucesso | Sim |
| Reservando um ingresso para um Filme | Deve criar um novo ticket com price igual a 0 ou price igual a 60 | Sim |
|  | Deve retornar erro ao criar um novo ticket com price igual a -1 ou price igual a 60.01 | Sim |
|  | Deve retornar erro ao criar um novo ticket com seatNumber já cadastrado para o mesmo filme na mesma data | Sim |
|  | Deve criar um novo ticket com seatNumber igual a 0 ou seatNumber igual a 99 | Sim |
|  | Deve retornar erro ao criar um novo ticket com seatNumber igual a -1 ou seatNumber igual a 100 | Sim |
|  | Deve criar um novo ticket com sucesso com dados válidos | Sim |
| Testes de Performance nas Rotas do Ticket | A API deve ser capaz de processar pelo menos 50 solicitações de reserva de ingressos por segundo | Sim |
|  | O tempo médio de resposta para a reserva de um ingresso não deve exceder 300 milissegundos | Sim |
| Testes de Performance nas Rotas do Filme | A API deve ser capaz de processar 30 solicitações de exclusão de filmes por segundo | Sim |
|  | A API deve ser capaz de processar 50 solicitações de atualização de filmes por segundo | Sim |
|  | A API deve ser capaz de processar 100 solicitações de criação de filmes por segundo | Sim |
|  | O tempo médio de resposta para a exclusão de um filme não deve exceder 400 milissegundos | Sim |
|  | A API deve ser capaz de responder a solicitações GET de detalhes de um filme em menos de 50 milissegundos | Sim |
|  | A API deve ser capaz de responder a solicitações GET de listagem de filmes em menos de 100 milissegundos | Sim |
|  | O tempo médio de resposta para a atualização dos detalhes de um filme não deve exceder 300 milissegundos | Sim |
|  | O tempo médio de resposta para a criação de um novo filme não deve exceder 200 milissegundos | Sim |

## Bugs Encontrados

| Key | Resumo | Status |
|-----|--------|--------|
| CINEMA-97 | Paginação de filmes não funciona corretamente | Dev |
| CINEMA-91 | Cadastro de filmes simultâneos ultrapassa tempo de resposta sugerido | Análise |
| CINEMA-69 | Criação de ticket permite criação duplicada | Dev |
| CINEMA-65 | Cadastro de ticket permite o cadastro com showtime que não está cadastrado | Dev |
| CINEMA-61 | Cadastro de ticket permite o cadastro com movieId inválido | Dev |
| CINEMA-51 | Atualização de filme permite inserir o showtimes vazio | Dev |
| CINEMA-49 | Atualização de filme permite inserir o description vazio | Dev |
| CINEMA-47 | Atualização de filme permite inserir o lanchdate vazio | Dev |
| CINEMA-45 | Atualização de filme permite inserir o título vazio | Dev |
| CINEMA-38 | Exclusão na rota /movies não retorna status code correto | Dev |
| CINEMA-29 | Cadastro na rota /movies não retorna erro quando cadastrado filme com título duplicado | Dev |
| CINEMA-24 | Cadastro na rota /movies não retorna ID do filme cadastrado | Aceitação |
| CINEMA-23 | Ações na rota /movies e /tickets são realizadas sem usuário administrador | Análise |

## Local de Teste

### Dispositivo

- **Modelo:** Notebook HP Elitebook 8440p
- **Processador:** Intel(R) Core(TM) i7 CPU M 620 @ 2.67GHz 2.67 GHz
- **RAM instalada:** 8,00 GB (utilizável: 7,86 GB)
- **Tipo de sistema:** Sistema operacional de 64 bits, processador baseado em x64

### Sistema Operacional

- **Edição:** Windows 11 Pro 64-bit
- **Versão:** 23H2
- **Compilação do SO:** 22631.4391
- **Experiência:** Windows Feature Experience Pack 1000.22700.1047.0

### Ferramenta de Teste

- **Playwright**
  - **Versão:** 1.49.1
  - **Versão do Node.js:** v20.11.1
  - **OS platform:** win32 10.0.22631
  - **Architecture:** x64
  - **Versões dos navegadores:**
    - **Chromium:** 131.0.6778.33

## Considerações Finais

Este plano visa garantir que a API Cinema API atenda aos requisitos de qualidade esperados, com foco em cobertura total dos requisitos funcionais e não funcionais. O plano será revisado continuamente conforme a evolução do projeto.
