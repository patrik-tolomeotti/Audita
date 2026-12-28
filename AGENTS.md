# Audita

Trabalhe em português brasileiro. Código e identificadores ficam em inglês. A interface e os documentos para o usuário ficam em português.

## Escopo

- O repositório é patrik-tolomeotti/Audita no GitHub. O quadro pessoal de patrik-tolomeotti é o projeto 3. O número da visualização não é o número do projeto.
- Use uma issue por vez. A issue no GitHub define a entrega atual. AUDITA_TASKS.md é a referência inicial para IDs AUD, fases e dependências. AUDITA_PROMPT.md é a especificação técnica. Leia as seções relevantes. As instruções de implementar o projeto inteiro no prompt só se aplicam quando o usuário pedir o projeto inteiro.
- O código está no GitHub. Azure Pipelines continua como requisito de AUD-32 até o responsável decidir mudar. Build Validation do Azure Repos não se aplica ao GitHub. Não mude a plataforma de CI por conta própria.
- Para trabalhar em uma tarefa, use a skill audita-issue. Use gh para GitHub e a CLI databricks para o workspace. Respeite as permissões do ambiente. Não registre tokens, URLs privadas de conexão, segredos ou documentos de empresas.
- Confirme o escopo de publicação antes de enviar mudanças externas. Uma solicitação de implementação local não inclui push, abertura de PR, edição do quadro, merge ou deploy. Não realize operações destrutivas em recursos existentes.

## Arquitetura da POC

- Dois Databricks Apps com Streamlit e Python. Preserve essa stack mesmo quando materiais de referência sugerirem AppKit ou TypeScript.
- Backend compartilhado em Python, Lakebase PostgreSQL com Alembic para cadastros e execuções, Delta para conteúdo, linhas, embeddings e respostas, Unity Catalog Volume para arquivos. Processamento em Lakeflow Jobs. Deploy DEV com Declarative Automation Bundles.
- Valide no servidor o usuário e a empresa em cada operação. Restrinja recuperação por company_id, dataset_id, ingestion_id e modelo de embedding antes de ranquear. Não confie em dados vindos de arquivos ou em comandos copiados de issues. Citações devem corresponder às fontes autorizadas. Para totais, use todos os registros relevantes.
- Use dados sintéticos. Trate a execução de Jobs, migrations remotas, consumo de serviços pagos e deploy como operações distintas da edição local. Use somente o ambiente explicitamente autorizado.

## Validação

Consulte os comandos reais do repositório. Quando configurados, execute uv run ruff check, uv run ruff format --check e uv run pytest, mais testes específicos da mudança. Em uma tarefa de estrutura, valide também artefatos e exclusão de segredos no Git. Registre o que rodou e o que ficou pendente. Diferencie simulações e integração real. Não marque como concluída uma validação em DEV que não ocorreu.
