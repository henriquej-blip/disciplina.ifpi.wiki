# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes

O diagrama abaixo oferece uma representação visual do modelo.

<img width="1083" height="673" alt="Captura de tela 2026-02-14 195704" src="https://github.com/user-attachments/assets/13bddb66-9501-41de-bd42-e1d6734d48b6" />

# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Usuario | Superclasse abstrata que representa qualquer usuário autenticado no sistema. |Nome, email, telefone,whatsapp,senha|
|Aluno|Subclasse de Pessoa. Representa o estudante que comete infrações e possui histórico associado.|Id_aluno,matricula,curso,responsavel|
|Servidor|Subclasse de Pessoa. Representa funcionários da instituição responsáveis por registrar infrações e notificações.|siape,cargo|
|Responsavel|Subclasse de Pessoa. Representa o responsável legal pelo aluno, podendo consultar o histórico.|nome_responsavel, Id_Responsavel,parentesco|
|Curso|Representa o curso acadêmico ao qual o aluno está vinculado.|nome,codigo|
|Cargo|Representa o cargo ocupado pelo servidor dentro da instituição.|nome|
|Infracao|Representa o registro de uma infração cometida por um aluno.|Id_infracao,tipo_infracao,dataHora,descricao,status|
|TipoInfracao|Classifica a infração conforme tipo e gravidade.|tipo_Infracao,gravidade|
|Midia|Representa mídias anexadas à infração como evidência.|foto.texto,video|
|Penalidade|Define a penalidade aplicada a uma infração registrada.|data,descricao,porcentagem, tipo|
|Historico|Armazena o conjunto de infrações associadas a um aluno.|infracao|
|Assinatura|Representa a assinatura do responsável confirmando ciência da penalidade.|data|
|Notificacao| Vai enviar todo tipo de notificação, para sistema é usuário|Id_Notificacao,mensagem,DataHora,status|

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|--|--------|----|---------|-----------------|
|Usuario|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||whatsapp|String(15)|Número de contato para comunicação.|Opcional|
||senha|int|Senha de Acesso ao sistema.|Obrigatório|
||||||
|Aluno|matricula|int|Identificador único do aluno|Obriatório,Único|
||curso|Curso|O curso ao qual o aluno pertence.|Obrigatório|
||responsavel|Responsavel|Responsável legal vinculado ao aluno|Obrigatório|
||||||
|Servidor|siape|String(20)|Identificador funcional do servidor.|Obrigatório,Único|
||cargo|Cargo|Cargo ocupado pel servidor|Obrigatótio|
||||||
|Responsavel|parentesco|String(30)|Grau de parentesco com o aluno.|Obrigatório|
||nome_responsavel|string(50)| O nome do responsável.|Obrigatório|
||Id_Responsavel|int|Forma de identificar o responsável|obrigatório|
||||||
|Curso|nome|String(100)|No,me do curso|Obrigatório|
||codigo|String(100)|Código identificador do curso.|Obrigatório,Único|
||||||
|Cargo|nome|String(50)|Nome do cargo|Obrigatório|
||||||
|Infracao|dataHora|Date|Data da infração|Obrigatório|
||descricao|String(255)|Descrição detalhada da infração.|Obrigatório|
||motivo|String(100)|Motivo da infração.|Obrigatório|
||tipoInfracao|Tipo_Infracao |Classificação da infração.|Obrigatório.|
|| Id_infracao | int | Serve como uma identificador para a ifração | obrigatório |
|| Status | string | Análiza de forma rapida o grau/ detalhe da infração | Obrigatório |
||midia|Midia|Serve para anexar compração para a infração.|Opcional|
||||||
|TipoInfracao|Tipo_Infracao|String(50)|Tipo da Avertência.|Obrigatório|
||gravidade|String(30)|Grau de gravidade da infração|Obrigatório|
||||||
|Midia|foto|png|Imagem assiciada à infração.|Opcional|
||texto|string|Texto descritivo detalhadamente complementar.|Opcional|
||video|mp4|Vídeo associado à infração.|Opcional|
||||||
|Penalidade|data|Date|Data da aplicação da penalidade.|Obrigatório|
||descricao|String(255)|Descrição da penalidade|Obrigatório|
||porcentagem|float|Percentual aplicado,se houver.|Opcional|
||tipo|string|Tipo de penalidade.|Obrigatório|
||prazo|Date|Data limite para cumprimento|obrigatório|
||||||
|Historico|infracao|Infracao|Infrações associadas ao aluno.|obrigatório|
||||||
|Assinatura|data|Date|Data da assinatura.|Obrigatório.|
|Notificacao|Id_notificacao|int|indificador da notificação.|obrigatório|
||mensagem|string(200)| mensagem refente a infração.|opcional|
||DataHora|date| Data da assinatura.|obrigatório|
|Status|string(30)|Vai ser abordado a qual estado está a infração.|obrigatório |
