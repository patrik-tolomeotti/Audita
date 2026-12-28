# Audita · Diretrizes de design e experiência do usuário

Este guia orienta os dois aplicativos em Python e Streamlit no Databricks Apps. Em **Gestão**, o auditor escolhe a empresa, prepara um lote de documentos e executa um questionário. Em **Resultados**, ele confere a conclusão preliminar e verifica as fontes de cada resposta.

A interface deve deixar três informações sempre claras ao auditor.

- Qual empresa e qual lote estão em análise?
- Qual é a próxima ação disponível?
- Qual documento sustenta cada conclusão?

## 1. Referências visuais

As 11 imagens ficam no pacote local, em `docs/ui/`. Os caminhos da tabela são relativos a essa pasta. As imagens contêm exemplos fictícios. Não fixe no código nomes, identificadores, limites de aprovação ou contagens dos exemplos.

Antes de editar uma tela, abra a imagem correspondente e confira os estados relacionados. **O repositório pode conter apenas os arquivos Markdown.** Se os PNGs não estiverem disponíveis, siga este guia e os componentes existentes. Registre a comparação visual como pendente. Não publique imagens, capturas ou documentos de clientes sem autorização.

| Arquivo local | O que conferir |
|---|---|
| `01-Gestao/01-Empresas.png` | Busca, paginação, seleção explícita e cadastro simples |
| `01-Gestao/02-Arquivos.png` | Lotes da empresa e documentos expandidos |
| `01-Gestao/03-Novo-lote.png` | Nome, área de envio, arquivos selecionados e remoção |
| `01-Gestao/04-Nova-auditoria-sem-modelo.png` | Primeiro acesso sem questionário publicado |
| `01-Gestao/05-Modelos-de-auditoria.png` | Lista, versões, perguntas e ações por estado |
| `01-Gestao/06-Editar-modelo.png` | Ordenação, instruções e método por pergunta |
| `01-Gestao/07-Nova-auditoria.png` | Empresa, lote, modelo e execução habilitada |
| `01-Gestao/08-Historico-de-execucoes.png` | Progresso, erro, retomada e acesso ao resultado |
| `02-Resultados/01-Visao-geral.png` | Indicadores do período e auditorias recentes |
| `02-Resultados/02-Auditoria-e-evidencias.png` | Classificações, conclusão, respostas e fontes |
| `02-Resultados/03-Pendencias.png` | Filtros e itens que exigem revisão humana |

## 2. Identidade e hierarquia visual

Use superfícies claras, texto escuro, linhas finas e uma ação principal em azul por contexto. Reserve cores de estado para informações que exigem interpretação. Evite gradientes, sombras fortes, animações decorativas e excesso de cartões. Agrupe informações que o usuário compara na mesma linha ou tabela.

### Paleta

Centralize as cores no tema do Streamlit e em um módulo compartilhado para os valores que o tema não cobre. Os nomes abaixo servem de referência para implementação.

| Papel | Cor | Aplicação |
|---|---|---|
| Ação principal | `#0047FF` | Botão com texto branco, links e foco visível |
| Ação sob o cursor | `#0038CC` | Destaque ao passar o ponteiro |
| Fundo da página | `#F1F5FC` | Área de trabalho |
| Superfície | `#FFFFFF` | Barra lateral, cabeçalho, painéis e formulários |
| Texto principal | `#0F172A` | Títulos, dados e respostas |
| Texto secundário | `#475569` | Contexto, legendas e ajuda |
| Divisória | `#CBD5E1` | Separadores e bordas decorativas |
| Seleção | `#DBEAFE` | Linha ou item de menu atual |
| Sucesso | `#16A34A` | Ícones e indicadores positivos |
| Atenção | `#D97706` | Pendências ou evidência insuficiente |
| Erro | `#DC2626` | Falha ou não conformidade |
| Informação | `#2563EB` | Progresso e mensagens informativas |
| Desabilitado | `#94A3B8` | Controles indisponíveis |

Use texto escuro sobre fundos claros nos indicadores. Confira o contraste do par de cores efetivamente exibido. Escureça o texto e os limites interativos se necessário. Mantenha os motivos de bloqueio legíveis fora do botão desabilitado.

