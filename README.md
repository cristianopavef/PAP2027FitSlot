# FitSlot

**PAP 2027 – TGPSI, Escola Secundária de Vergílio Ferreira**
Aluno: Cristiano Francisco Nascimento da Paixão · Turma 12.º 13.ª · N.º 04
Professor orientador: Jorge Silva

## Descrição

O **FitSlot** é uma aplicação web de marcações online destinada a um ginásio, contemplando tanto sessões individuais com treinadores pessoais como aulas coletivas com limite de vagas. O cliente cria uma conta, pode marcar uma sessão individual escolhendo o treinador, o serviço e um horário livre, ou inscrever‑se numa aula coletiva caso ainda existam vagas. O sistema executa duas verificações essenciais: impede que dois clientes marquem com o mesmo treinador para a mesma hora e bloqueia novas inscrições quando uma aula coletiva atinge o limite de participantes. O dono do ginásio consulta a agenda diária e semanal, gere aulas, treinadores e horários, acompanha o histórico de clientes e consulta estatísticas. Inicialmente foi considerada a integração com o WhatsApp, mas dada a sua complexidade técnica e burocrática, foi definida como uma melhoria futura.

## Objetivos

- Substituir as marcações feitas por telefone e os registos em caderno por um sistema organizado e automático.
- Permitir reservas online com verificação de horários para sessões individuais e controlo de vagas para aulas coletivas.
- Ajudar o ginásio a gerir a agenda, as aulas, os treinadores e os horários de funcionamento.
- Consultar o histórico de marcações e estatísticas de utilização da aplicação.

## Funcionalidades

### Núcleo mínimo

- Registo e início de sessão com palavras‑passe encriptadas.
- Gestão de aulas: criar, editar e apagar.
- Marcação de sessões individuais com verificação de horários livres, evitando sobreposições para o mesmo treinador.
- Inscrição em aulas coletivas, respeitando o limite de vagas definido.
- Agenda diária e semanal do ginásio.
- Cancelar ou alterar uma marcação.
- Painel de estatísticas.

### Extras, se houver tempo

- Confirmações e lembretes por email.
- Pesquisa de clientes e exportação de relatórios.
- Integração com WhatsApp (melhoria futura).

## Tecnologias

Tabela

| Camada | Tecnologia |
| --- | --- |
| Interface | HTML, CSS, Bootstrap e JavaScript |
| Servidor | PHP |
| Base de dados | MySQL |
| Ambiente de desenvolvimento | XAMPP, VS Code, GitHub |

## Base de dados

- `utilizadores`
- `treinadores`
- `aulas`
- `marcacoes`
- `horarios`

## Planeamento

Tabela

| Fase | Período | Estado |
| --- | --- | --- |
| Análise e modelação da base de dados | novembro | Por fazer |
| Desenvolvimento do núcleo mínimo | dezembro – março | Por fazer |
| Testes e correções | abril | Por fazer |
| Relatório e apresentação | maio – junho | Por fazer |

## Registo de progresso

- 30/10/2026 – Preparação do README inicial do projeto.
- 15/12/2026 – Definição final do tema: sistema de marcações para ginásio com sessões individuais e aulas coletivas.
