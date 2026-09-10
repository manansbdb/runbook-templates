# Example: API high latency / Exemplo: latência alta da API

- **Service / Serviço:** api-gateway
- **Severity / Severidade:** SEV2

## Symptoms / Sintomas

**EN:** p95 latency > 800ms for 5 minutes.

**PT:** latência p95 > 800ms durante 5 minutos.

## Triage / Triagem

1. Check deploy timeline / Verificar timeline de deploy
2. Check DB CPU / Verificar CPU da DB
3. Check upstream 5xx / Verificar 5xx upstream

## Mitigation / Mitigação

1. Scale API replicas / Escalar réplicas da API
2. Enable cache for hot path / Ativar cache no caminho quente
