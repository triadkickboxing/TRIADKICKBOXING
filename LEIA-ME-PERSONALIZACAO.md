# 🥊 TRIAD KICKBOXING — APP DA ACADEMIA

Template já personalizado com a marca, cores, logo e fundo do cliente.
Faltam APENAS os dados de contato e as credenciais (seção "Ainda falta").

## ✅ Já feito
- Nome: **TRIAD KICKBOXING** em todas as telas, splash, carteirinha, recibos e pushes
- Cores: vermelho vivo `#E50914` + vermelho escuro `#A3000B` (app do aluno, admin, página de instalar, carteirinha e notificações)
- Logo: `logo.png` (gerada da imagem enviada) — header do painel, menu, splash, favicon
- Ícones PWA: `icone-192.png` / `icone-512.png` (gerados da logo)
- Fundo do painel: `fundo.png` (lutador recortado do mockup)
- Fundo do login: `fundo-login.jpg` (imagem vertical limpa enviada pelo cliente)
- Tela de login refeita no estilo aprovado: fundo do lutador em tela cheia, logo com
  brilho vermelho, campos com ícones, botão "Entrar" e botões sociais (Facebook,
  Instagram, WhatsApp) só com os símbolos
- Home do aluno refeita no estilo aprovado: card de status verde/vermelho,
  grade com 6 atalhos (Mensalidades, Pagar, Carteirinha, Perfil, Configurações, Suporte)
  e barra de navegação inferior (Início / Histórico / Perfil / Mais)
- Versão do service worker: v70 (suba a cada deploy)
- Login em MODO APP (v5.2): 100dvh, SEM rolagem de página, logo/espaçamentos
  proporcionais à altura do celular, redes sociais ancoradas embaixo, sem efeito
  elástico de navegador; testado em 390x844 e 360x640 (zero rolagem)
- Login blindado: estilos críticos inline + `<style>` interno no `index.html`
  (não quebra se o style.css vier velho do cache) e cache-bust `style.css?v=70`
  ⚠️ NÃO teste pela visualização do Google Drive — ela corta CSS/JS. Suba numa
  hospedagem (ou abra o arquivo direto no Chrome) para ver o resultado real.

## 🥊 Adaptação KICKBOXING (feita)
- Graduação: branca → amarela → laranja → verde → azul → marrom → preta
  (removidas roxa/coral/vermelha/cinza do jiu-jitsu; na preta o grau vira **Dan**)
- A faixa continua TEXTO LIVRE no cadastro do aluno — o professor escreve
  ex.: `Branca`, `Amarela`, `Preta 2º Dan` (o app lê cor e grau automaticamente)
- Emojis 🥋 → 🥊, "tatame" → "treino/ringue", "Oss!" → "Bons treinos!",
  splash e carteirinha sem "Jiu-Jitsu"

## ⏳ Ainda falta preencher (busque por `{{` e pelos textos em MAIÚSCULO)

### 1. Contatos
| Placeholder | Onde | Formato |
|---|---|---|
| `{{URL_DO_SITE}}` | Mensagens de cobrança (admin), `instalar.html` | `https://triadkickboxing.com.br` |
| `{{WHATSAPP_COM_DDI_1}}` / `_2` | Links wa.me (login, instalar, suporte no app) | `5592999998888` (só dígitos) |
| `{{WHATSAPP_EXIBICAO}}` | Texto do número na tela de login/recibo | `(92) 99999-8888` |
| `{{NOME_CONTATO_1}}` / `_2` | Nomes dos contatos na tela de login | `Professor João` |
| `{{LINK_FACEBOOK}}` | Botão do Facebook no login | URL da página |
| `{{LINK_INSTAGRAM}}` | Botão do Instagram no login | URL do perfil |
| `{{USUARIO_INSTAGRAM}}` | Texto `@...` no login | `@triadkickboxing` |
| `{{CIDADE_UF}}` | Rodapé do recibo | `Manaus/AM` |

> O número do suporte dentro do app fica em `painel-ajustes.js` (constante
> `WHATSAPP_PROFESSOR`) — preencha com o `{{WHATSAPP_COM_DDI_1}}`.

### 2. Credenciais (obrigatório pra funcionar)
| Arquivo | O que trocar |
|---|---|
| `supabase-config.js` | `https://SEU-PROJETO.supabase.co` + `sb_publishable_SUA_CHAVE_PUBLISHABLE_AQUI` |
| `painel-financeiro.js` | `MP_PUBLIC_KEY` = `APP_USR-SUA_CHAVE_PUBLICA_MERCADO_PAGO` |
| `push-notificacoes.js` | `PUSH_VAPID_PUBLIC_KEY` = `COLE_AQUI_SUA_CHAVE_VAPID_PUBLICA` |

⚠️ As chaves VAPID e do Mercado Pago do projeto antigo NÃO servem aqui —
gere novas no projeto Supabase/Mercado Pago do cliente (`npx web-push generate-vapid-keys`).

### 3. Banco de dados
Replicar no Supabase novo as tabelas (`perfis`, `mensalidades`, `avisos`,
`audit_log`, `push_subscriptions`, `sistema_config`) e Edge Functions
(`gerar-pix`, `verificar-pagamento`, `gerar-pagamento-cartao`,
`criar-mensalidade-aluno`, `criar-aluno-admin`, `deletar-aluno`,
`alerta-acesso`, `enviar-push-mural`), além do bucket `fotos-perfil`.

### 4. APK (opcional)
Colocar o arquivo em `instalar.html` (link `{{URL_DO_SITE}}/app.apk`).
