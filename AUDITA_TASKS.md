# Audita | Checklist de implementação

Use junto com AUDITA_PROMPT.md. Copie para a raiz do Git e atualize os itens a cada entrega. Registre comando, resultado, ambiente e evidência sanitizada. Quando faltar workspace, marque o teste remoto como pendente e prossiga com o que for possível localmente.

**Primeiro marco:** cadastrar uma empresa, enviar um PDF, processar um lote, cadastrar uma pergunta, executar e ler a resposta com página de origem. Complete esse caminho antes de investir nas demais telas ou formatos.

**Segundo marco:** a mesma instalação suporta múltiplas empresas, dois modelos sobre o mesmo lote, XLSX, ZIP e retomada segura.

## Como escolher uma tarefa

A dificuldade estima o esforço de raciocínio para implementar e testar a tarefa com os pré-requisitos disponíveis. Considere a quantidade de sistemas envolvidos, os casos de falha e o impacto de uma implementação incorreta. A escala não determina prioridade, duração ou modelo de IA.

| Nível | Tarefas | Critério |
|---|---:|---|
| D1 · Simples | 4 | Mudança localizada, com resultado fácil de conferir. |
| D2 · Média | 9 | Implementação delimitada, com integração ou testes previsíveis. |
| D3 · Difícil | 11 | Vários componentes ou formatos, com validações e falhas relevantes. |
| D4 · Muito difícil | 9 | Isolamento, permissões, consistência entre sistemas ou recuperação de falhas com alto impacto. |

Para o GitHub, use uma issue por ID. Preserve o código AUD no título para detectar duplicatas. A descrição original define o escopo obrigatório. Os pré-requisitos indicam dependências técnicas diretas sugeridas, além dos marcos de cada etapa. Use o nível como etiqueta se disponível e mantenha-o no corpo da issue. Marque o item apenas após verificar o aceite.

## 1. Fundação · sem dependências

- [ ] **AUD-01 — Preparar a estrutura do repositório** · **D1 · Simples**
  - **Pré-requisitos** — Nenhum
  - **Descrição e requisitos** — Inspecionar Git e criar a estrutura de apps, biblioteca compartilhada, Jobs, migrations, scripts, resources, docs e tests. Incluir .gitignore e .env.example.
  - **Critério de aceite** — O Git ignora credenciais e artefatos de build. O arquivo de exemplo contém apenas nomes de variáveis e valores fictícios.

- [ ] **AUD-02 — Empacotar os apps e os Jobs com dependências reproduzíveis** · **D2 · Média**
  - **Pré-requisitos** — AUD-01
  - **Descrição e requisitos** — Configurar uv, locks, Ruff, pytest, build isolado dos apps e wheel dos Jobs. Executar testes de import a partir do artefato montado.
  - **Critério de aceite** — Cada app e a wheel importam a biblioteca compartilhada em ambiente limpo, fora do diretório de desenvolvimento.

- [ ] **AUD-03 — Verificar pré-requisitos do workspace** · **D3 · Difícil**
  - **Pré-requisitos** — AUD-01
  - **Descrição e requisitos** — Implementar preflight com checagem de CLI, autenticação, região, Lakebase, Volume, Warehouse, compute e modelos. Documentar o que exige administrador.
  - **Critério de aceite** — A verificação distingue recurso ausente, acesso negado e configuração inválida. Nenhum segredo aparece na saída.

- [ ] **AUD-04 — Automatizar os testes locais da POC** · **D2 · Média**
  - **Pré-requisitos** — AUD-02
  - **Descrição e requisitos** — Criar pipeline inicial de validação local com Postgres temporário, armazenamento e IA simulados apenas em testes.
  - **Critério de aceite** — Em um clone limpo, a suíte roda sem credenciais do Databricks. A configuração de DEV recusa os simuladores de teste.

**Aceite.** Um clone limpo reproduz o build e roda testes sem uma conta Databricks. O preflight aponta dependências ausentes sem revelar credenciais.

## 2. Infraestrutura e dados · depende de 1

