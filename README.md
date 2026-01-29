# Analisador de Feedbacks com n8n

Automação em **n8n** para coletar feedbacks via webhook, **classificar sentimento com IA (Groq)** e salvar no **Supabase**, além de gerar um **relatório diário** com contagem e resumo qualitativo.

## O que tem aqui

- `fluxo-ingestao.json`: recebe feedback (POST), classifica (positivo/neutro/negativo) e grava na tabela `feedbacks` no Supabase.
- `fluxo-relatorio.json`: diariamente busca os feedbacks do dia, calcula estatísticas, pede um resumo para a IA e envia o resultado para um endpoint HTTP.

## Pré-requisitos

- n8n (Cloud ou self-hosted)
- Conta no Supabase (Projeto + API Key)
- API Key da Groq

## Fluxo 1 — Ingestão (`fluxo-ingestao.json`)

### Entrada (Webhook)

O fluxo expõe um endpoint **POST** com o caminho:

`/webhook/feedback`

Payload esperado (JSON):

```json
{
	"nome": "Seu Nome",
	"email": "voce@exemplo.com",
	"feedback": "Texto do feedback aqui"
}
```

### Classificação (Groq)

O node HTTP chama `https://api.groq.com/openai/v1/chat/completions` e retorna **apenas** uma palavra: `positivo`, `neutro` ou `negativo`.

### Persistência (Supabase)

O fluxo cria uma linha na tabela `feedbacks` com os campos:

- `nome`
- `email`
- `feedback`
- `sentimento`

Recomendação de esquema mínimo (exemplo):

- `id` (uuid, default `gen_random_uuid()`)
- `nome` (text)
- `email` (text)
- `feedback` (text)
- `sentimento` (text)
- `data_recebimento` (timestamptz, default `now()`)

> Observação: o relatório diário filtra por `data_recebimento`, então esse campo precisa existir e ser preenchido.

## Fluxo 2 — Relatório diário (`fluxo-relatorio.json`)

### Agendamento

Executa via **Schedule Trigger** (configurado para rodar às **11h**).

### Coleta e estatísticas

- Busca até 100 registros do dia (filtro: `data_recebimento >= início do dia`).
- Conta totais por sentimento (positivo/neutro/negativo).
- Concatena textos por categoria para a IA gerar um resumo.

### Resumo qualitativo (Groq)

Gera um JSON no formato:

```json
{
	"positivos": "...",
	"neutros": "...",
	"negativos": "..."
}
```

Se alguma categoria estiver vazia, a instrução pede: `Nenhum feedback nesta categoria`.

### Saída (HTTP)

O fluxo envia o relatório para um endpoint HTTP via POST (no arquivo atual está apontando para `webhook.site`).
Você deve trocar esse endpoint por:

- um Webhook interno seu (outro fluxo n8n), ou
- um endpoint de API (Slack, Discord, e-mail, etc.).

## Como usar

1. Importe os arquivos `.json` no n8n:
	 - **Workflows** → **Import from File**
	 - Importe `fluxo-ingestao.json` e `fluxo-relatorio.json`
2. Configure as credenciais:
	 - **Groq**: no node HTTP (Groq), configure `Authorization: Bearer <SUA_GROQ_API_KEY>` via credencial do tipo **HTTP Header Auth**.
	 - **Supabase**: configure a credencial do Supabase com URL do projeto e Service Role / anon key (conforme sua necessidade de escrita/leitura).
3. No Supabase, crie a tabela `feedbacks` (ou ajuste o node para apontar para sua tabela).
4. No fluxo de relatório, altere o node final (POST) para o destino desejado.
5. Ative os workflows.

## Exemplo de chamada (ingestão)

Depois de ativar o workflow no n8n e copiar a URL do Webhook, envie um POST como:

```bash
curl -X POST "SUA_URL_DO_WEBHOOK" \
	-H "Content-Type: application/json" \
	-d '{"nome":"Júnior","email":"junior@exemplo.com","feedback":"Gostei bastante do fluxo, bem prático."}'
```

## Segurança e boas práticas

- Prefira usar a URL **Production** do webhook e proteger o endpoint (por exemplo: path difícil de adivinhar, header/token de validação, IP allowlist, etc.).
- Não versionar chaves de API: mantenha as credenciais no n8n.

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).

## Autor
[<img src="https://avatars.githubusercontent.com/jrchakalo?v=4" width=115><br><sub>Júnior Silva</sub>](https://github.com/jrchakalo)
