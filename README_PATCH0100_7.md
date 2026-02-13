# PATCH0100_7 — API (PricingRegistry + Upload Event + Manus)

## Objetivo
Entregar **USD automático e confiável** no endpoint de custos, registrar **upload no chat com metadados completos** (nome do arquivo, usuário, data/hora), e preparar o **conector opcional do Manus** (feature-flag).

## Principais mudanças
- **PricingRegistry (in-memory + TTL)**
  - Cálculo de `cost_usd` agora usa `PricingRegistry` (cache em memória, TTL padrão 6h).
  - Normalização de nome de modelo (ex.: `gpt-4o-mini-2024-07-18` → `gpt-4o-mini`).
  - **Fallback seguro**: nunca “zera” USD por falta de preço (evita regressão).
  - `cost_usd` também é calculado para a etapa de **synthesis**.

- **Upload no chat com metadados**
  - `files` agora registra `uploader_id`, `uploader_name`, `uploader_email`.
  - Em upload com `intent=chat` e `thread_id`:
    - cria **mensagem system** visível com texto humano;
    - inclui payload `ORKIO_EVENT` com `{kind:"upload", file_id, filename, size, mime, uploader_email, ts, ...}`.

- **Admin / Files**
  - `/api/admin/files` e `/api/files` retornam uploader/origin quando disponível.

- **Manus connector (opcional)**
  - Novo endpoint: `POST /api/tools/manus/run`
  - Quando desabilitado: `501 manus_not_enabled`
  - Quando habilitado, faz POST para `${MANUS_URL}/run` com autenticação Bearer e audita request/complete/fail.

## Arquivos alterados / adicionados
- `app/pricing.py` (novo)
- `app/main.py`
- `app/models.py`
- `alembic/versions/0011_patch1007_file_uploader_fields.py` (novo)
- `PATCH_INFO.txt`

## Variáveis de ambiente
- **Pricing**
  - `PRICING_CACHE_TTL_HOURS` (default `6`)

- **Manus (feature-flag)**
  - `MANUS_ENABLED` (`1|true|yes` para habilitar)
  - `MANUS_URL` (base URL do serviço)
  - `MANUS_API_KEY` (token bearer)

## Notas importantes
- Preços de OpenAI possuem **refresh best-effort** (tolerante); se falhar, o fallback mantém o sistema funcional.
- “Modelos futuros” (GPT-5 / Claude / Gemini / Perplexity) estão **preparados no registry**, mas valores fora de OpenAI podem estar como **placeholder** até a integração oficial de cada provider.

## Checklist rápido de validação
1. Upload em thread:
   - mensagem system aparece no chat com nome do arquivo + usuário + data/hora;
   - payload `ORKIO_EVENT` é persistido.
2. `/api/admin/costs`:
   - `total.cost_usd` e `per_agent[].cost_usd` > 0 quando houver uso.
3. `alembic upgrade head` aplica colunas `uploader_*`.
4. Manus:
   - sem env → 501/500;
   - com env → retorna `{ok:true, result:...}` (ou 502 em falha), com logs/audit.