- [ ] **AUD-05 — Declarar os recursos de DEV no Bundle** · **D3 · Difícil**
  - **Pré-requisitos** — AUD-02, AUD-03
  - **Descrição e requisitos** — Definir databricks.yml e target dev. Declarar os dois Apps, Jobs, recursos UC necessários e permissões. Validar com a CLI fixada.
  - **Critério de aceite** — O comando `databricks bundle validate -t dev` resolve referências dos dois apps e Jobs, sem caminhos locais quebrados.

- [ ] **AUD-06 — Configurar a criação ou reutilização do Lakebase** · **D3 · Difícil**
  - **Pré-requisitos** — AUD-05
  - **Descrição e requisitos** — Escolher Lakebase pelo Bundle ou projeto externo. Implementar a opção de reutilizar projeto existente e documentar CLI opcional. Garantir um único gestor do ciclo de vida de cada recurso.
  - **Critério de aceite** — O modo externo aponta para o projeto existente sem tentar criá-lo. No modo gerenciado, nova implantação não cria uma segunda instância.

- [ ] **AUD-07 — Versionar o schema PostgreSQL com Alembic** · **D3 · Difícil**
  - **Pré-requisitos** — AUD-04, AUD-06
  - **Descrição e requisitos** — Criar migrações Alembic das sete tabelas, FKs, checks e índices. Testar duplicidades, vínculo inválido entre empresa e lote e segunda execução de upgrade head.
  - **Critério de aceite** — Uma segunda migração preserva os dados. O banco rejeita uma chave duplicada e uma execução vinculada ao lote de outra empresa.

- [ ] **AUD-08 — Criar o Volume e as quatro tabelas Delta** · **D2 · Média**
  - **Pré-requisitos** — AUD-05
  - **Descrição e requisitos** — Criar Managed Volume e DDL das quatro tabelas Delta. Testar bootstrap repetido e validar colunas e tipos.
  - **Critério de aceite** — Duas execuções consecutivas preservam uma linha de teste e confirmam o schema esperado, inclusive os tipos de vetor e evidência.

- [ ] **AUD-09 — Configurar identidades e privilégios mínimos** · **D4 · Muito difícil**
  - **Pré-requisitos** — AUD-06, AUD-07, AUD-08
  - **Descrição e requisitos** — Configurar identidades, papel de migração, grants mínimos, OAuth e renovação. Documentar quem pode criar a primeira empresa e publicar o primeiro modelo.
  - **Critério de aceite** — Os dois apps conectam com identidades próprias após renovação de credenciais. Uma escrita pelo Viewer é negada e o usuário de migração permanece separado.

**Aceite.** Migrações repetíveis preservam dados. Os apps conectam com suas próprias identidades. O Viewer não pode gravar. Identifique separadamente os testes que ainda dependem de DEV.

## 3. Empresa primeiro · depende de 2

- [ ] **AUD-10 — Cadastrar e selecionar empresas com busca paginada** · **D2 · Média**
  - **Pré-requisitos** — AUD-07, AUD-09
  - **Descrição e requisitos** — Criar tela Empresas com busca paginada, cadastro simples e seleção explícita. Criar empresa e vínculo do administrador em uma transação. Testar 120 empresas sintéticas e nomes iguais.
  - **Critério de aceite** — A busca distingue homônimos pelo código. Uma falha ao vincular o administrador desfaz o cadastro da empresa.

- [ ] **AUD-11 — Autorizar operações por empresa e papel** · **D4 · Muito difícil**
  - **Pré-requisitos** — AUD-07, AUD-09
  - **Descrição e requisitos** — Implementar verificação de vínculo e papel no backend e script para conceder ou revogar acesso. Testar revogação durante a sessão.
  - **Critério de aceite** — Após revogação, a próxima operação da sessão é negada. Um VIEWER não consegue iniciar processamento nem alterando os parâmetros da requisição.

- [ ] **AUD-12 — Isolar a sessão ao selecionar ou trocar de empresa** · **D3 · Difícil**
  - **Pré-requisitos** — AUD-10, AUD-11
  - **Descrição e requisitos** — Exigir empresa em Nova auditoria, Arquivos, Histórico e Resultados. Zerar dados privados da sessão ao trocar a seleção. Cobrir links diretos e ausência de empresas.
  - **Critério de aceite** — Ao trocar de empresa, lote, uploads pendentes e resultados anteriores desaparecem. Um link direto de outra empresa é recusado no servidor.

