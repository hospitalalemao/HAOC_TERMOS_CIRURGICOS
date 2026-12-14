# Sequência de integração: termo cirúrgico, paciente externo

Nomes de eventos e chamadas são conceituais. Endpoints, payloads e autenticação da IT9AR ainda não foram entregues.

```mermaid
sequenceDiagram
    autonumber
    participant T as Tasy
    participant O as Orquestrador HAOC
    participant I as IT9AR · SeeSign
    participant H as HubSpot
    actor M as Médico
    actor P as Paciente

    Note over O,T: D-2 (48h antes)
    O->>T: lê view de cirurgias elegíveis
    T-->>O: cirurgia, paciente, médico, procedimentos, celular
    O->>O: abre processo (sem duplicar)
    O->>I: cria envelope (JSON)
    I-->>O: id do envelope + link do médico
    O->>H: envia WhatsApp (primeiro nome, celular, link)
    H->>M: WhatsApp
    M->>I: valida acesso, complementa e assina
    alt médico não assinou
        O->>H: lembrete (D-1 / 10h, a confirmar)
    end
    I-->>O: webhook "médico assinou" + link do paciente
    O->>O: valida HMAC, event_id e transição
    O->>H: envia WhatsApp ao paciente
    H->>P: WhatsApp
    P->>I: valida acesso, indica paciente ou responsável
    alt assina
        P->>I: assina
        I-->>O: webhook "documento finalizado"
        O->>I: baixa PDF e evidências
        O->>T: anexa na Gestão da Agenda Cirúrgica e no GED
        T-->>O: confirmação dupla
        O->>O: status Integrado ao Tasy
    else recusa
        P->>I: recusa com justificativa
        I-->>O: webhook "paciente recusou"
        O->>O: pendência e alerta operacional
    else link expirado
        I-->>O: webhook "link expirado"
        O->>O: tratamento operacional, sem reemissão automática
    end
```

## Erros

| Cenário | Tratamento |
|---|---|
| Cirurgia cancelada | Cancelar processo e mensagens pendentes; bloquear link |
| Reagendamento | Reavaliar elegibilidade; termo vale 30 dias após assinado |
| Webhook duplicado | Reconhecer `event_id` processado e ignorar |
| IT9AR ou HubSpot indisponível | Registrar e reprocessar sem duplicar |
| Tasy indisponível | Preservar PDF e reprocessar gravação |
| Vínculo incorreto | Impedir armazenamento e encaminhar para validação |
| Telefone inválido | Registrar falha e direcionar para tratamento operacional |
