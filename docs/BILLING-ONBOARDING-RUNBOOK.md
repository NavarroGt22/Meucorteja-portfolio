# Cadastro, teste gratis e cobranca PIX

Este documento cobre o fluxo de frontend para cadastro publico de barbearias, teste gratis,
avisos de vencimento, bloqueio por cobranca e checkout PIX. A fonte de verdade dos dados e
da conciliacao financeira continua na API; este repositorio implementa a experiencia web e o
contrato esperado pelos endpoints.

## Codepaths principais

- `app/cadastro/page.tsx` renderiza a entrada publica "Teste gratis por 7 dias".
- `components/admin/AdminSignupForm.tsx` valida o formulario, chama o cadastro publico e
  grava a sessao administrativa recebida.
- `lib/admin/billing.ts` concentra os endpoints de cobranca, tipos de resposta, planos de
  fallback e formatacao monetaria/data.
- `components/admin/billing/AdminBillingGate.tsx` envolve o painel em
  `app/admin/[salonSlug]/page.tsx` e decide entre banner, painel normal ou tela bloqueada.
- `components/admin/billing/PixCheckoutModal.tsx` gera PIX, mostra QR Code/copia-e-cola e
  consulta o status do pagamento periodicamente.
- `lib/admin/billing-lock.ts` transforma respostas `BILLING_LOCKED` em evento local para o
  painel trocar para a tela de regularizacao.
- `lib/api.ts` passa chamadas autenticadas pelo detector de bloqueio, exceto sessoes de
  suporte, que seguem pelo proxy de suporte.

## Contrato HTTP usado pelo frontend

Todos os caminhos abaixo usam `NEXT_PUBLIC_API_URL` normalizado por `lib/config.ts` e recebem
o prefixo `/api/v1`, exceto quando a variavel nao existe e o app roda em modo mock.

| Fluxo | Metodo e path | Observacoes do frontend |
| --- | --- | --- |
| Cadastro publico | `POST /public/signup` | Nao envia token. Envia `salonName`, `ownerName`, `phone`, `email`, `password` e o header `X-Custom-Host` com o host atual. Espera `token`, `refreshToken`, `user`, `salonSlug` e `adminUrl`. |
| Status de cobranca | `GET /admin/billing/status` | Chamado apenas para `OWNER` fora de sessao de suporte. Atualiza no carregamento e ao voltar para a aba, no maximo a cada 5 minutos sem refresh forcado. |
| Escolher plano | `POST /admin/billing/choose-plan` | Envia `{ level }`, hoje `PRO` ou `ENTERPRISE`, e espera os dados do PIX. |
| Gerar PIX de mensalidade | `POST /admin/billing/pix` | Usado para pagar fatura atual quando ja existe plano/pendencia. |
| Consultar PIX | `GET /admin/billing/pix/:paymentId` | Consultado a cada 4 segundos enquanto o modal esta aberto e o PIX nao expirou. |

Erros de cadastro tratados pela interface:

- `EMAIL_IN_USE` ou HTTP `409`: marca o campo de email e orienta login.
- `RATE_LIMITED` ou HTTP `429`: mostra aviso para aguardar.
- `VALIDATION_ERROR` ou HTTP `400`: aceita `details` como lista `{ path, message }` ou objeto
  `{ campo: mensagem }` e associa aos campos do formulario.

Para bloqueio de cobranca, o `code` do corpo e a fonte da verdade: respostas HTTP `402` ou
`403` com `code: "BILLING_LOCKED"` disparam o evento local. `lockReason` pode ser
`TRIAL_ENDED` ou `OVERDUE`.

## Jornada do cadastro ate o primeiro acesso

1. O usuario acessa `/cadastro` no host da plataforma administrativa.
2. O formulario exige:
   - nome da barbearia com pelo menos 2 caracteres e slug derivavel;
   - nome completo com pelo menos duas partes;
   - WhatsApp com DDD, 10 ou 11 digitos;
   - email valido;
   - senha com pelo menos 8 caracteres.
3. A interface gera uma pre-visualizacao de link em `app.<dominio>/<slug>`, mas o slug final
   vem da API na resposta do cadastro.
4. Depois do `POST /public/signup`, o frontend grava `token`, `refreshToken` e `user` via
   `setSession`.
