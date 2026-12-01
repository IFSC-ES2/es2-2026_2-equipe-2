# Entrega 11 — Defesa Técnica — Equipe 2

## Identificação

- Equipe: es2-2026_2-equipe-2
- Projeto: AURA ERP — gestão de operações logísticas em distribuidoras
- Integrantes: Bernardo Amaral Lisboa, Daniel Luiz da Rocha Cordeiro, Isac Lehmkuhl dos Santos, Monica Cancellier, Victor Eduardo Peixer Munarim
- Data da defesa: 26/11/2026

## Perguntas individuais

### Bernardo Amaral Lisboa

**B1. Reengenharia (7.3)**

*Objetivo da pergunta:* confirmar a autoria sobre o `ClienteService` e o `REENGENHARIA.md` e verificar se identifica sozinho o problema de design que a reengenharia pretendia resolver (validação de id duplicada nos services e mau uso de `validateId` como booleano). A pergunta verifica também, no código da `v1.0.0`, se reconhece que a refatoração documentada (`assertValidId`) não está na versão entregue (A7 da Entrega 7). 

Você escreveu o `ClienteService` (commit `492a443`) e documentou uma reengenharia em `REENGENHARIA.md` (commit `22192f5`). Que problema essa reengenharia pretendia resolver e por que ele era um problema? Como você comprovaria que a mudança preservou o comportamento do sistema?

- **Resposta esperada:** o problema descrito em `REENGENHARIA.md` §1 tem três partes: (a) duplicação: o mesmo bloco de validação de id se repetia em 9 pontos (3 services × `findById`, `update` e `delete`), e qualquer mudança na regra exigiria alterar os 9; (b) mau uso de `validateId`: a função lança exceção para id inválido e devolve o número quando válido, então usá-la como booleano em `if (!validateId(...))` induz a erro de leitura, porque o `if` só dispara para o id 0; (c) regra espalhada: não havia um lugar único que definisse quais ids são inválidos. A solução documentada é concentrar a regra em `assertValidId`. **Fato verificável:** na `v1.0.0`, `assertValidId` não existe; `Cliente.service.ts` continua com `!validateId` (por exemplo, no `findById`), e há 12 ocorrências nos services. O PR #144 alterou só documentação e o teste de controllers (`126d532`). A resposta satisfatória reconhece que a refatoração foi documentada mas não integrada (A7 da Entrega 7) e explica por quê. Preservação do comportamento: rodar a mesma suíte antes e depois sem alterá-la, acrescentar testes da nova função e testes de controller que fixem o comportamento observável (400 para id inválido sem chamar o service, 200 para id válido), confirmar que esses testes detectam regressão e repetir as contagens por `grep` nos dois commits.

- **Nota:** 0

**B2. Projeto orientado a objetos (4.1)**

*Objetivo da pergunta:* verificar se domina o módulo de clientes que implementou camada por camada: o caminho de uma requisição, onde ficam as regras de negócio quando o modelo é uma interface TypeScript (modelo anêmico) e a relação de herança com o `BaseRepository`.

Você implementou o módulo de clientes (commits `a4e1abc` a `0c086c5`). Mostre como uma requisição de cadastro de cliente percorre o código até o banco. Onde ficam as regras de negócio do cliente e o que isso revela sobre o modelo de domínio? Como esse módulo reaproveita código comum aos outros módulos?

- **Resposta esperada:** router -> controller (extrai o corpo e chama o service) -> service (valida e normaliza, lança `ValidationError`) -> repository (SQL parametrizado via `pool.query`) -> PostgreSQL; erros voltam pelo `handleError`. `Cliente`, `ClienteCreate` e `ClienteUpdate` são tipos sem comportamento (modelo anêmico); as regras ficam no service. `ClienteRepository` herda de `BaseRepository<T>`, que define operações genéricas com `tableName` (reuso por herança, próximo de um Template Method). O service recebe o repository opcionalmente pelo construtor, o que permite injetar um dublê nos testes.

- **Nota:** 7

**B3. Manutenção avançada (7.1)**