- [ ] **AUD-13 — Orientar o usuário quando ainda não há dados** · **D1 · Simples**
  - **Pré-requisitos** — AUD-12
  - **Descrição e requisitos** — Mostrar estados vazios de arquivos, modelos e execuções. Sem modelos, oferecer “Criar primeiro modelo” para gestores. Manter execução bloqueada com motivo visível.
  - **Critério de aceite** — A instalação vazia abre sem exceções. Um gestor vê a opção de cadastrar um modelo e o botão de execução informa o pré-requisito ausente.

**Aceite.** Partindo do banco vazio, o usuário autorizado cria e seleciona a empresa. Nenhuma tela exibe arquivos de outra empresa ou quebra com uma lista vazia.

## 4. Documentos · depende de 3

- [ ] **AUD-14 — Enviar um PDF e registrar o lote no Volume** · **D2 · Média**
  - **Pré-requisitos** — AUD-08, AUD-11, AUD-12
  - **Descrição e requisitos** — Receber PDF avulso, registrar lote, validar upload e gravar no Volume com IDs seguros. Mostrar “Enviar arquivos” e “Processar lote” como ações separadas.
  - **Critério de aceite** — O upload válido fica em UPLOADED sem disparar o Job. Um arquivo inválido não cria um lote utilizável nem sobrescreve outro arquivo.

- [ ] **AUD-15 — Processar PDFs com rastreabilidade por página** · **D3 · Difícil**
  - **Pré-requisitos** — AUD-14
  - **Descrição e requisitos** — Implementar process_dataset com manifesto, autorização, status por documento e prevenção de duplicação. Persistir parsing com referências de página.
  - **Critério de aceite** — Repetir a tentativa não duplica documentos. O texto mantém a página de origem e uma falha de extração impede READY.

- [ ] **AUD-16 — Recuperar evidências vetoriais no escopo autorizado** · **D4 · Muito difícil**
  - **Pré-requisitos** — AUD-15
  - **Descrição e requisitos** — Criar chunks, embeddings e recuperação exata por empresa, lote e ingestão. Rejeitar vetores inválidos e validar todos os IDs recuperados.
  - **Critério de aceite** — A busca exclui um trecho mais similar de outro lote antes de aplicar top_k. Vetores com dimensão incorreta são rejeitados.

- [ ] **AUD-17 — Mostrar lotes disponíveis na tela Arquivos** · **D1 · Simples**
  - **Pré-requisitos** — AUD-14, AUD-15, AUD-16
  - **Descrição e requisitos** — Exibir o lote em Arquivos e permitir sua seleção quando READY. Bloquear processamento parcial, vazio ou falho.
  - **Critério de aceite** — Somente um lote READY pode seguir para Nova auditoria. Os demais exibem estado e motivo do bloqueio.

**Aceite.** Um PDF textual chega a READY. Uma busca recupera o texto e a página corretos. Repetir a mesma tentativa não duplica trechos.

## 5. Primeiro resultado · depende de 4

- [ ] **AUD-18 — Publicar e versionar questionários de auditoria** · **D3 · Difícil**
  - **Pré-requisitos** — AUD-07, AUD-11, AUD-13
  - **Descrição e requisitos** — Implementar modelos globais, rascunho, editor de perguntas, publicação e nova versão. Preservar lote e selecionar o modelo recém-publicado.
  - **Critério de aceite** — O sistema recusa uma versão vazia. Ao publicar uma segunda versão, preserva a anterior e mantém o lote selecionado.

- [ ] **AUD-19 — Disparar a auditoria uma única vez por solicitação** · **D4 · Muito difícil**
  - **Pré-requisitos** — AUD-17, AUD-18
  - **Descrição e requisitos** — Implementar resumo e botão de execução, request_id idempotente, snapshot e disparo confiável de execute_audit.
  - **Critério de aceite** — Clique duplo e nova tentativa após timeout produzem uma execução lógica. Uma nova solicitação explícita pode repetir a mesma combinação.

- [ ] **AUD-20 — Validar respostas da IA e suas citações** · **D4 · Muito difícil**
  - **Pré-requisitos** — AUD-16, AUD-19
  - **Descrição e requisitos** — Executar uma pergunta com RAG e validar resposta, trecho literal e origem. Rejeitar referências inventadas. Testar pergunta sem evidência.
  - **Critério de aceite** — O backend confere o trecho na fonte recuperada. Uma referência inventada é recusada e falta de prova gera INSUFFICIENT_EVIDENCE.

