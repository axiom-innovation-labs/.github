# Onboarding

Do zero ao primeiro PR em uma tarde.

## 1. Ferramentas

| Ferramenta | Versão | Para quê |
|---|---|---|
| Node.js | 20.17+ (EAS usa 22) | Landings e apps |
| pnpm | 12+ | Apps mobile (`nodeLinker: hoisted`) |
| npm | o que vem com o Node | Landings |
| uv | recente | `axiom-ops` (Python 3.12) |
| GitHub CLI (`gh`) | recente | PRs e issues |
| Expo Go ou Android Studio | recente | Rodar os apps |
| Docker Desktop | recente | Escritório local (opcional) |

## 2. Escolha onde começar

- **Landing** (`<produto>/landing`, `axiom-software`): Next.js + Tailwind 4 + Framer Motion.
  ```bash
  npm install && cp .env.example .env.local && npm run dev   # http://localhost:3000
  ```
- **App mobile** (`<produto>/mobile`): Expo Router + NativeWind + Supabase.
  ```bash
  pnpm install && cp .env.example .env && pnpm start
  ```
  Peça ao mantenedor as chaves públicas do Supabase de desenvolvimento. Chave secreta nunca vai para a máquina de quem contribui.
- **Agents** (`axiom-ops`): Agent Harness em FastAPI e personas em `agents/context/`.
  ```bash
  cd services/axiom-agent-harness && uv sync && uv run pytest
  ```
- **Foundations** (`axiom-foundations`): Golden Templates. Comece um projeto novo copiando a pasta certa (`react-web`, `node-api`, `java-docker`, `terraform-infra`) ou usando o `axiom-mobile-starter` como template. Animações e tour de onboarding saem do `motion-playbook/`.
  ```bash
  cd motion-playbook && npm install && npm run check
  ```
- **Labs** (`rota-porto`): produto paralelo (3D/360° para corretores). Mesmo fluxo de PR, fora da Sprint do Norte.
- **Tools** (`axiom-tools`): `post-studio/` (posts e screenshots de loja), `video-studio/` (motor de vídeos automáticos) e `utils/`.

Os 5 blocos (Products, Labs, Agents, Foundations, Tools) estão no [perfil da org](https://github.com/axiom-innovation-labs). Filtre os repositórios pelos topics `products`, `labs`, `agents`, `foundations` e `tools`.

## 3. Como o código é organizado

Todos os repos seguem as mesmas camadas:

- `core`: entidades, regras e casos de uso, sem dependência de framework.
- `infrastructure`: Supabase, HTTP, storage, analytics.
- `presentation`: componentes em atomic design (atoms → molecules → organisms → templates).
- `shared`: constantes, tipos e utilitários.
- `test`: testes (vitest/pytest).

Nos apps mobile, cada funcionalidade vive em `src/features/<feature>/{domain,infrastructure,presentation}` e a configuração do app fica em `src/config/app.config.ts`.

## 4. Como trabalhamos (Scrum)

O quadro é o Project **"Axiom — Scrum Master Backlog"** da organização. Um card anda por estas colunas:

`Inception / Discovery` → `Product Backlog` → `Sprint Atual (Norte Golden Master)` → `Em Desenvolvimento` → `Review & QA (ECC)` → `Pronto para Deploy` → `Concluído`

- **Sprints** de 1 a 2 semanas. No Planning entram só cards com critérios de aceite escritos.
- **Rótulos de escopo:**
  - `free-70%`: o que gera hábito e lead.
  - `plus-30%`: o que gera receita.
- **Definition of Done:**
  - typecheck e testes passando;
  - RLS conferido quando há dado de usuário;
  - testado num celular de verdade quando é mobile;
  - PR revisado.

## 5. Primeiro PR

1. Pegue um card com o rótulo `good first issue` no Project e mova para `Em Desenvolvimento`.
2. Crie `feat/<assunto>` a partir da `main`.
3. Rode `npx tsc --noEmit` e os testes. O typecheck é obrigatório: PR com erro de tipo não é revisado.
4. Abra o PR seguindo o [CONTRIBUTING](CONTRIBUTING.md), linke o card e mova-o para `Review & QA (ECC)`.
