# Viral Mind Members — Vercel + Supabase + Cakto

Projeto base completo para uma área de membros da Viral Mind com:

- landing de acesso
- login do aluno
- fluxo de primeiro acesso
- dashboard com módulos e aulas
- painel admin básico para cadastrar módulos e aulas
- webhook da Cakto para gravar compras aprovadas
- hospedagem pronta para Vercel

## 1) Stack

- Next.js App Router
- Supabase (Auth + Postgres)
- Vercel (deploy gratuito)
- Cakto via webhook

## 2) Como funciona

1. A compra é aprovada na Cakto.
2. A Cakto envia um webhook para `/api/webhooks/cakto`.
3. O projeto grava a compra na tabela `access_releases`.
4. O aluno entra em `/first-access`, informa o e-mail da compra e cria a senha.
5. O sistema cria o usuário, cria o perfil e gera a matrícula em `enrollments`.
6. O aluno entra no `/login` e acessa `/dashboard`.

## 3) Variáveis de ambiente

Copie `.env.example` para `.env.local` localmente.

Preencha:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `APP_URL`
- `CAKTO_WEBHOOK_SECRET`
- `CAKTO_APPROVED_STATUS`
- `CAKTO_APPROVED_EVENT`
- `CAKTO_DEFAULT_PRODUCT_NAME`
- `CAKTO_DEFAULT_PRODUCT_SLUG`

## 4) Banco no Supabase

No painel do Supabase:

1. Crie um projeto.
2. Vá em SQL Editor.
3. Execute `sql/schema.sql`.
4. Em Authentication, deixe Email/Password habilitado.

### Definir seu usuário como admin

Depois de criar seu primeiro usuário pelo fluxo de primeiro acesso ou pelo Auth do Supabase, rode:

```sql
update public.profiles
set role = 'admin'
where email = 'SEU_EMAIL_AQUI';
```

## 5) Rodar localmente

```bash
npm install
npm run dev
```

Acesse `http://localhost:3000`.

## 6) Deploy gratuito na Vercel

### Método mais simples

1. Crie uma conta na Vercel.
2. Suba este projeto para um repositório no GitHub.
3. Na Vercel, clique em **Add New Project**.
4. Importe o repositório.
5. Adicione as variáveis de ambiente do `.env.example`.
6. Faça o deploy.

O domínio inicial ficará algo como:

```text
https://seu-projeto.vercel.app
```

Defina esse mesmo domínio em `APP_URL`.

## 7) Configurar o webhook da Cakto

Na Cakto, crie um webhook apontando para:

```text
https://SEU_DOMINIO/api/webhooks/cakto?secret=SEU_SEGREDO
```

Ou envie o segredo em header `x-cakto-secret`.

Evento recomendado: compra aprovada.

## 8) Criar conteúdo

- Entre com seu usuário admin.
- Acesse `/admin`.
- Crie módulos e aulas.

## 9) O que ajustar para produção

- colocar sua logo real em `public/`
- trocar textos da landing
- adicionar player de vídeo próprio, Vimeo ou YouTube privado
- criar múltiplos produtos na tabela `products`
- personalizar o parser do webhook se o payload da sua Cakto tiver nomes de campos diferentes

## 10) Observação importante

O projeto está pronto e funcional como base real. Porém, para ficar **100% plugado no seu checkout**, você precisa preencher as variáveis corretas do seu Supabase e do webhook da Cakto.