- [ ] **AUD-21 — Persistir respostas e reconciliar Delta com PostgreSQL** · **D4 · Muito difícil**
  - **Pré-requisitos** — AUD-20
  - **Descrição e requisitos** — Gravar por MERGE em results.audit_answers, reconciliar os IDs e atualizar results.audit_runs com contagens e conclusão preliminar.
  - **Critério de aceite** — Repetir a gravação não duplica respostas. COMPLETED exige todos os IDs previstos, contagens corretas e conclusão persistida.

- [ ] **AUD-22 — Demonstrar a primeira auditoria de ponta a ponta** · **D2 · Média**
  - **Pré-requisitos** — AUD-21
  - **Descrição e requisitos** — Demonstrar o primeiro marco com PDF sintético. Se houver DEV autorizado, executar com parser e endpoints reais. Registrar separadamente o que rodou com simulações.
  - **Critério de aceite** — O roteiro parte da instalação vazia e chega a uma resposta com página verificável. O registro distingue teste local de execução em DEV.

**Aceite.** A execução gera uma resposta com prova verificável. Dois cliques não criam duas execuções. Ausência de evidência não vira não conformidade.

## 6. Histórico, Viewer e isolamento · depende de 5

- [ ] **AUD-23 — Exibir o histórico e acompanhar execuções** · **D2 · Média**
  - **Pré-requisitos** — AUD-19, AUD-21
  - **Descrição e requisitos** — Implementar Histórico com progresso, filtros, falhas, retry e link para o segundo app. Confirmar continuidade após fechar o navegador.
  - **Critério de aceite** — Ao reabrir o app, o progresso reflete o estado persistido. A tela permite filtrar execuções e encaminhar falhas para retomada.

- [ ] **AUD-24 — Apresentar resultados e evidências no Viewer** · **D3 · Difícil**
  - **Pré-requisitos** — AUD-11, AUD-21
  - **Descrição e requisitos** — Implementar Viewer somente leitura com resumo, evidências expansíveis e classificação filtrável. Revalidar empresa e execução no servidor.
  - **Critério de aceite** — O filtro separa falhas técnicas de evidência insuficiente. O acesso direto a uma execução alheia é recusado, inclusive com ID válido.

- [ ] **AUD-25 — Recuperar execuções interrompidas entre os dois bancos** · **D4 · Muito difícil**
  - **Pré-requisitos** — AUD-21, AUD-23
  - **Descrição e requisitos** — Simular falha após gravar Delta e antes de atualizar Postgres. Retomar sem repetir perguntas concluídas. Simular falha apenas na conclusão.
  - **Critério de aceite** — Após cada falha simulada, as contagens convergem. A repetição da síntese não aciona novamente o modelo para perguntas já respondidas.

- [ ] **AUD-26 — Verificar reutilização dos documentos e histórico de versões** · **D2 · Média**
  - **Pré-requisitos** — AUD-18, AUD-21
  - **Descrição e requisitos** — Executar outro modelo no mesmo lote. Confirmar que parsing e embeddings dos documentos não foram repetidos. Confirmar que editar modelo não altera o resultado histórico.
  - **Critério de aceite** — A segunda auditoria faz zero chamadas de parsing e embeddings documentais. A primeira continua exibindo as perguntas originais.

- [ ] **AUD-27 — Testar isolamento entre empresas, lotes e sessões** · **D4 · Muito difícil**
  - **Pré-requisitos** — AUD-12, AUD-16, AUD-24
  - **Descrição e requisitos** — Testar dois lotes da mesma empresa e um de outra empresa com nomes iguais e marcadores distintos. Inspecionar os trechos antes do LLM e os dados do Viewer. Adulterar IDs, alternar empresa e testar duas sessões simultâneas.
  - **Critério de aceite** — Nenhum marcador externo chega ao modelo ou ao Viewer. Retirar o filtro de lote em um teste controlado faz a suíte falhar.

**Aceite.** Zero marcadores de outro escopo em contexto, resposta, evidência, histórico e links. O teste deve falhar se o filtro por dataset for removido.

