# Arquitetura atual

Atualizado em 06/11/2026. Versão anterior (Coolify/Neon/R2) em [`historico/`](historico/ARQUITETURA-2026-10-coolify-neon-r2.md).

## Visão geral

```
Navegador ──HTTPS/HTTP3──► Caddy (borda da VPS, Let's Encrypt)
                              │  rota gerada pelo CLI `site` (/srv/platform/caddy/sites/cmdca.caddy)
                              ▼
                      container cmdca-web (Next.js 16 + Payload 3, Node 24, standalone)
                         │                         │
                         ▼                         ▼
          Postgres 17 compartilhado          /srv/sites/cmdca/data/media
          (banco e usuário `cmdca`,           montado em /app/media
           rede interna `db`)                 (PDFs e imagens do CMS)
```

| Camada | Onde roda | Observação |
| --- | --- | --- |
| Site público + painel `/admin` | Container na VPS `zehonorato` (plataforma `vps-platform` 1.0) | Imagem `ghcr.io/vhonorato02/cmdca:<sha>`, limite de 512 MB, raiz somente leitura (ver abaixo) |
| Banco | Postgres 17 da plataforma | `DATABASE_URL` injetada pela plataforma; migrations rodam no start (`prodMigrations`) |
| Mídia | Disco da VPS | Servida por `/api/media/file/<arquivo>` com a regra de acesso do Payload |
| HTTPS, redirecionamentos 301 | Caddy da plataforma | `www.cmdcapinda.org` canônico; raiz, `pt.` e o domínio temporário redirecionam |
| Build e testes | GitHub Actions | Nada é compilado na VPS |
| Backup | restic local diário na VPS + cópia off-site | Ver [`OPERACOES.md`](OPERACOES.md) |

**Fora do runtime:** o projeto antigo da Vercel (pausado, 503, aguardando exclusão) não é usado pelo portal; o bucket R2 `cmdca-media` foi excluído em 07/11/2026 (arquivos já estavam na VPS). GitHub/GHCR e o DNS (Wix) são serviços de entrega, não hospedam dados.

**Não é PWA:** sem manifest, service worker, push ou modo standalone (decisão do dono, 04/11/2026).

## Terceiros carregados pelo navegador

| Serviço | Quando | Por quê |
| --- | --- | --- |
| VLibras (`vlibras.gov.br`, `cdn.jsdelivr.net`) | Só quando a pessoa aciona "Libras" (ADR 0006) | Tradução para Libras do Governo Federal; sem alternativa local equivalente |
| Mosaicos do OpenStreetMap | Só em mapas (rede de proteção) | Mapa de endereços; a CSP limita a `*.tile.openstreetmap.org` |

Nenhum outro domínio externo é permitido pela CSP (`src/security/csp.ts`).

## Segurança da aplicação

- Papéis: `admin`, `editor`, `juridico` (`src/access/index.ts`). Todos editam e publicam; só `admin` exclui, envia à lixeira e gerencia usuários.
- Visitante lê só o que está **publicado e fora da lixeira** (`publishedLiveOrLoggedIn`); reuniões reservadas nunca saem. Isso vale também para o arquivo direto em `/api/media/file/`.
- Troca de senha obrigatória no primeiro acesso, limite de login por IP (ADR 0010), CSP (ADR 0008), sem SMTP (ADR 0009: senha é redefinida por um administrador), GraphQL desligado.
- Cabeçalhos: HSTS com preload, `X-Frame-Options`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, `X-Robots-Tag: noindex` no `/admin`, `X-Release-Commit` com o SHA no ar.

## Cache e mídia

O contêiner usa `READONLY=1`. O Next.js 16.4.6 grava imagens em `/app/.next/cache` (tmpfs com limite de 96 MiB) e páginas regeneradas em `/app/.next/server/route-cache` (tmpfs com limite de 32 MiB). Os dois diretórios usam modo 1777 e são recriados a cada publicação. A mídia em `/app/media` permanece no disco e entra no backup.

O Dockerfile envelhece o HTML pré-gerado para forçar a leitura do banco no primeiro acesso. Após publicar, confira a página inicial e procure erros de escrita no log. Nunca monte um volume vazio sobre `.next/server/app`, onde também fica o código.
