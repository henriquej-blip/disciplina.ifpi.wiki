# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes

O diagrama abaixo oferece uma representação visual do modelo.

<img width="855" height="497" alt="Captura de tela 2026-01-20 084651" src="https://github.com/user-attachments/assets/55d58916-303c-4aca-ade4-62f6349f99cc" />

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Pessoa|Superclasse abstrata que representa qualquer pessoa que interage com o sistema. Centraliza dados comuns aos usuários.|Nome, email, telefone,whatsapp,senha|
|Aluno|Subclasse de Pessoa. Representa o estudante que comete infrações e possui histórico associado.|matricula,curso,responsavel|
|Servidor|Subclasse de Pessoa. Representa funcionários da instituição responsáveis por registrar infrações e notificações.|siape,cargo|
|Responsavel|Subclasse de Pessoa. Representa o responsável legal pelo aluno, podendo consultar o histórico.|parentesco|
|Curso|Representa o curso acadêmico ao qual o aluno está vinculado.|nome,codigo|
|Cargo|Representa o cargo ocupado pelo servidor dentro da instituição.|nome|
|Infracao|Representa o registro de uma infração cometida por um aluno.|data,descricao,motivo,tipo|
|TipoAdvert|Classifica a infração conforme tipo e gravidade.|tipo_advert,gravidade|
|Midia|Representa mídias anexadas à infração como evidência.|foto.texto,video|
|Penalidade|Define a penalidade aplicada a uma infração registrada.|data,descricao,porcentagem, tipo|
|Historico|Armazena o conjunto de infrações associadas a um aluno.|infracao|
|Assinatura|Representa a assinatura do responsável confirmando ciência da penalidade.|data|
# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||