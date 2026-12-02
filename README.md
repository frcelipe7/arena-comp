# Portal Arena Comp 2026

Site oficial da Arena Comp 2026, gincana do curso de Engenharia de Software da UEPA, Campus Parauapebas.

O site é **estático**: só arquivos HTML, CSS, JavaScript, imagens e PDFs. **Não usa banco de dados, PHP, Node.js nem nenhum programa rodando no servidor.** Basta um servidor web comum (Nginx, Apache, IIS etc.).

---

## ✅ O build já está pronto

**Não é preciso instalar nem compilar nada.** O site pronto para publicar está na pasta:

```
site-pronto/arena-comp/
```

(O mesmo conteúdo também pode ser enviado compactado como `arena-comp-site.zip`.)

---

## Como colocar o site no ar

O site foi preparado para a **raiz** de um domínio ou subdomínio: **https://arenacomp.feliperaphael.com.br/**

### 1. Copie os arquivos

Copie **tudo o que está dentro** de `site-pronto/arena-comp/` para a pasta pública do domínio. Não copie a pasta `arena-comp` em si, só o conteúdo. O resultado deve ficar assim:

```
/var/www/arenacomp.feliperaphael.com.br/
├── index.html
├── 404.html
├── _next/
├── brand/
├── docs/
├── cronograma/
└── ...
```

### 2. Configure o servidor

Exemplo para Nginx (também em [`deploy/nginx-arena-comp.conf`](deploy/nginx-arena-comp.conf)):

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name arenacomp.feliperaphael.com.br;

    root /var/www/arenacomp.feliperaphael.com.br;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    error_page 404 /404.html;

    location /_next/static/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

Teste e recarregue:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Para ativar o HTTPS com o Certbot:

```bash
sudo certbot --nginx -d arenacomp.feliperaphael.com.br
```

### 3. Acesse

Abra **https://arenacomp.feliperaphael.com.br/**. A página inicial deve aparecer colorida e com o mascote.

Se abrir **sem cores**, confira se o `index.html` e a pasta `_next` estão direto na pasta pública. O site não funciona em uma subpasta (como `/arena-comp/`) sem gerar um novo pacote.

---

## O que se atualiza sozinho

O servidor **não precisa ser mexido** durante o evento. Duas partes do site são atualizadas direto pelo Google, no navegador de quem acessa:

- **Placar:** lido da planilha de pontuação (aba `Página1`), a cada 60 segundos.
- **Galeria de fotos:** as fotos colocadas na pasta **ArenaComp** do Google Drive aparecem no site em até ~8 minutos.

Isso depende apenas de a planilha e a pasta do Drive continuarem compartilhadas como **"Qualquer pessoa com o link: Leitor"**.

---

## Para quem mantém o projeto

### Requisitos

Node.js 20 ou superior.

```bash
npm install
npm run dev        # desenvolvimento: http://localhost:3000/
npm run build      # gera a pasta out/ (baixa antes a planilha e a lista de fotos)
npm run preview    # testa a pasta out/ em http://localhost:3000/
```

### Gerar um novo pacote

1. `npm run build` (gera a pasta `out/`).
2. Substitua o conteúdo de `site-pronto/arena-comp/` pelo conteúdo de `out/`.
3. Se for enviar compactado: gere `arena-comp-site.zip` com `site-pronto/LEIA-ME.txt` e a pasta `arena-comp`.

O padrão é a raiz do domínio. Para publicar em uma subpasta:

```bash
PUBLIC_BASE_PATH="/outro-caminho" npm run build   # https://dominio/outro-caminho/
```

Os metadados de compartilhamento usam `https://arenacomp.feliperaphael.com.br`; para outro domínio, defina `NEXT_PUBLIC_SITE_URL`.

### Placar (Google Sheets)

Planilha de pontuação, aba **`Página1`**, tabela com as colunas `Equipes`, `Algoritmo`, `Maratona`, `Torta na Cara`, `Robótica`, `Bônus` e `Total`. Os valores são **pontos** (100, 80, 60…); célula vazia significa "ainda não lançado". A equipe pode ser escrita pelo nome (Pressman) ou pela cor (Azul).

`npm run pontuacao -- --ver` mostra o que o site está lendo.

### Galeria (Google Drive + Google Sheets)

```
Pasta ArenaComp no Drive ──a cada 5 min──▶ aba "Galeria" da planilha ──▶ site
          script da planilha (deploy/planilha-galeria.gs)
```

Subpastas do Drive: `03-dezembro`, `04-dezembro`, `algoritmo-natural`, `maratona-programacao`, `perguntas-respostas`, `robotica`, `premiacao`, `bastidores` e `equipes/<equipe>` (`pressman`, `turing`, `sommerville`, `kurose`, `ada`, `grace`). A pasta define o filtro em que a foto aparece; a **Descrição** do arquivo no Drive vira a legenda.

**Instalação do script (uma vez, pela conta dona da planilha):**

1. Planilha de pontuação → **Extensões → Apps Script**.
2. Cole o conteúdo de [`deploy/planilha-galeria.gs`](deploy/planilha-galeria.gs) e salve.
3. Selecione a função **`instalar`** → **Executar** → autorize (em "O Google não verificou este app": Avançado → Acessar).

A aba **Galeria** passa a se atualizar sozinha a cada 5 minutos; o menu **Arena Comp → Atualizar galeria agora** força a atualização. Não renomeie as abas `Galeria` e `Página1`.

### Onde mudar o conteúdo

Tudo em `src/data/`, sem mexer no visual:

| Arquivo | Conteúdo |
| --- | --- |
| `teams.ts` | Equipes, líderes, vice-líderes e integrantes |
| `schedule.ts` | Cronograma dos dois dias |
| `challenges.ts` | Regras e critérios de cada desafio |
| `scoring.ts` | Pontos por colocação, bônus, desempate e nota extra |
| `faq.ts` | Perguntas frequentes |
| `rules.ts` | Regulamento por capítulo |
| `event.ts` | Datas, local, documentos e menu |
| `results.ts` | Placar manual (usado só se a planilha não tiver pontos) |

Depois de alterar, gere um novo pacote.

### Estrutura

```
src/app/          páginas (rotas)
src/components/   componentes visuais
src/data/         conteúdo do site
src/lib/          leitura da planilha/Drive, placar, downloads
public/           imagens (brand/), PDFs (docs/) e imagem de compartilhamento
scripts/          leitura da planilha e do Drive no build; preview local
deploy/           script da planilha (galeria) e exemplo de Nginx
site-pronto/      build pronto para publicar (pasta arena-comp + LEIA-ME.txt)
assets-src/       artes originais em alta resolução (não vão para o site)
```

Tecnologias: Next.js 15 (exportação estática), TypeScript, Tailwind CSS 4, GSAP, Lenis, Lucide e fflate.
