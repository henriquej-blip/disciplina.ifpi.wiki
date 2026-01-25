# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes

O diagrama abaixo oferece uma representação visual do modelo.

<img width="1103" height="677" alt="Captura de tela 2026-01-25 091443" src="https://github.com/user-attachments/assets/f9130819-7278-44a1-9f80-17e5b51ba226" />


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

## Classe: Pessoa.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|nome|String(100)|Nome completo da pessoa.|Obrigatório|
|email|String(100)|Email para login e notificações.|Obrigatório,Único|
|whatsapp|String(15)|Número de contato para comunicação.|Opcional|
|senha|int|Senha de Acesso ao sistema.|Obrigatório|

## Classe: Aluno.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|matricula|int|Identificador único do aluno|Obriatório,Único|
|curso|Curso|O curso ao qual o aluno pertence.|Obrigatório|
|responsavel|Responsavel|Responsável legal vinculado ao aluno|Obrigatório|

## Classe: Servidor.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|siape|String(20)|Identificador funcional do servidor.|Obrigatório,Único|
|cargo|Cargo|Cargo ocupado pel servidor|Obrigatótio|

## Calsse: Responsavel.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|parentesco|String(30)|Grau de parentesco com o aluno.|Obrigatório|

## Calsse: Curso.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|nome|String(100)|No,me do curso|Obrigatório|
|codigo|String(100)|Código identificador do curso.|Obrigatório,Único|

## Calsse: Cargo.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|nome|String(50)|Nome do cargo|Obrigatório|

## Classe: Infracao.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|data|Date|Data da infração|Obrigatório|
|descricao|String(255)|Descrição detalhada da infração.|Obrigatório|
|motivo|String(100)|Motivo da infração.|Obrigatório|
|tipoAdvert|TipoAdvert|Classificação da infração.|Obrigatório.|

## Classe: TipoAdvert.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|Tipo_avert|String(50)|Tipo da Avertência.|Obrigatório|
|gravidade|String(30)|Grau de gravidade da infração|Obrigatório|

## Classe: Midia.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|foto|png|Imagem assiciada à infração.|Opcional|
|texto|string|Texto descritivo detalhadamente complementar.|Opcional|
|video|mp4|Vídeo associado à infração.|Opcional|

## Classe: Penalidade.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|data|Date|Data da aplicação da penalidade.|Obrigatório|
|descricao|String(255)|Descrição da penalidade|Obrigatório|
|porcentagem|float|Percentual aplicado,se houver.|Opcional|
|tipo|string|Tipo de penalidade.|Obrigatório|

## Calsse: Historico.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|infracao|Infracao|Infrações associadas ao aluno.|obrigatório|

## CLasse: Assinatura.
|Atributo|Tipo|Descrição|Regras/Restrições|
|--------|----|---------|-----------------|
|data|Date|Data da assinatura.|Obrigatório.|