5. O redirecionamento usa `adminUrl` somente se for um caminho seguro iniciado por
   `/admin/<slug>`. Caso contrario, usa `/admin/<salonSlug>` ou `/login`.

## Banners, bloqueio e PIX

`AdminBillingGate` fica dentro de `AdminAuthGuard`, em torno do `AdminDashboard`.

- Durante o teste gratis ativo, o OWNER ve um banner com dias restantes e CTA para escolher
  plano.
- Quando `showDueWarning` vem ativo com uma fatura, o OWNER ve o valor restante, a data de
  vencimento no fuso `America/Sao_Paulo` e a chave PIX quando a API enviar `pixKey`.
- O aviso de vencimento pode ser dispensado ate o dia seguinte. A chave de `localStorage` usa
  o tenant (`tenant.id`, `tenant.slug` ou `salonSlug`) para nao misturar barbearias.
- Se o painel estiver bloqueado e o usuario nao for OWNER, a tela orienta pedir ao
  responsavel pela barbearia para regularizar.
- Se o teste acabou (`TRIAL_ENDED`), o OWNER escolhe um plano e gera PIX.
- Se ha atraso (`OVERDUE` ou motivo ausente), o OWNER gera PIX para a pendencia atual.

O modal PIX possui estados explicitos:

- `loading`: gerando cobranca;
- `ready`: QR Code e copia-e-cola disponiveis;
- `paid`: pagamento confirmado e `refresh(true)` acionado;
- `expired`: codigo expirado ou cancelado;
- `nothing`: API respondeu `NOTHING_TO_PAY`;
- `error`: falha ao gerar cobranca.

Status `approved`, `paid` ou `paid: true` liberam a tela localmente e forcam novo status de
cobranca. Falhas temporarias ao consultar o pagamento nao fecham o modal; o frontend tenta
novamente no proximo ciclo.

## Constraints operacionais

- `NEXT_PUBLIC_API_URL` precisa apontar para a origem da API sem `/api/v1`; o prefixo e
  adicionado por `apiUrl`.
- `NEXT_PUBLIC_USE_MOCK_ADMIN=true`, ou ausencia de `NEXT_PUBLIC_API_URL`, ativa modo mock e
  nao valida o fluxo real de cobranca.
- O painel de suporte nao consulta `/admin/billing/status` e usa `supportFetch`; bloqueios
  de cobranca para suporte dependem das respostas do proxy/API, nao do status do OWNER.
- A lista de planos da API tem precedencia. Se vier vazia ou ausente, o frontend mostra o
  fallback `PRO` (R$ 110, ate 3 barbeiros) e `ENTERPRISE` (R$ 250, ate 20 barbeiros).
- Datas civis `YYYY-MM-DD` sao formatadas sem deslocamento de fuso; timestamps usam
  `America/Sao_Paulo` na exibicao.
- A confirmacao financeira real, idempotencia, validade do PIX e liberacao persistente sao
  responsabilidades da API. O frontend apenas reflete o contrato recebido.

## Troubleshooting

- **Cadastro cria conta, mas nao abre o painel:** conferir se a API retornou `adminUrl`
  relativo (`/admin/<slug>`) ou `salonSlug`; URLs absolutas ou caminhos fora de `/admin/`
  sao rejeitados pelo frontend.
- **Formulario mostra erro generico em vez de campo:** verificar o formato de `details` em
  `VALIDATION_ERROR`. O frontend reconhece lista com `path`/`field` ou objeto por nome de
  campo.
- **Banner de cobranca nao aparece para OWNER:** confirmar role `OWNER`, ausencia de marcador
  de suporte e resposta de `/admin/billing/status`. Erros de rede ou API antiga sem endpoint
  sao ignorados para nao impedir o painel.
- **Tela nao bloqueia apos uma mutacao negada pela API:** conferir se a resposta e `402` ou
  `403` com corpo JSON contendo `code: "BILLING_LOCKED"`.
- **PIX pago nao libera a tela:** conferir `GET /admin/billing/pix/:paymentId`; o frontend
  considera pago quando `paid === true` ou status textual `approved`/`paid`.
- **Aviso de vencimento reaparece no mesmo dia:** `localStorage` pode estar indisponivel
  (modo privado/restricao do navegador) ou o tenant usado na chave mudou.
