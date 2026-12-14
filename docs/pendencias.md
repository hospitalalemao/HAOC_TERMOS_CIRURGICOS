# Pendências e decisões em aberto

Consolidado do e-mail de 26/11/2026 (Eduardo Souza), do Guia do Projeto e da Especificação Técnica. Atualizar quando cada item for resolvido.

## Negócio e processos (Danielle e área)

- [ ] Regras de exceção: reagendamento, cancelamento, inclusão de procedimento, troca de médico, cirurgia criada com menos de 48h, atraso e reenvio de link.
- [ ] Confirmação por escrito: termo sem data da cirurgia, válido 30 dias após assinado, inclusive em reagendamento.
- [ ] Lista de cirurgias elegíveis validada pela área (agendas e procedimentos que geram termo; externo ou internado).
- [ ] Médico com várias cirurgias no dia.
- [ ] Quem trata recusa, falha e bloqueio.
- [ ] Volume diário e meta de sucesso.
- [ ] Requisitos do painel de status (o que mostrar e para quem).
- [ ] Prazos de lembrete (D-1, 10h antes) e bloqueio do link remoto.
- [ ] Termo anestésico: gatilho, anestesista responsável, troca de anestesista, paciente sem condição de assinar.

## Tasy e banco

- [ ] Qual status da agenda dispara o processo ("Aprovado", D-2 ou ambos).
- [ ] Reagendar altera a agenda ou cria outra.
- [ ] Regra de geração do atendimento após o agendamento.
- [ ] Rotina oficial de anexo do PDF e onde o arquivo fica fisicamente (um arquivo, mesmo link no GED do PEP e na Gestão Cirúrgica); volumetria para o datacenter.
- [ ] Qualidade do celular no cadastro.
- [ ] Modelo `.docx` sincronizado com o termo do Tasy; dono do versionamento (ciência de Juliana Amara).

## IT9AR · SeeSign

- [ ] Documentação da API, sandbox e credenciais.
- [ ] JSON de ida e volta (campos, tipos, identificadores, códigos de retorno).
- [ ] Catálogo e payload dos webhooks, assinatura/HMAC, retentativa, consulta de status.
- [ ] APIs para cancelar e bloquear link.
- [ ] Link do envelope é o link individual do médico? Link do paciente vem junto com "médico assinou"?
- [ ] Assinatura sequencial obrigatória (médico antes do paciente).
- [ ] Tipo de assinatura, PDF com evidências, onde os dados ficam e retenção.
- [ ] Envio ao GED: a apresentação diz que a SeeSign envia direto ao GED; a arquitetura HAOC prevê o orquestrador baixando e anexando. Decidir.
- [ ] Validador de acesso: exemplos com 3 dígitos do CRM e do CPF não são regra aprovada.

## HubSpot · Infobip (Thomaz)

- [ ] Integrações existentes e padrão de envio reaproveitável.
- [ ] Templates de WhatsApp aprovados com link variável.
- [ ] Limite diário e custo das mensagens.
- [ ] Retorno de entrega e falha; opt-out e número inválido.
- [ ] App de integração, credencial, limpeza dos dados e conta de teste.
- [ ] Até onde o HubSpot atende gatilhos complexos (esperas, reenvios condicionais) ou se isso fica no orquestrador.

## DPO, Jurídico e Segurança

- [ ] Aval do que vai para IT9AR e HubSpot (só contato e link) e dos textos.
- [ ] Validade e tipo de assinatura eletrônica aceitos.
- [ ] Retenção nos sistemas de terceiros.

## Arquitetura e desenvolvimento

- [ ] Stack e hospedagem do orquestrador (padrão novo HAOC, rota no API Gateway, ambientes DEV e HML).
- [ ] Onde fica o banco de estado (Oracle schema próprio ou outro).
- [ ] Capacidade do time de desenvolvimento para o projeto.
- [ ] Estimativa: o e-mail cita cerca de 54 dias (11 semanas) com 2 profissionais. A soma dos mínimos da planilha dá 53,5 dias de esforço total; a soma dos máximos dá 87. Só a frente Dev soma 39 a 61,5 dias. Confirmar se 54 é esforço ou prazo.
