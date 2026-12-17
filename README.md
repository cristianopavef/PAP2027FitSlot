FitSlot

PAP 2027 – TGPSI, Escola Secundária de Vergílio Ferreira
Aluno: Cristiano Francisco Nascimento da Paixão · Turma 12.º 13.ª · N.º 04
Professor orientador: Jorge Silva

Descrição

O FitSlot é uma aplicação web de marcações online para um ginásio. Serve para organizar num só sítio as sessões individuais com treinadores pessoais e as aulas coletivas, que hoje costumam ser geridas por telefone e num caderno de apontamentos.

Como funciona para o cliente. O cliente cria uma conta e inicia sessão. Depois, pode fazer duas coisas:

Marcar uma sessão individual: escolhe o treinador, o serviço e um horário que esteja livre.
Inscrever-se numa aula coletiva: a inscrição só é aceite se ainda houver vagas.

Como funciona para o ginásio. O dono consulta a agenda do dia e da semana, cria e gere as aulas, os treinadores e os horários, acompanha o histórico de cada cliente e consulta estatísticas de utilização.

As duas verificações essenciais. Estas são as regras mais importantes do sistema, porque são os erros mais comuns na gestão manual:

Sessões individuais: o sistema impede que dois clientes marquem com o mesmo treinador para a mesma hora. Um horário já ocupado deixa de aparecer como disponível.
Aulas coletivas: quando uma aula atinge o limite de participantes definido pelo ginásio, o sistema bloqueia novas inscrições.

Decisão de âmbito. Inicialmente foi considerada a integração com o WhatsApp, para enviar confirmações e lembretes. Como exige processos técnicos e burocráticos complexos, ficou definida como uma melhoria futura, para que o projeto se concentre no que é essencial.

Objetivos
Substituir o processo manual (telefone e caderno) por um sistema organizado e automático, reduzindo erros e perda de tempo.
Permitir reservas online, com verificação de horários nas sessões individuais e controlo de vagas nas aulas coletivas.
Ajudar a gerir o ginásio: agenda, aulas, treinadores e horários de funcionamento.
Dar visibilidade ao negócio, através do histórico de marcações e de estatísticas, como as aulas mais procuradas.
Funcionalidades

Núcleo mínimo (o que tem de estar a funcionar)

Registo e início de sessão, com palavras-passe encriptadas, para proteger os dados dos utilizadores.
Gestão de aulas: criar, editar e apagar aulas e definir as vagas.
Marcação de sessões individuais, mostrando só horários livres e evitando sobreposições para o mesmo treinador.
Inscrição em aulas coletivas, respeitando o limite de vagas.
Agenda diária e semanal do ginásio.
Cancelar ou alterar uma marcação, libertando o horário ou a vaga.
Painel de estatísticas (marcações por semana, aulas mais procuradas, clientes mais frequentes).

Extras, se houver tempo

Emails de confirmação e de lembrete das marcações.
Pesquisa de clientes e exportação de relatórios.
Integração com o WhatsApp (melhoria futura).
Tecnologias
Camada	Tecnologia	Para que serve
Interface	HTML, CSS, Bootstrap e JavaScript	O que o utilizador vê: páginas, formulários e botões, adaptados a computador e telemóvel; validação dos formulários
Servidor	PHP	A lógica do sistema: registo, início de sessão, marcações, inscrições, verificações e estatísticas
Base de dados	MySQL	Guarda os utilizadores, treinadores, aulas, marcações e horários
Ambiente de desenvolvimento	XAMPP, VS Code, GitHub	XAMPP corre o PHP e o MySQL no computador; VS Code serve para escrever o código; GitHub guarda as versões do projeto
Base de dados
utilizadores: contas de clientes, donos e administradores.
treinadores: os treinadores pessoais que dão sessões e aulas.
aulas: aulas coletivas, com horário e limite de vagas.
marcacoes: sessões individuais e inscrições em aulas, ligadas ao cliente.
horarios: horários de funcionamento e disponibilidade dos treinadores.
Planeamento
Fase	Período	Estado
Análise e modelação da base de dados	novembro	Em curso
Desenvolvimento do núcleo mínimo	dezembro – março	Em curso
Testes e correções	abril	Por fazer
Relatório e apresentação	maio – junho	Por fazer
Registo de progresso
30/10/2026 – Preparação do README inicial do projeto.
15/12/2026 – Definição final do tema: sistema de marcações para ginásio com sessões individuais e aulas coletivas.
17/12/2026 – Diagrama entidade-relação e protótipo visual (HTML, CSS e Bootstrap) das páginas principais.