*Objetivo da pergunta:* avaliar se, como autor da branch `rec-8`, entende o problema de evoluir o esquema de um banco que já tem dados (script de inicialização × migração versionada). Verificar também se conhece o rito de recuperação da disciplina: a `rec-8` não tem PR para a `main`.

Na branch `rec-8` você acrescentou ao banco consultas usadas pelo dashboard. Suponha que essa correção precise chegar ao staging, cujo banco já tem dados. Como ela chegaria ao banco existente? Como evoluir o esquema de um banco em produção sem perder dados? 

- **Resposta esperada:** a `rec-8` cria `conf/views.sql` e o monta como script de inicialização do contêiner do PostgreSQL, como o `init-db.sql`. Esses scripts (`docker-entrypoint-initdb.d`) só rodam na primeira criação do volume, então o banco do staging, que já existe, não receberia as views. Seria preciso aplicar o script manualmente ou, melhor, adotar migrações versionadas (por exemplo, `node-pg-migrate` ou scripts numerados com tabela de controle), executadas no deploy, idempotentes e com caminho de volta; e fazer backup antes. Pelo rito de recuperação, a `rec-8` precisaria de PR para a `main` com descrição dos itens corrigidos, dentro do prazo; **fato verificável:** não há esse PR, portanto não há recuperação válida.

- **Nota:** 7

### Daniel Luiz da Rocha Cordeiro

**D1. Arquitetura e modularização (4.3)**

*Objetivo da pergunta:* verificar se, como autor da ADR-0008, sabe justificar a reversão de microsserviços para monólito modular com argumentos do contexto da equipe. Verificar também se demonstra, no módulo de dashboard que implementou, o que torna o monólito realmente modular.

Você escreveu a ADR-0008 (commit `c28dd87`) e implementou o módulo de dashboard (commits `5558e0e` a `37c2d62`). Que decisão a ADR registra e o que a motivou? Mostre como o dashboard se encaixa na arquitetura resultante e o que o separa dos demais módulos.

- **Resposta esperada:** equipe pequena, domínio único (estoque e vendas) e custo de operação, comunicação e consistência distribuída desproporcional ao MVP; Docker e Nginx foram mantidos, e a ADR-0005 está como "Superada parcialmente pela ADR-0008". O dashboard segue as mesmas camadas (`dashboard.routes.ts` -> `DashboardController` -> `DashboardService` -> `DashboardRepository`), com tipos em `models/Dashboard.ts`, e lê as tabelas dos outros módulos por SQL. A modularidade é por pastas e camadas, não por fronteiras impostas: o repositório do dashboard depende diretamente das tabelas de pedidos e produtos. Deve reconhecer esse acoplamento.

- **Nota:** 7

**D2. Testes automatizados e manutenção (5.3)**

*Objetivo da pergunta:* confirmar a autoria sobre a transação de pedidos e a baixa de estoque e verificar se delimita com precisão o que os próprios testes provam. Com o pool simulado, os testes não comprovam a atomicidade no banco real; a pergunta verifica se evita superestimar a cobertura.

Você criou o repositório de pedidos (commit `a054190`), a baixa automática de estoque (commit `ac98903`) e os testes do service de pedidos e do dashboard (commits `d454a62`, `43252e1`). Como o seu código garante que um pedido é gravado por inteiro ou não é gravado? Abra um dos seus testes: o que ele simula e o que ele de fato comprova sobre essa garantia?

- **Resposta esperada:** os testes do service simulam o repositório e verificam validação, chamadas e erros; não executam SQL. A atomicidade é garantida por `BEGIN`/`COMMIT`/`ROLLBACK` no mesmo `PoolClient` em `createComItens` e `updateComItens`, com `release()` no `finally`, mas nenhum teste exercita isso contra um PostgreSQL real. Proposta: teste de integração com banco efêmero (contêiner no CI ou Testcontainers) criando pedido com um item sem estoque e verificando que não sobra pedido nem itens e que o estoque dos demais não mudou.

- **Nota:** 7

**D3. Qualidade como critérios verificáveis (5.1)**

*Objetivo da pergunta:* avaliar se sabe transformar uma preocupação de concorrência (estoque negativo com pedidos simultâneos) num critério de confiabilidade verificável e testável. A variação com dois produtos em ordens diferentes verifica se reconhece o risco de *deadlock* e a necessidade de ordenar os bloqueios.