### Tipografia e espaçamento

Prefira Inter ou uma fonte sem serifa equivalente disponível no ambiente. Preserve uma hierarquia semântica de títulos mesmo quando o tamanho visual mudar.

| Elemento | Tamanho de referência | Peso |
|---|---|---|
| Título da página | 32 px | 700 |
| Título de seção | 24 px | 700 |
| Subtítulo | 20 px | 600 |
| Título de componente | 18 px | 600 |
| Texto principal | 16 px | 400 |
| Ajuda e texto secundário | 14 px | 400 |
| Rótulo de campo | 14 px | 600 |
| Indicador de estado | 13 px | 500 |

Use modo `wide` e espaçamento em múltiplos de 4 px. Adote 260 px como referência para a barra lateral, 24 px para margens da página, preenchimento de painéis e distância entre seções, 16 px entre componentes e 8 px entre elementos relacionados. Use bordas de 1 px, cantos de 12 px nos painéis e 8 px nos botões. Ajuste as medidas ao espaço disponível, sem cortar conteúdo.

## 3. Navegação e contexto da empresa

| Aplicativo | Ordem do menu lateral | Atalho inferior |
|---|---|---|
| Gestão | Empresas, Nova auditoria, Arquivos, Modelos de auditoria, Histórico | Ver resultados |
| Resultados | Visão geral, Auditorias, Pendências | Abrir gestão |

- Exiba o atalho entre aplicativos apenas para usuários autorizados. Em cada destino, valide as permissões novamente, inclusive para links diretos.
- Identifique a página ativa com fundo azul-claro, ícone e texto azul em destaque. Use um único conjunto de ícones, preferencialmente Material Symbols ou Lucide. Evite emojis como controles permanentes.
- No cabeçalho, mostre a identidade do usuário e o seletor de empresa com nome e código. A primeira tela de Gestão é **Empresas**. Não selecione automaticamente a primeira empresa da lista.
- Sem seleção, oriente o usuário a escolher ou cadastrar uma empresa antes de carregar dados privados. Em Empresas, ofereça busca por nome ou código, paginação estável e diferenciação entre homônimos.
- Ao trocar de empresa, limpe lote, documentos pendentes, resultados, filtros privados e chaves de widgets associadas ao contexto anterior. Invalide ou isole caches por identidade e escopo autorizado. Revalide a autorização no servidor antes de cada leitura, escrita ou download.
- Os questionários globais podem ser reutilizados entre empresas. Mantenha dados de clientes, respostas e arquivos fora desses modelos.

## 4. Fluxo de gestão

### Empresas, arquivos e lotes

No cadastro, solicite apenas o nome e informe que o sistema gera o código. Mostre **Cadastrar e selecionar** apenas a quem pode criar empresas.

Em **Arquivos**, identifique o lote, a quantidade de documentos, a data de envio e o estado. Permita expandir o lote para ver nomes, formatos, páginas ou linhas e mensagens de erro por documento. Exiba **Usar em nova auditoria** apenas para um lote pronto e autorizado.

Em **Novo lote**, permita selecionar vários arquivos. Aceite PDF, XLSX e ZIP opcional quando os respectivos leitores estiverem habilitados. Informe extensões e limites reais antes da seleção. Mostre nome, formato, tamanho e ação de remover antes de confirmar. Diferencie **Enviar arquivos** de **Processar lote**. Informe quando o envio terminar e o processamento ainda precisar ser iniciado.

### Nova auditoria

1. **Empresa** — confirme o nome e o código e ofereça a ação **Trocar empresa**.
2. **Documentos** — selecione exatamente um lote pronto da empresa ativa. Explique quando um lote estiver vazio, incompleto ou com falha.
3. **Modelo de auditoria** — escolha uma versão publicada, exiba a quantidade de perguntas e permita revisá-las antes de executar.

Mostre empresa, lote, versão e quantidade de perguntas no resumo da ação. Habilite **Executar auditoria** somente com autorização válida, lote `READY` com documentos válidos e versão publicada com perguntas. Ao enviar, impeça cliques repetidos e exiba o identificador da execução com link para **Histórico**.