## 7. Formatos adicionais e entrega DEV · depende de 6

- [ ] **AUD-28 — Ingerir múltiplos arquivos e todas as abas do Excel** · **D3 · Difícil**
  - **Pré-requisitos** — AUD-14, AUD-15, AUD-16
  - **Descrição e requisitos** — Completar upload múltiplo e XLSX com todas as abas, números reais das linhas e dados estruturados. Tratar valores ausentes e fórmulas sem cache.
  - **Critério de aceite** — Uma planilha com duas abas conserva valores e linhas reais em ambas. Fórmulas sem resultado salvo são sinalizadas, sem imputar zero.

- [ ] **AUD-29 — Calcular pagamentos sem aprovação sobre a planilha completa** · **D2 · Média**
  - **Pré-requisitos** — AUD-20, AUD-28
  - **Descrição e requisitos** — Criar regra STRUCTURED de pagamentos sem aprovação. Conferir R$ 350,00 com duas linhas válidas, sem usar top_k para calcular o total.
  - **Critério de aceite** — Dois pagamentos não aprovados de R$ 100,00 e R$ 250,00 somam R$ 350,00, mesmo com top_k igual a 1. Um aprovado de R$ 900,00 fica de fora.

- [ ] **AUD-30 — Validar e extrair ZIPs com segurança** · **D3 · Difícil**
  - **Pré-requisitos** — AUD-14, AUD-28
  - **Descrição e requisitos** — Implementar ZIP opcional com PDF e XLSX. Testar corrupção, excesso de tamanho, nomes repetidos, travessia, ZIP aninhado e formato desconhecido. Mostrar somente formatos efetivamente suportados.
  - **Critério de aceite** — Um ZIP válido gera documentos rastreáveis. Entradas bloqueadas não escrevem fora do destino e nenhum lote incompleto chega a READY.

- [ ] **AUD-31 — Testar instruções maliciosas e falhas dos serviços de IA** · **D3 · Difícil**
  - **Pré-requisitos** — AUD-15, AUD-20, AUD-28, AUD-30
  - **Descrição e requisitos** — Validar conteúdo com instruções maliciosas, falha de parsing e indisponibilidade de endpoint. Não vazar conteúdo ou tokens nos logs.
  - **Critério de aceite** — Instruções no documento não alteram o escopo. Uma indisponibilidade gera falha técnica recuperável e os logs não contêm dados do arquivo.

- [ ] **AUD-32 — Automatizar a implantação e reimplantação em DEV** · **D4 · Muito difícil**
  - **Pré-requisitos** — AUD-04, AUD-05, AUD-06, AUD-09, AUD-25, AUD-26, AUD-27, AUD-29, AUD-30, AUD-31
  - **Descrição e requisitos** — Completar Azure Pipelines e documentação de Build Validation. Executar deploy DEV autorizado, migrações, grants, bundle run dos dois apps e smoke tests. Repetir o deploy preservando dados.
  - **Critério de aceite** — Um PR não provisiona recursos. Duas implantações autorizadas preservam os dados e passam nos testes básicos dos dois apps.

- [ ] **AUD-33 — Documentar a instalação, a demonstração e os limites da POC** · **D1 · Simples**
  - **Pré-requisitos** — AUD-22, AUD-32
  - **Descrição e requisitos** — Finalizar README, roteiro de demonstração, custos dependentes do ambiente, limitações, links reais se existirem e evidências dos testes. Registrar bloqueios remotos específicos.
  - **Critério de aceite** — O README permite repetir a demonstração e identifica claramente os testes reais, os simulados e os bloqueios ainda abertos.

**Aceite.** Nova instalação vazia e demonstração sintética funcionam conforme o prompt. A segunda implantação preserva empresas, arquivos e resultados. Sem teste real, declarar “Validação em DEV pendente”.

## Registro de execução

| Etapa | Ambiente | Comando ou teste | Resultado observado | Evidência ou pendência |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |
| 5 | | | | |
| 6 | | | | |
| 7 | | | | |

**Fora da POC.** Excel de saída, chatbot, fluxo de aprovação, dashboards externos, índice vetorial dedicado, novos ambientes e infraestrutura Terraform. Reavaliar depois de demonstrar os dois marcos.