Suponha que dois vendedores registrem ao mesmo tempo um pedido do último item de um produto. O estoque pode ficar negativo? Transforme essa preocupação em um critério de confiabilidade verificável e diga como verificá-lo. E se cada pedido tiver dois produtos em ordens diferentes?

- **Resposta esperada:** não fica negativo: `baixarEstoque` faz `UPDATE ... SET quantidade = quantidade - $1 WHERE id = $2 AND quantidade >= $1`, que é atômico no PostgreSQL; o segundo pedido recebe `rowCount` 0, o service lança erro e a transação é desfeita. Critério: "nenhuma sequência de pedidos concorrentes deixa estoque negativo nem pedido sem baixa", verificado por teste de integração com requisições paralelas e restrição `CHECK (quantidade >= 0)` no banco como defesa adicional. Com dois produtos em ordens opostas há risco de *deadlock*; mitigação: ordenar os itens por `produto_id` antes das baixas e tratar o erro de *deadlock* com nova tentativa.

- **Nota:** 3

### Isac Lehmkuhl dos Santos

**I1. Padrões de projeto OO (4.2)**

*Objetivo da pergunta:* verificar se, como autor de `database.ts` e `App.ts`, entende os padrões que a ADR-0007 atribui ao seu código. A pergunta verifica se explica em que sentido o pool é um Singleton (cache de módulos do Node, sem `getInstance()`) e o que a Facade esconde e facilita nos testes, distinguindo o padrão GoF clássico da adaptação ao ecossistema.

Você criou `config/database.ts` e `App.ts` (commit `373d081`, configuração inicial da `api-estoque`), aos quais a ADR-0007 atribui padrões de projeto. Que padrões são esses e onde eles aparecem no código? Compare cada um com a forma clássica do padrão. Que efeito eles têm sobre os testes?

- **Resposta esperada:** a ADR-0007 atribui Singleton ao pool de conexões (`database.ts`) e Facade à inicialização do servidor (`App.ts`). O módulo instancia e exporta um único `Pool`, sem construtor privado nem `getInstance()`; o cache de módulos do Node garante uma instância por processo (Singleton de módulo), evitando vários pools e o estouro de conexões. Efeito colateral: estado global, que nos testes exige `vi.mock` ou injeção. `SetupApplication` expõe `init()` e `start()` e esconde middlewares, limite de payload, rotas, Swagger, logger e `listen`; `init()` devolve o app ao Supertest sem abrir a porta. Reconhecer que a ADR-0007 foi escrita depois do código (justificativa parcialmente retrospectiva).

- **Nota:** 7

**I2. Integração contínua (6.1)**

*Objetivo da pergunta:* confirmar que entende o pipeline que criou e verificar se reconhece suas lacunas: o CI não roda depois do merge na `main` (A3 da Entrega 9), mudanças só de infraestrutura podem escapar do `paths-filter` e o lint não é executado.

Você criou os workflows `build-check.yaml` e `test-check.yaml` e ajustou a avaliação de merge (commit `344e346`). Mostre quando eles são disparados e o que executam. Que mudanças podem chegar à `main` sem passar por todas as verificações? O que você mudaria?

- **Resposta esperada:** os dois workflows rodam só em `pull_request`, com `dorny/paths-filter` decidindo os jobs por diretório; não há `push` para a `main`, então o estado integrado não é verificado. Mudanças só em infraestrutura podem não disparar os jobs (A4 da Entrega 8). O pipeline executa `npm ci`, `npx vitest run` e o build das imagens, mas não `npm run lint`. Correções: `push` na `main`, filtro de caminhos incluindo `conf/` e arquivos do Compose, job de lint e checks obrigatórios na proteção da `main`.

- **Nota:** 7

**I3. Implantação (6.3) — geral, vulnerabilidade hipotética.**

*Objetivo da pergunta:* avaliar se, como responsável pelo deploy, sabe analisar a superfície de ataque do staging antes de expô-lo à internet: portas publicadas diretamente sem o proxy, ausência de HTTPS no Nginx e detalhes internos nas respostas de erro. Verificar também se propõe um endurecimento proporcional.

