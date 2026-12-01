# Avaliação da Entrega 9 - Release Candidate

## Identificação

- Equipe: es2-2026_2-equipe-2
- Projeto: AURA ERP — gestão de operações logísticas em distribuidoras
- Entrega: 9 - Release Candidate
- Repositório confirmado pela configuração: `IFSC-ES2/es2-2026_2-equipe-2`
- Pull request avaliado: [#217](https://github.com/IFSC-ES2/es2-2026_2-equipe-2/pull/217), `entrega-9` → `main`.
- Versão avaliada: `5008155`, merge do PR #217 em 19/11/2026 às 00h06 (UTC−3); HEAD da branch `entrega-9` em `eef1e8e`.
- Prazo: 18/11/2026.
- Release esperada: `v1.0.0-rc.1`

## Documentos Consultados

- `README.md`, `USO-IA.md` e `.env.example`.
- `.github/pull_request_template.md` e workflows `build-check.yaml`, `test-check.yaml`, `check-branch-name.yaml` e `check-branch-name-pr-main.yaml`.
- `docs/ACEITACAO.md`, `docs/RETROSPECTIVA.md`, `docs/APRESENTACAO.md`, `docs/DEPLOY.md`, `docs/ARQUITETURA.md` e `docs/CI.md`.
- `docs/METRICAS.md`, `docs/metricas/M-01.md` a `M-06.md`, `docs/riscos.md` e `docs/CONTRIBUICOES-S5.md`.
- `docs/adrs/ADR-0001` a `ADR-0008`.
- `docs/entregas/sprint-4.md`.
- `docs/aceitacao/evidencias/execucao-manual-api.log`, `execucao-frontend.log` e `execucao-unitarios-api.log`.
- `Makefile`, `docker-compose.yaml`, `docker-compose.dev.yaml`, `docker-compose.prod.yaml`, `conf/nginx.conf.template` e `conf/init-db.sql`.
- Código e testes de `api-estoque/` e `frontend/`.
- PR #217, checks do GitHub Actions, rulesets e [release `v1.0.0-rc.1`](https://github.com/IFSC-ES2/es2-2026_2-equipe-2/releases/tag/v1.0.0-rc.1).

## 1. Descrição — Resumo da Entrega

O MVP declarado é um ERP logístico com cadastro de clientes, controle de estoque e conferência. O recorte entregue implementa CRUD de clientes, produtos, categorias e pedidos/vendas, baixa e estorno transacional de estoque, dashboard analítico, Swagger e execução conteinerizada. A própria documentação reconhece que conferência, histórico de movimentações, inativação de clientes, estoque por depósito e entrada auditável permanecem ausentes ou adiados (`docs/ACEITACAO.md:131–133`; `docs/RETROSPECTIVA.md:80–116`; `docs/APRESENTACAO.md:75–85`).

A RC possui retrospectiva, matriz de aceitação com logs, roteiro de apresentação, release identificável e fluxo principal funcional de cliente → produto → pedido → estoque → dashboard. Persistem defeitos de tratamento de erros, divergência de contrato do dashboard, ausência de execução dos cenários de UI, CI sem execução na `main` e ambiente publicado restrito à rede do IFSC.

O merge ocorreu às 00h06 de 19/11 e a release foi publicada às 00h13, minutos após o prazo de 18/11, o que foi tolerado.

## 2. Itens Obrigatórios da Entrega

### 2.1 Revisão final e retrospectiva do projeto

- **Atendido:** `docs/RETROSPECTIVA.md:1–142` compara o planejado com o entregue, registra mudanças de escopo e funcionalidades ausentes ou adiadas e traz retrospectiva sobre processo, colaboração, riscos e qualidade.
- **Parcialmente atendido:** o README mantém a definição original do MVP como essencial (`README.md:104–124`), em desacordo com o recorte reconhecido na retrospectiva (A1).

### 2.2 MVP completo e integrado

- **Atendido:** o fluxo central é integrado e demonstrável; CRUD e pedidos/vendas estão descritos em `README.md:150–175`, e a baixa e o estorno de estoque são transacionais em `api-estoque/src/repositories/Pedido.repository.ts`.
- **Parcialmente atendido:** partes declaradas como essenciais — conferência, histórico de movimentações e inativação de cliente — não foram implementadas (A1).

#### A1 — MVP declarado não foi completado

- **Categoria:** aderência aos requisitos e escopo.
- **Relevância:** alta.
- **Evidência:** `README.md:104–124` inclui clientes, estoque e conferência, com histórico e inativação; `docs/ACEITACAO.md:131–133`, `docs/RETROSPECTIVA.md:80–91` e `docs/APRESENTACAO.md:75–85` reconhecem a ausência de conferência, histórico, inativação, depósito e entrada auditável. Inativação de cliente não possui campo nem rota correspondente.
- **Impacto:** o fluxo central é demonstrável, mas a RC não corresponde ao MVP declarado. A transparência das limitações evita tratar as ausências como ocultação, mas não elimina o impacto dos requisitos não entregues.
- **Recomendação:** atualizar de forma consistente o escopo efetivo em README, backlog, aceitação e apresentação, distinguindo MVP original, replanejamento e pendências.

### 2.3 Hardening do sistema

- **Atendido:** há alertas de estoque mínimo, padronização de tabelas, correções de deploy/workflow e testes unitários relevantes; limitações conhecidas estão em `docs/APRESENTACAO.md` e na release.
- **Parcialmente atendido:** permanecem erros 500 com exposição de detalhes internos em conflitos esperados (A2).

#### A2 — Hardening mantém erros 500 e exposição de detalhes internos

- **Categoria:** qualidade técnica e segurança.
- **Severidade:** média; comportamento registrado pela própria equipe nos logs de aceitação.
- **Evidência:** SKU duplicado retorna 500 com código PostgreSQL `23505`; exclusão de cliente com pedido retorna 500 em vez de 409 (`docs/ACEITACAO.md:113, 122`; `docs/aceitacao/evidencias/execucao-manual-api.log:45–47, 89–92`). O tratamento de `23503` é desigual entre serviços e o handler propaga `error.message`.
- **Impacto:** a API expõe detalhes internos e não fornece contratos de erro adequados para conflitos esperados.
- **Recomendação:** mapear unicidade e integridade referencial para respostas controladas, ocultar detalhes do banco e adicionar testes HTTP contra PostgreSQL.

### 2.4 Integração contínua obrigatória

- **Atendido:** os workflows `build-check` e `test-check` executam build e testes de API e frontend em pull requests; há validação do nome da branch. Os checks do PR #217 passaram, e os rulesets `build-check` e `test-check` os tornam obrigatórios.
- **Não atendido:** nenhum workflow executa em alterações no ramo principal; não há run de push na `main` (A3).

#### A3 — CI não executa no ramo principal

- **Categoria:** testes e verificação.
- **Relevância:** média.
- **Evidência:** os gatilhos na tag são `pull_request` (`build-check.yaml`, `test-check.yaml`, `check-branch-name.yaml`) e `pull_request_target` (`check-branch-name-pr-main.yaml`); não há `push` para `main`. A consulta de runs com evento `push` na `main` retornou lista vazia. `docs/CI.md` não corresponde integralmente aos workflows existentes.
- **Impacto:** o resultado integrado em `main` após o merge não é verificado automaticamente, contrariando o item obrigatório do enunciado.
- **Recomendação:** acrescentar `push` em `main` aos workflows de build e testes e alinhar `docs/CI.md`.

### 2.5 Testes de aceitação

- **Atendido:** `docs/ACEITACAO.md` define casos com rastreabilidade e registra 23 aprovados, dois aprovados com ressalvas e cinco reprovados (`docs/ACEITACAO.md:135–142`), com logs versionados em `docs/aceitacao/evidencias/`. A documentação registra 154 testes de API e 135 de frontend.
- **Parcialmente atendido:** os casos de UI não foram executados (A4).

#### A4 — Testes de aceitação não cobrem a UI

- **Categoria:** testes e verificação.
- **Relevância:** média.
- **Evidência:** `docs/ACEITACAO.md:96` informa que os casos de UI não foram executados; os logs versionados comprovam API e suítes automatizadas, não o fluxo completo no navegador.
- **Impacto:** clientes, estoque, vendas e dashboard não têm aceitação visual comprovada para a RC.
- **Recomendação:** executar e registrar os cenários de UI no ambiente entregue, vinculando resultados ao commit/tag.

### 2.6 Ambiente de execução acessível

- **Atendido:** a release indica a aplicação, o Swagger e o healthcheck em VM e instrui a execução local com `make prod`; `docs/DEPLOY.md`, `Makefile` e os arquivos Compose permitem reproduzir o ambiente.
- **Parcialmente atendido:** o ambiente publicado só é acessível dentro da rede do IFSC; em 23/11/2026, a consulta GET ao healthcheck a partir de rede externa não obteve resposta. A topologia documentada diverge da configurada (A5).

#### A5 — Deploy e arquitetura documentados não coincidem com a configuração

- **Categoria:** deploy e arquitetura.
- **Relevância:** média.
- **Evidência:** `docs/DEPLOY.md:27–35, 74–82` promete HTTPS em 4443, mas `conf/nginx.conf.template:8–10` só possui `listen 80`; o Compose publica diretamente API e frontend além do Nginx, contrariando a descrição de ponto único de entrada. `PORT_WEB` não é efetivamente usado pelo Dockerfile do frontend.
- **Impacto:** a instalação reproduz uma topologia diferente da documentada e pode induzir validações incorretas de segurança e acesso.
- **Recomendação:** configurar TLS e portas de forma reproduzível ou remover as promessas; alinhar Compose, Dockerfiles, Nginx, arquitetura e DEPLOY.

### 2.7 Revisão final da documentação

- **Atendido:** README, deploy, arquitetura, ADRs 0001 a 0008 (incluindo padrões OO em `ADR-0007`), métricas, riscos e `USO-IA.md` estão presentes e foram atualizados.
- **Parcialmente atendido:** o contrato do dashboard diverge da implementação e as métricas não fecham a RC (A6, A7); a documentação de CI e de deploy também diverge (A3, A5).

#### A6 — Contrato do dashboard diverge entre documentação e implementação

- **Categoria:** documentação e implementação.
- **Relevância:** média.
- **Evidência:** `README.md:159` documenta `periodo=1W|1M|3M|1Y`, mas `api-estoque/src/services/Dashboard.service.ts` valida `30`, `90` ou `365`; `docs/ACEITACAO.md:126` e o log de execução registram a rejeição do formato documentado.
- **Impacto:** consumidores que seguem o README fazem requisições inválidas.
- **Recomendação:** definir um único contrato e alinhar README, frontend, Swagger, serviço e testes.

#### A7 — Métricas não estão reconciliadas com a RC

- **Categoria:** métricas e documentação.
- **Relevância:** média.
- **Evidência:** `docs/metricas/M-04.md:21` informa 133 testes frontend e 287 no total, enquanto `execucao-frontend.log:1` informa 135 testes; M-01 a M-06 não apresentam fechamento específico da Entrega 9.
- **Impacto:** dificulta verificar a evolução e a confiabilidade quantitativa da entrega.
- **Recomendação:** registrar comando, commit, amostra e resultado final de cada métrica, distinguindo medições intermediárias e finais.

### 2.8 Preparação para apresentação final

- **Atendido:** `docs/APRESENTACAO.md:1–103` fornece cenário, dados, roteiro, plano B, limitações e pendências; a versão a demonstrar está identificada pela tag `v1.0.0-rc.1`.

### 2.9 Fluxo de trabalho evidenciado no repositório

- **Atendido:** PR #217 integrou `entrega-9` à `main` por merge commit, com aprovação de Isac e checks verdes. A API confirmou rulesets ativos para `main` e `entrega-*` (`no-commits-on-main`, `no-commits-on-entrega-*`, `build-check` e `test-check`), que bloqueiam atualização direta e force push, exigem PR e aprovação e, nos fluxos aplicáveis, checks de build, testes e nome de branch.
- **Parcialmente atendido:** a revisão não tem discussão técnica substantiva, e os commits relevantes ficaram concentrados entre 16 e 19/11 (A8).

#### A8 — Processo concentrado no fechamento

- **Categoria:** processo GitHub.
- **Relevância:** baixa.
- **Evidência:** PR #217 foi aberto às 23h52 de 18/11 e integrado às 00h06 de 19/11 (UTC−3), 14 minutos depois, o que foi tolerado como dentro do prazo. A aprovação não contém comentários técnicos.
- **Impacto:** a integração é rastreável e protegida por regras, mas a concentração reduz previsibilidade e o tempo de revisão.
- **Recomendação:** distribuir implementação e validação ao longo da sprint e registrar revisões técnicas com comentários e evidências.

### 2.10 Release Candidate

- **Atendido:** a release `v1.0.0-rc.1` aponta para `5008155`, merge do PR #217, e descreve funcionalidades entregues, correções e melhorias, documentação e processo, ambiente de teste, limitações conhecidas e contribuidores.
- **Parcialmente atendido:** publicada às 00h13 de 19/11, minutos após o prazo, o que foi tolerado; não foi marcada como pré-release no GitHub, e o ambiente indicado só é acessível na rede do IFSC.

### 2.11 Registro de contribuição individual

- **Atendido:** `docs/CONTRIBUICOES-S5.md` registra atividades por integrante.
- **Parcialmente atendido:** a comprovação das contribuições declaradas por commits, PRs e revisões é desigual entre os integrantes.

#### Análise das Contribuições Individuais

Notas de contribuição são distintas da nota coletiva. Foram consideradas relevância, oportunidade, periodicidade, responsabilidades, integração, revisões e comunicação rastreável; não são calculadas por contagem bruta de commits.

- **Bernardo Amaral Lisboa:** contribuiu com integração, retrospectiva, registro de contribuições e aprovações. A atividade ficou concentrada no fechamento e há pouca evidência de implementação técnica, testes ou comentários detalhados de revisão.

- **Daniel Luiz da Rocha Cordeiro:** implementou o alerta de estoque e trabalhou em métricas, README e integração, além de ser autor do PR final. Contribuição tecnicamente relevante e diversificada, embora concentrada no fechamento.

- **Isac Lehmkuhl dos Santos:** trabalhou em workflows, padronização de tabelas, URL configurável, deploy, Makefile, documentação e integração, e aprovou o PR final. É a contribuição mais ampla da etapa, com concentração temporal e revisões pouco comentadas.

- **Monica Cancellier:** atualizou o README como parte da revisão documental. A participação é rastreável, porém pequena, tardia e sem evidência de implementação, testes ou revisões técnicas.

- **Victor Eduardo Peixer Munarim:** produziu testes e evidências de aceitação, métricas e o roteiro de apresentação. O trabalho é relevante para QA, mas sem execução comprovada da UI e concentrado no fechamento.

**Colaboração e limites:** a concentração de atividade entre 16 e 19/11 é fato rastreável; não foi presumido prejuízo específico a dependências além da redução do tempo de revisão e integração.

## 3. Critérios de Avaliação (10 pts)

### Nota da Entrega

| Critério                                                         |   Máximo |    Nota |
| ---------------------------------------------------------------- | -------: | ------: |
| Revisão final e retrospectiva, com escopo comparado ao planejado |      1,0 |     0,8 |
| MVP completo, integrado e demonstrável                           |      2,0 |     1,3 |
| Hardening, correções e limitações documentadas                   |      1,0 |     0,6 |
| CI em PRs e no ramo principal, com testes e checks               |      1,5 |     1,1 |
| Testes de aceitação definidos, associados e executados           |      1,5 |     1,0 |
| Ambiente acessível ou reprodutível, com instruções e credenciais |      1,0 |     0,6 |
| Documentação final revisada                                      |      1,0 |     0,6 |
| Fluxo de trabalho, checks, merge e release `v1.0.0-rc.1`         |      1,0 |     0,8 |
| **Total**                                                        | **10,0** | **6,8** |

### Justificativa da Nota

**Nota coletiva: 6,8/10,0.** A equipe entregou um fluxo central funcional, arquitetura organizada, testes automatizados relevantes, aceitação com logs versionados, roteiro de apresentação, infraestrutura conteinerizada reproduzível e integração Git com checks obrigatórios e rulesets. O produto é demonstrável e a RC é identificável.

A nota fica abaixo da faixa de excelência porque o MVP declarado permanece incompleto (A1), há erros 500 com exposição de detalhes internos (A2), o CI não executa na `main` (A3), a UI não foi aceita em execução (A4), o ambiente publicado não é acessível fora da rede do IFSC e diverge da topologia documentada (A5), o contrato do dashboard diverge do README (A6) e as métricas não foram reconciliadas (A7).

### Notas Individuais

Escala 0–10, considerando conteúdo, relevância, aderência às responsabilidades, periodicidade/oportunidade, integração, revisão, comunicação e apoio aos colegas; não são proporcionais à contagem de commits.

| Integrante                    | Nota individual | Justificativa resumida                                                                                     |
| ----------------------------- | --------------: | ---------------------------------------------------------------------------------------------------------- |
| Bernardo Amaral Lisboa        |         **7,0** | Integração, retrospectiva, registro de contribuições e aprovações; pouca implementação técnica e revisão sem comentários. |
| Daniel Luiz da Rocha Cordeiro |         **8,7** | Alerta de estoque, métricas, README, integração e autoria do PR final; concentrado no fechamento.          |
| Isac Lehmkuhl dos Santos      |         **8,8** | Workflows, tabelas, deploy, Makefile, documentação e integração; contribuição mais ampla, revisões pouco comentadas. |
| Monica Cancellier             |         **5,5** | Atualização do README; participação pequena, tardia e sem implementação, testes ou revisões.               |
| Victor Eduardo Peixer Munarim |         **7,8** | Testes e evidências de aceitação, métricas e roteiro; sem execução da UI e concentrado no fechamento.      |

### Notas Compostas por Integrante

A nota composta da Entrega 9 combina 30% da nota coletiva e 70% da contribuição individual, com peso 10 para a entrega, em continuidade ao registro das Entregas 5–8. A média parcial está registrada em `NOTAS.md`.

`nota composta = (nota coletiva × 0,30) + (nota individual × 0,70)`

| Integrante                    | Coletiva | Individual |                              Cálculo | Nota composta |
| ----------------------------- | -------: | ---------: | -----------------------------------: | ------------: |
| Bernardo Amaral Lisboa        |      6,8 |        7,0 | `(6,8 × 0,30) + (7,0 × 0,70) = 6,94` |       **6,9** |
| Daniel Luiz da Rocha Cordeiro |      6,8 |        8,7 | `(6,8 × 0,30) + (8,7 × 0,70) = 8,13` |       **8,1** |
| Isac Lehmkuhl dos Santos      |      6,8 |        8,8 | `(6,8 × 0,30) + (8,8 × 0,70) = 8,20` |       **8,2** |
| Monica Cancellier             |      6,8 |        5,5 | `(6,8 × 0,30) + (5,5 × 0,70) = 5,89` |       **5,9** |
| Victor Eduardo Peixer Munarim |      6,8 |        7,8 | `(6,8 × 0,30) + (7,8 × 0,70) = 7,50` |       **7,5** |

## 4. Observações

### Observações sobre Uso de IA

`USO-IA.md` registra usos de Claude, Gemini e Antigravity até 17/11/2026 para código, testes, dashboard, Swagger, deploy, aceitação e documentação (`USO-IA.md:178–236`). Os artefatos citados existem em sua maioria e o tipo de apoio declarado é compatível com os arquivos e mudanças observados. As validações são frequentemente genéricas e nem sempre vinculam commit, PR, responsável ou relatório; o alerta de estoque e parte da consolidação final não estão claramente associados a um registro específico.

**Conclusão explícita:** `USO-IA.md` é **substancialmente compatível** com os artefatos entregues, sem evidência suficiente de uso de IA não declarado. Há, contudo, divergência de rastreabilidade: registros incompletos e validações sem evidência reproduzível reduzem a precisão da declaração, o que foi considerado no critério documental.

### Recomendações para a Equipe

- Reconciliar o MVP declarado com o escopo efetivamente entregue e atualizar README, backlog, aceitação e apresentação.
- Implementar tratamento controlado para unicidade e integridade referencial, sem expor mensagens do PostgreSQL.
- Executar o CI também em push na `main` e alinhar `docs/CI.md` aos workflows.
- Executar e versionar a aceitação da UI no navegador, vinculada à tag da RC.
- Disponibilizar o ambiente para acesso externo até a apresentação final ou documentar formalmente como o professor pode validá-lo; corrigir a topologia documentada de HTTPS, Nginx e portas.
- Alinhar o contrato `periodo` entre README, frontend, Swagger, serviço e testes.
- Fechar métricas com comandos, commit, amostra e resultados reconciliados.
- Distribuir o trabalho ao longo da sprint e tornar as revisões de PR tecnicamente mais informativas.
