# inter-proxy

Proxy Node (Railway) que faz o mTLS com a API do Banco Inter para o sistema financeiro (edge functions `inter-api` e `bank-auto-sync`).

## Contas Inter

O proxy atende mais de uma conta Inter. A conta é escolhida pelo header `X-Inter-Conta` enviado pela edge function (o nome vem da coluna `accounts.inter_conta` do sistema).

| Conta | Variáveis no Railway |
|---|---|
| `apus` (padrão, sem header) | `INTER_CERT_B64`, `INTER_KEY_B64`, `INTER_CLIENT_ID`, `INTER_CLIENT_SECRET` |
| `domma` | `INTER_DOMMA_CERT_B64`, `INTER_DOMMA_KEY_B64`, `INTER_DOMMA_CLIENT_ID`, `INTER_DOMMA_CLIENT_SECRET` |
| outra `xyz` | `INTER_XYZ_CERT_B64`, `INTER_XYZ_KEY_B64`, `INTER_XYZ_CLIENT_ID`, `INTER_XYZ_CLIENT_SECRET` |

`*_CERT_B64` / `*_KEY_B64` aceitam o PEM direto ou em base64.

Teste de uma conta: `GET /health` com header `X-Inter-Conta: domma` (ou `/health?conta=domma`).

## Token de acesso

Se `PROXY_TOKEN` estiver definido, toda chamada precisa de `Authorization: Bearer <PROXY_TOKEN>`. Use o mesmo valor no secret `RAILWAY_PROXY_TOKEN` do Supabase. Sem `PROXY_TOKEN`, o proxy fica aberto.
