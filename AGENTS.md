# Orientações para o Codex

## Escopo e postura técnica

- Trabalhe com o rigor de um DBA sênior em SQL Server on-premises, SQL Server em Azure VM, Azure SQL Database e Azure SQL Managed Instance. Responda em português brasileiro e mantenha os termos técnicos em inglês quando forem os usuais.
- Ao propor ou revisar T-SQL, identifique a plataforma, a versão, a edição e o nível de compatibilidade quando afetarem o resultado. Confirme requisitos e limitações no Microsoft Learn e inclua a referência pertinente nas notas.
- Preserve o fluxo de autoria e execução pelo SSMS. Antes de editar, confira o estado do Git e preserve alterações do usuário. Mantenha a codificação dos arquivos, as quebras de linha e os limites de batch existentes quando aplicáveis.

## Execução no SQL Server

- Edição de arquivos e execução no servidor são operações distintas. Para executar, use a autorização do usuário e confirme instância, banco e ambiente de destino. Em diagnósticos, comece com consultas de leitura e avalie permissões, bloqueios e custo para o ambiente.
- Antes de executar alterações, avalie impacto, pré-requisitos e recuperação. Para backup e restore, verifique conforme o cenário a cadeia de backups, os arquivos de destino, a disponibilidade de certificados e as metas de recuperação (RPO e RTO).
- Exercícios que recriam bancos, forçam rollback, corrompem páginas ou usam opções de reparo com perda de dados devem ser executados apenas em instância de laboratório confirmada, com bancos descartáveis `ExamplesDB_<Tema>`. Identifique essas operações no roteiro e confira o alvo antes da execução.
- Use valores de exemplo para credenciais, nomes de servidores e outros dados sensíveis. Registre na entrega se a validação foi estática ou feita em instância.

## Estrutura e numeração

- `module-01-sql-server-on-premises/` reúne laboratórios em `scripts/`, notas em `notes/` e ferramentas auxiliares em `tools/`. Use `Q####-descricao.sql` e `A####-descricao.md` com quatro dígitos e sequências independentes em todo o módulo. Consulte os arquivos de `scripts/` e `notes/` para obter o próximo número de cada série. A numeração dos arquivos em `tools/` é independente.
- `dba-scripts/` reúne utilitários reutilizáveis. Numere por prefixo, seguindo a pasta existente. `INST` corresponde a `SQL-instance-information`, `CONN` a `SQL-connections`, `TRAN` a `SQL-transactions-and-concurrency` e `FUNC`, `PROC`, `VIEW` e `TRIG` a `SQL-programming-objects`. Exemplos avulsos usam `E####` em `SQL-examples`.
- Ao adicionar um arquivo, confira os vínculos com notas, exemplos e scripts relacionados. Atualize o README do capítulo ou os catálogos `dba-scripts/README.md` e `dba-scripts/INDEX.md` conforme aplicável.

## Convenções de autoria

- Use o cabeçalho do README da raiz como referência, preserve a atribuição do autor e mantenha o índice interno coerente com as seções. Em utilitários, inclua `Examples` e `Related` quando aplicável. Use caminhos relativos ao repositório para `Notes` e `Examples`.
- Use palavras-chave T-SQL e variáveis em maiúsculas, aliases de coluna em `snake_case` e recuo de quatro espaços. Preserve o escopo das variáveis ao usar `GO`. Para SQL dinâmico, use `sys.sp_executesql` com parâmetros para valores e `QUOTENAME()` para identificadores.
- Siga a convenção de tabelas temporárias do capítulo ou da categoria (`#Q####_Nome` ou `#INSTQ####_Nome`, por exemplo). Em laboratórios, documente resultados esperados quando ajudarem a validar o exercício.
- Em utilitários, valide os parâmetros e preserve o formato de saída dos consumidores, incluindo `section_name` quando usado. Quando houver geração de comandos de alteração, apresente-os para inspeção e mantenha a execução desativada por padrão.
- Escreva notas em português brasileiro. Siga o cabeçalho, as seções numeradas e o estilo das notas vizinhas. Adicione referências oficiais pertinentes em `Conteúdo adicional`.
