# Arquitetura

Fonte: "Termos Cirúrgicos – Guia do Projeto" (Eduardo Souza, 25/11/2026) e "Especificação Técnica de Integração" v1.0 preliminar (19/11/2026). Proposta, não desenho físico aprovado.

## Princípio

A camada de integração HAOC orquestra. A IT9AR gerencia documento e assinatura. O HubSpot só entrega mensagem. O Tasy é origem e destino. A IT9AR não consulta o Tasy nem aciona o HubSpot diretamente.

```mermaid
flowchart LR
    TASY[(Tasy<br/>views de leitura<br/>rotina de anexo do PDF)]
    ORQ[Orquestrador de Eventos<br/>serviço HAOC]
    EST[(Banco de estado<br/>processos, prazos, eventos,<br/>parâmetros, logs)]
    IT9[IT9AR · SeeSign<br/>termo, link, validação,<br/>assinatura]
    HUB[HubSpot / Infobip<br/>WhatsApp]
    MED([Médico])
    PAC([Paciente ou responsável])

    ORQ -->|1 lê views| TASY
    ORQ <--> EST
    ORQ -->|2 cria envelope| IT9
    ORQ -->|3 envio| HUB
    HUB --> MED
    HUB --> PAC
    MED -->|4 assina| IT9
    PAC -->|4 assina ou recusa| IT9
    IT9 -->|5 webhook| ORQ
    ORQ -->|6 anexa PDF| TASY
```

## Componentes

| Componente | Entrega |
|---|---|
| Views Tasy | Cirurgias elegíveis, mudanças de agenda, atendimento gerado |
| Rotina de anexo | Um único PDF, mesmo link no GED do PEP e na Gestão Cirúrgica |
| Usuário de integração | Schema e usuário com privilégio mínimo |
| Detector | Lê views, tira foto da agenda, detecta mudança, sem processo duplicado |
| Agendador / máquina de estados | Prazos parametrizados, lembretes, bloqueios, validade 30 dias, janela de envio |
| Conector IT9AR | Criar envelope, consultar status, bloquear/cancelar link, baixar PDF e evidências |
| Receptor de webhook | HMAC, fila de eventos, deduplicação, conferência periódica de status |
| Conector HubSpot | Disparo, retorno de status, limpeza do link |
| API interna e painel | Consulta, reprocesso, cancelamento manual, status para a área |
| Monitoramento | Processos parados, falha de envio, webhook não recebido |

## Status

Status documental e status de integração ficam separados: assinatura concluída não significa PDF gravado no Tasy.

| Documental | Integração |
|---|---|
| Pendente | Aguardando processamento |
| Gerado | Enviado à IT9AR |
| Aguardando médico | Enviado ao HubSpot |
| Assinado pelo médico | Aguardando retorno |
| Aguardando paciente | Documento recuperado |
| Assinado pelo paciente | Integrado ao Tasy |
| Finalizado | Erro |
| Cancelado / Expirado / Recusado | Pendente de reprocessamento |

## LGPD no HubSpot

| Pode ir | Não vai |
|---|---|
| Primeiro nome | Procedimento, CID, diagnóstico |
| Celular | Nome do médico na mensagem ao paciente |
| Código do processo sem significado | CPF, prontuário, data de nascimento |
| Link de assinatura | Data da cirurgia, salvo aval do DPO |
| Tipo de mensagem e status do envio | PDF e status oficial da assinatura |

Lista final depende do aval do DPO.

## Requisitos não funcionais

Comunicação autenticada e criptografada, idempotência, rastreabilidade, auditoria, reprocessamento seguro. Nenhuma falha pode perder documento assinado nem exigir nova assinatura desnecessária.