Suponha que, para a banca de apresentação, alguém libere o firewall da VM do staging para a internet. Com a configuração de implantação atual, o que fica exposto e como? Que mudanças faria antes de abrir o acesso?

- **Resposta esperada:** o Nginx escuta só na porta 80, sem TLS (o HTTPS da documentação não está no template), então dados trafegam em claro; o Compose de produção também publica `${PORT_WEB}` e `${PORT_API_ESTOQUE}` no host, permitindo acesso direto à API sem o proxy; a API não tem autenticação, então qualquer pessoa poderia criar, alterar e apagar registros; respostas 500 expõem mensagens internas. Mudanças: publicar só o Nginx, TLS (Let's Encrypt ou certificado gerenciado), autenticação na API, limitar origens e taxa de requisições, não expor detalhes de erro e manter o banco fora da rede pública.

- **Nota:** 10

### Monica Cancellier

**M1. Modelagem como documentação mínima (4.4)**

*Objetivo da pergunta:* verificar a autoria e o domínio sobre o protótipo do dashboard e se entende o papel de um protótipo como documentação mínima, que precede e orienta a implementação. A pergunta confronta o momento do registro (depois do código) e a divergência entre o protótipo e o implementado. 

Você escreveu o `docs/prototipo-dashboard.md` (commit `55e6008`, PR #182). Qual é o papel de um protótipo no desenvolvimento? Em que momento o seu foi produzido em relação à implementação do dashboard? Compare-o com o que foi implementado.

- **Resposta esperada:** um protótipo antecipa a interface para validar requisitos com o usuário e orientar a implementação; feito depois, passa a ser documentação descritiva. **Fato verificável:** o protótipo foi registrado às 20h07 de 11/11, depois dos commits do service (05h49) e das páginas do dashboard (19h10). Divergências: o protótipo prevê filtros de 1 semana, 1, 3 e 12 meses e o indicador "Clientes que mais compraram", mas o `DashboardService` aceita apenas 30, 90 e 365 dias (não há uma semana) e não calcula clientes que mais compraram; as seções de estilo aparecem duplicadas no arquivo. A resposta deve explicar o próprio documento sem ler e reconhecer a ordem dos fatos e as divergências.

- **Nota:** 0

**M2. Containers como meio de reprodutibilidade (6.4)**

*Objetivo da pergunta:* verificar se domina as instruções de execução que documentou, seguindo-as de fato (arquivos de ambiente, porta, Swagger, `make dev`). O objetivo é confirmar que a documentação foi escrita a partir da execução real e que sabe reproduzir o sistema.

Você escreveu o `api-estoque/README.md` (commit `f69cd15`). Siga as instruções de execução que você documentou: o que é preciso preparar, como a API sobe e em que endereços ela e a documentação interativa ficam acessíveis? Há algo no documento que levaria alguém a errar?

- **Resposta esperada:** o README manda copiar `.env.example` para `.env.development` e rodar `make dev` (Compose de desenvolvimento com *watch*), ou `npm install`, `.env` e `npm run dev` para execução isolada. A porta vem de `PORT_API_ESTOQUE` (5000 no Compose; a menção "5000 ou 3000" é ambígua, porque 3000 é o frontend). O Swagger fica em `/api/docs` pelo Nginx (8080) ou em `/docs` direto na API. Na execução isolada é preciso um PostgreSQL acessível. A integrante deve executar ou descrever os passos e reconhecer as ambiguidades.

- **Nota:** 0

**M3. Arquitetura e modularização (4.3)**

*Objetivo da pergunta:* avaliar se consegue planejar uma funcionalidade nova de ponta a ponta na arquitetura da equipe (banco, camadas da `api-estoque`, frontend e testes). É o principal indicador de domínio técnico do sistema para além da documentação.

Suponha que, na próxima sprint, você fique responsável pela inativação de clientes, que ficou fora do MVP. Descreva a implementação: o que muda no banco, em cada camada da `api-estoque` e no frontend, e que testes você escreveria.

- **Resposta esperada:** banco: coluna `ativo BOOLEAN NOT NULL DEFAULT true` por migração (não só no `init-db.sql`); model: campo `ativo` nos tipos; repository: listagem padrão filtrando ativos e método de inativação; service: regra de negócio (impedir novo pedido para cliente inativo, inativar em vez de excluir quando houver pedidos); controller e router: `PATCH /clientes/{id}/inativar`; Swagger atualizado; frontend: ação na página de clientes, filtro e mensagem. Testes: service (cliente inativo não recebe pedido), controller e componente.

- **Nota:** 0

### Victor Eduardo Peixer Munarim

**V1. Inspeção e análise automatizada (5.4)**

*Objetivo da pergunta:* confirmar a autoria sobre a introdução de ESLint e Prettier e verificar se entende o que a análise estática detecta além da tipagem. Verificar também se reconhece que uma ferramenta que não roda no pipeline não garante nada, e como torná-la obrigatória.

No commit `c552453` você adicionou ESLint e Prettier ao backend e corrigiu os apontamentos. Que tipo de defeito essa análise detecta que o compilador do TypeScript não detecta? Em que momento do fluxo da equipe ela é executada, e como garantir que seja respeitada?

- **Resposta esperada:** o ESLint com `typescript-eslint` aponta variáveis e importações não usadas, `any` implícito, promessas não tratadas e padrões propensos a erro; o Prettier padroniza formatação. O TypeScript verifica tipos, não estilo nem boas práticas. **Fato verificável:** os workflows rodam `npx vitest run` e o build, mas não `npm run lint`; o lint depende de execução manual (`make lint`). Correção: job de lint com falha em aviso (`--max-warnings=0`) e check obrigatório; opcionalmente *hook* de pré-commit.

- **Nota:** 7

**V2. Estratégia de testes para CI/CD (5.2)**

*Objetivo da pergunta:* verificar se, como autor dos critérios de aceitação, reconhece o limite da evidência produzida (casos por `curl`, UI não executada, A4 da Entrega 9). Verificar também se sabe transformar casos de aceitação manuais em testes automatizados no pipeline.

Você escreveu os critérios e conclusões de aceitação (commit `020c069`, `docs/ACEITACAO.md`). Como esses casos foram executados e que evidência ficou registrada? Como vocês sabem que o fluxo cliente -> produto -> pedido -> estoque -> dashboard funciona pela interface? Como transformaria esses casos em testes do pipeline?

- **Resposta esperada:** cada cenário agrupa casos derivados das funcionalidades do MVP, executados manualmente por `curl`, com log; os casos de UI não foram executados nesta rodada (`ACEITACAO.md:96`, A4 da Entrega 9); a ligação com as issues deveria ser explícita. Pela interface, a evidência é só a demonstração. Proposta: automatizar os casos de API como testes de integração (Supertest contra banco efêmero) e os fluxos de UI com Playwright ou Cypress no pipeline, mantendo a matriz caso × história × teste automatizado.

- **Nota:** 7

**V3. Projeto orientado a objetos (4.1) — geral, vulnerabilidade hipotética.**

*Objetivo da pergunta:* avaliar se sabe usar a hierarquia de erros OO da equipe para resolver um problema real de tratamento de erros: falhas do banco viram 500 com detalhes internos (A2 da Entrega 9). A pergunta verifica se relaciona a vulnerabilidade, a informação exposta e a solução de projeto.

Suponha que um usuário envie um pedido com um produto que não existe e o banco rejeite a operação. O que a API devolve hoje ao cliente e que informação isso expõe? Proponha uma solução de projeto que aproveite as classes de erro que a equipe já tem.

- **Resposta esperada:** o erro do `pg` não é `AppError`, então `handleError` responde 500 com `error.message` e o próprio objeto de erro no corpo (`createErrorBodyResponse(..., error.message, error)`), expondo nomes de tabelas, colunas, restrições e detalhes do banco (A2 da Entrega 9), além de retornar 500 para um erro do cliente. Solução: traduzir erros conhecidos do banco (código `23503` de FK, `23505` de unicidade) para subclasses de `AppError` com status 400, 404 ou 409 (por exemplo, `ForeignKeyViolationError`), registrar o erro completo só no log e devolver mensagem genérica para erros inesperados fora do ambiente de desenvolvimento. Testar os mapeamentos.

- **Nota:** 3

