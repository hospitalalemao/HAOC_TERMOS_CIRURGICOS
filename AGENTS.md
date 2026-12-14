# HAOC_TERMOS_CIRURGICOS

Aplicar `/Users/pietrodapenhadelima/.agents/policies/pietro-law.md` (fonte única: metodologia, Git, changelog, banco, validação e eficiência) e `/Users/pietrodapenhadelima/HAOC/AGENTS.md`. Este arquivo só acrescenta o contexto local.

## Filosofia global: Simple is More

Ler e aplicar a seção homônima de `pietro-law.md` na análise, planejamento, implementação e revisão: "cada função com uma responsabilidade clara, menos complexidade e maior reutilização". Oracle segue Simple Modular Thick Database. Preservar stack, contratos e segurança.

## Projeto

Assinatura digital dos termos cirúrgicos e anestésicos: serviço HAOC (Orquestrador de Eventos) lê a agenda do Tasy, cria envelope na IT9AR/SeeSign, dispara WhatsApp via HubSpot, recebe webhooks e arquiva o PDF assinado no Tasy (Gestão da Agenda Cirúrgica e GED).

- Visão e estado: `README.md`.
- Arquitetura: `docs/architecture.md`. Sequência: `docs/integration-sequence.md`.
- Decisões em aberto: `docs/pendencias.md`. Não implementar item com decisão bloqueante aberta.
- Fontes originais (fora do Git, ver `.gitignore`): especificação técnica `.docx`, guia `.pdf`, planilha de atividades `.xlsx` e e-mails `email_00*.pdf` na raiz.
- Novo projeto HAOC: seguir `/Users/pietrodapenhadelima/HAOC/GUIA_PROJETO_NOVO_HAOC.md`. Stack do serviço ainda não definida; não fazer scaffold sem aprovação.

## Regras locais

- Objetos Oracle definitivos (views, packages, usuário de integração) vão para o repositório `oracle_sql`. A pasta `sql/` guarda só consultas de levantamento e rascunhos.
- Consultas de levantamento rodam no `DBPRODDR`, somente `SELECT`.
- `evidencias/` pode conter dado assistencial: conteúdo fora do Git.
- LGPD: dado de saúde é sensível. O HubSpot recebe só primeiro nome, celular, código do processo sem significado, link e status. Nunca logar dado pessoal completo.
- Status documental e status de integração ficam separados (`docs/architecture.md`).
- Webhooks: autenticar, deduplicar por `event_id` e validar transição antes de agir.