### Modelos e editor de perguntas

Diferencie rascunho, versão publicada e versão arquivada. Modificar um modelo publicado cria outra versão. Ao publicar a partir de Nova auditoria, preserve empresa e lote e selecione a nova versão.

O editor deve oferecer ordem, enunciado, instruções opcionais para a IA, obrigatoriedade e método de análise por pergunta. Ofereça uma forma de reordenar com teclado. Valide perguntas vazias, posições duplicadas e regras incompatíveis antes da publicação.

| Opção visível | Valor técnico | Comportamento |
|---|---|---|
| Busca nos documentos | `RAG` | Recuperar trechos citáveis do lote autorizado. Expor o limite de trechos apenas como opção avançada, se suportada. |
| Análise de dados estruturados | `STRUCTURED` | Escolher uma regra permitida e já implementada. Solicitar apenas os parâmetros exigidos pela regra. Cálculos devem considerar todas as linhas aplicáveis. |

Exiba apenas métodos operacionais. Se houver um único método, ele pode aparecer como texto fixo. Oculte e descarte parâmetros incompatíveis quando o método mudar. Não ofereça SQL livre. Mantenha a análise híbrida fora do seletor até existir implementação aprovada. Estes rótulos não exigem alteração do schema.

### Histórico e processamento assíncrono

Mostre execução, lote, modelo e versão, solicitante, horário, progresso e status. Permita filtrar por período e estado. Atualize apenas execuções ativas. O usuário pode fechar a página e voltar sem interromper o Job.

Se uma etapa falhar, identifique o problema, o progresso preservado e a ação disponível. Exemplo de mensagem quando a persistência foi confirmada: “O serviço de IA não respondeu. As três respostas salvas serão mantidas.” Ofereça **Retomar** somente quando a operação for autorizada e puder ser repetida com segurança.

## 5. Resultados e rastreabilidade

- **Visão geral** — aplique os mesmos filtros de empresa e período a todos os indicadores. Identifique o universo usado nos percentuais e apresente contagens junto ao gráfico. Sem respostas, mostre um estado vazio.
- **Auditorias** — identifique a execução, empresa, lote, versão, data e total de perguntas. Rotule a síntese como **Conclusão preliminar da IA**. Não exiba conclusão definitiva para execuções incompletas.
- **Perguntas e respostas** — permita filtrar por classificação e expandir cada pergunta. Exiba resposta, justificativa, recomendação e fontes verificadas. Para PDFs, mostre arquivo, página e trecho. Para planilhas, mostre arquivo, aba, intervalo de linhas e os valores relevantes.
- **Pendências** — facilite a revisão de não conformidades e evidências insuficientes. Leve o auditor diretamente à pergunta e às fontes. O aplicativo de resultados é somente leitura.

Uma falha técnica indica que o processamento não terminou. Evidência insuficiente indica que o material disponível não sustenta uma conclusão. Uma não conformidade exige evidência que demonstre descumprimento. Nunca converta automaticamente uma dessas situações em outra.

## 6. Componentes e estados

### Ações, formulários e listas

- Reserve o botão azul preenchido para a ação principal. Use botão secundário para ações como cancelar, editar ou salvar rascunho. Peça confirmação explícita antes de ações destrutivas, identificando o item afetado.
- Mantenha rótulos de campos visíveis, indique obrigatoriedade e apresente erros junto ao campo. Preserve os valores preenchidos em caso de falha, salvo quando a troca de empresa exigir limpeza.
- Em tabelas, alinhe números à direita, destaque a seleção com um controle identificável e use busca, filtros e paginação conforme o volume. Prefira códigos curtos a UUIDs. Para o usuário, apresente datas em `DD/MM/AAAA`, horas em `HH:mm` com fuso identificável, valores como `R$ 1.234,56` e percentuais como `75,5%`.

### Estados e mensagens

