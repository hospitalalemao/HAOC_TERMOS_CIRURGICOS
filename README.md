# HAOC_TERMOS_CIRURGICOS

Automação do envio e da assinatura digital dos termos cirúrgicos e anestésicos do Hospital Alemão Oswaldo Cruz. Objetivo de negócio: reduzir suspensões de cirurgia por falta de assinatura dos termos.

**Estado:** Fase 0 (decisões). Nenhum código de serviço ainda. Stack a definir.

## Visão

Um serviço interno HAOC (Orquestrador de Eventos) decide quando cada etapa acontece e guarda processos, prazos, eventos e logs.

| Sistema | Papel |
|---|---|
| Tasy | Origem da agenda cirúrgica (views de leitura) e destino do PDF (Gestão da Agenda Cirúrgica e GED) |
| Orquestrador HAOC | Detecta cirurgias elegíveis, controla prazos e status, recebe webhooks, arquiva o PDF |
| IT9AR / SeeSign | Gera o termo a partir de modelo `.docx`, cria links, valida quem assina, coleta a assinatura |
| HubSpot (Infobip) | Só entrega o WhatsApp |

Detalhes: [docs/architecture.md](docs/architecture.md) e [docs/integration-sequence.md](docs/integration-sequence.md).

## Fluxos

- **Paciente externo (termo cirúrgico):** em D-2 o orquestrador cria o envelope. O médico recebe o WhatsApp, complementa e assina. Depois o paciente (ou responsável) recebe o link e assina ou recusa. O PDF final é anexado no Tasy.
- **Termo anestésico:** fluxo independente, assinado em tablet na internação.
- **Paciente internado:** manual em emergência; tablet nos demais casos.
- **Validade:** termo sem data da cirurgia, válido 30 dias após assinado, inclusive em reagendamento (pendente de confirmação escrita).

## Fases (planilha de atividades)

| Fase | Mín (dias) | Máx (dias) |
|---|---|---|
| 0 · Preparação | 13,0 | 22,0 |
| 1 · Fundação | 7,5 | 12,5 |
| 2 · Construção | 20,0 | 31,5 |
| 3 · Testes e implantação | 13,0 | 21,0 |
| **Total** (Dev 39–61,5; Banco 14,5–25,5) | **53,5** | **87,0** |

## Estrutura

```
docs/         arquitetura, sequência e pendências
sql/          consultas de levantamento e rascunhos (objetos finais vão para oracle_sql)
evidencias/   prints e saídas de validação (conteúdo fora do Git)
changelog/    fragmentos de changelog
```

## Equipe

| Frente | Responsável |
|---|---|
| Arquitetura | Eduardo Souza |
| Projetos e regras de negócio | Danielle Capote e área |
| Desenvolvimento (serviço e banco) | Pietro, Gui (a confirmar) |
| HubSpot | Thomaz |
| IT9AR | Fornecedor |
| Segurança, DPO, Jurídico | Áreas institucionais |
