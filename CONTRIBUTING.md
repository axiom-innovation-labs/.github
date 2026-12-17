# Contribuindo com a Axiom

Vale para todos os repositórios da `axiom-software-ai`. Um repo pode ter regras extras no próprio README.

## Branches

- `main` é produção: as landings fazem deploy na Vercel a partir dela. Ninguém faz push direto na `main`.
- Trabalho novo sai de `main` numa branch `feat/<assunto>`. Correção: `fix/<assunto>`. Performance: `perf/<assunto>`. Tarefas de manutenção: `chore/<assunto>`.
- Uma branch, um assunto. Se cresceu demais, divida em dois PRs.

## Commits

- Mensagem curta no imperativo, com prefixo: `feat:`, `fix:`, `perf:`, `chore:`, `docs:`, `test:`, `build:`.
- Nunca commite `.env`, chaves, tokens ou arquivos de assinatura (`.p8`, `.p12`, `.jks`, `.mobileprovision`). Só o `.env.example`.

## Antes de abrir o PR

Obrigatório, sem exceção:

```bash
npx tsc --noEmit   # zero erros de tipo
npm test           # ou pnpm test, conforme o repo
npm run lint       # quando o repo tiver lint
```

Nos apps mobile, rode também `npx expo-doctor`.

## Pull requests

- Descreva o que muda, por quê e como testar. Print ou vídeo para mudança visual.
- Marque o que ainda não foi verificado.
- Toda mudança de schema do Supabase vai como migration nova em `supabase/migrations/`, com RLS. Nunca edite uma migration já aplicada.
- O merge na `main` é feito pelo mantenedor depois da revisão.

## Regras de produto que não negociamos

- O plano do usuário vem da tabela `subscriptions` (escrita só pelo webhook). O cliente nunca grava o próprio tier.
- O app iOS não tem link de checkout Stripe (Apple Guideline 3.1.1).
- Analytics nunca recebe dado pessoal (nome, e-mail, valores de salário).