| Situação | Apresentação e próxima ação |
|---|---|
| Sem empresa | “Selecione ou cadastre uma empresa para começar.” Link para Empresas. |
| Sem arquivos | “Envie os primeiros documentos desta empresa.” Ação Novo lote. |
| Sem modelo publicado | “Ainda não há modelos publicados.” Ofereça Criar primeiro modelo, abrir um rascunho ou solicitar acesso, conforme o caso. |
| Sem execuções | “Nenhuma auditoria foi executada.” Atalho para Nova auditoria quando autorizado. |
| Sem correspondências | “Nenhum resultado encontrado para os filtros selecionados.” Ação Limpar filtros. |
| Carregando | Identifique a operação. Mostre o progresso quando mensurável e evite envios duplicados. |
| Sucesso | Confirme a ação e mostre o próximo passo, como abrir o resultado. |
| Erro | Use linguagem simples. Ofereça uma ação segura e omita rastros de execução, credenciais e dados privados. |
| Acesso negado | Explique como solicitar acesso sem revelar dados da empresa ou do recurso protegido. |

Nunca indexe uma lista vazia. Oculte ou desabilite seletores sem opções e explique a condição necessária para continuar.

### Indicadores

| Significado | Estados | Aparência |
|---|---|---|
| Sucesso | Pronto, concluída, publicado, conforme | Verde e marca de verificação |
| Em curso | Processando, em andamento | Azul e indicador de progresso |
| Informativo | Enviado, rascunho, arquivado, não aplicável | Cinza e rótulo específico |
| Revisão | Parcialmente conforme, evidência insuficiente | Laranja ou amarelo e aviso |
| Problema | Falha técnica, não conforme | Vermelho com rótulos e ícones distintos |

## 7. Implementação com Streamlit

- Prefira `st.navigation` e `st.Page` para navegação, `st.container` e `st.columns` para composição e `st.expander` para detalhes.
- Use `st.form`, `st.dialog`, `st.file_uploader`, `st.selectbox`, `st.multiselect`, `st.dataframe` e `st.data_editor` conforme a interação. Prefira `st.progress`, `st.status`, `st.spinner` e `st.fragment` para feedback e atualização parcial quando disponíveis.
- Use `st.session_state` para estado de interface. Consulte o backend para autorização e progresso persistido das execuções.
- Compartilhe componentes de cabeçalho, navegação, empresa, tabelas, paginação, status, envio de arquivos, progresso e evidências. Separe apresentação de regras de negócio e acesso a dados.
- Centralize CSS estritamente necessário. Evite classes geradas dinamicamente, dependência de estruturas internas do DOM e HTML não sanitizado.

## 8. Responsividade, acessibilidade e aceite

Valide as resoluções **1920 × 1080**, **1536 × 1024**, **1366 × 768** e **1280 × 720**. Dê prioridade a desktop e notebook. Empilhe controles em largura reduzida. Se uma tabela exigir rolagem horizontal, restrinja a rolagem ao componente. Verifique foco visível, navegação por teclado, rótulos acessíveis para ícones, contraste, nomes longos e mensagens que ocupam mais de uma linha. Não dependa apenas de cor ou de passar o mouse.

### Checklist para o Pull Request

- [ ] Consultar a referência da tela e os estados de uso correspondentes.
- [ ] Executar localmente a interface com dados sintéticos e abrir no Playwright quando disponível.
- [ ] Conferir as resoluções previstas, capturar as telas alteradas e comparar com os PNGs disponíveis.
- [ ] Testar navegação por teclado, listas vazias, carregamento, sucesso, falha e acesso insuficiente.
- [ ] Trocar entre duas empresas com arquivos homônimos. Confirmar que nenhum dado residual aparece e que links diretos indevidos são recusados.
- [ ] Corrigir sobreposições, cortes, ações inacessíveis e divergências funcionais. Repetir os testes afetados.
- [ ] Informar no PR as páginas, resoluções e estados verificados, as diferenças justificadas e os testes pendentes. Não declarar validação visual sem abrir a interface.

Preserve os requisitos funcionais e a segurança quando um exemplo visual divergir da implementação. Documente adaptações necessárias ao Streamlit. Solicite aprovação antes de mudar a identidade visual ou a estrutura de navegação.
