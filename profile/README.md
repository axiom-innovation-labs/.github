<div align="center">

# Axiom • Software & AI

**Estúdio de produtos digitais com IA aplicada. Um núcleo de engenharia, três verticais.**

[www.useaxiom.cloud](https://www.useaxiom.cloud)

</div>

---

## O que fazemos

A Axiom constrói apps de assinatura para nichos que ainda resolvem tudo na planilha: finanças pessoais, treino e nutrição, leilões de imóveis. Cada produto nasce do mesmo starter mobile e da mesma base de billing. Os agentes do nosso escritório autônomo ajudam a construir, testar e lançar.

## Mapa da organização

```
axiom-innovation-labs
├── 1 · PRODUCTS (Core SaaS) ............ topic:products
│   ├── norte ............ /landing · /mobile   Norte Finanças (Golden Master)
│   ├── kinetix .......... /landing · /mobile   Kinetix Fit
│   ├── arremate ......... /landing · /mobile   Arremate AI
│   └── Institucional .... axiom-software (useaxiom.cloud)
├── 2 · LABS / Produtos Paralelos ....... topic:labs
│   └── rota-porto ....... Visualização 3D de plantas & Tour 360°
├── 3 · AGENTS .......................... topic:agents
│   └── axiom-ops ........ /agents/harness · /agents/context (7 Jarvis + Contexto de Animações)
├── 4 · FOUNDATIONS ..................... topic:foundations
│   ├── axiom-foundations  /mobile-expo · /react-web · /java-docker · /terraform-infra · /motion-playbook
│   └── axiom-mobile-starter (template Expo)
└── 5 · TOOLS ........................... topic:tools
    └── post-studio ...... posts e screenshots de loja (Satori)
```

Filtre a lista de repositórios pelos topics: [products](https://github.com/orgs/axiom-innovation-labs/repositories?q=topic%3Aproducts) · [labs](https://github.com/orgs/axiom-innovation-labs/repositories?q=topic%3Alabs) · [agents](https://github.com/orgs/axiom-innovation-labs/repositories?q=topic%3Aagents) · [foundations](https://github.com/orgs/axiom-innovation-labs/repositories?q=topic%3Afoundations) · [tools](https://github.com/orgs/axiom-innovation-labs/repositories?q=topic%3Atools)

## 1 · Products (Core SaaS)

Cada produto é **um monorepo**: `landing/` (Next.js na Vercel, Root Directory = `landing`) e `mobile/` (Expo), com o histórico dos repositórios antigos preservado.

| Produto | O que resolve | Repo | Site | Status |
|---|---|---|---|---|
| **Norte Finanças** | Inteligência financeira para solteiros e casais: 50/30/20, Módulo Casal e Open Finance (Pluggy) | [norte](https://github.com/axiom-innovation-labs/norte) | [site](https://norte-landing-seven.vercel.app) | 🟢 Golden Master (Sprint atual) |
| **Kinetix Fit** | Treino e nutrição com scanner de refeição por IA | [kinetix](https://github.com/axiom-innovation-labs/kinetix) | [site](https://kinetix-landing-kappa.vercel.app) | 🟡 MVP, replica o padrão do Norte |
| **Arremate AI** | Auditoria de editais de leilão de imóveis com IA | [arremate](https://github.com/axiom-innovation-labs/arremate) | [site](https://arremate-ai-landing.vercel.app) | 🟡 MVP, replica o padrão do Norte |

Os repositórios antigos `*-landing` e `*-mobile` (topic `legacy`) ficam só até a Vercel apontar para os monorepos; depois saem.

**Institucional:** [axiom-software](https://github.com/axiom-innovation-labs/axiom-software) é o site [www.useaxiom.cloud](https://www.useaxiom.cloud).

## 2 · Labs / Produtos Paralelos

| Repo | O que é |
|---|---|
| [rota-porto](https://github.com/axiom-innovation-labs/rota-porto) | **PropTech 3D.** Plataforma paralela para corretores e construtoras com visualização 3D de plantas e tour 360° de condomínios (gêmeo digital com CesiumJS + Google Photorealistic Tiles). Incubado em paralelo, sem concorrer com a Sprint do Norte. |

## 3 · Agents

| Pasta em [axiom-ops](https://github.com/axiom-innovation-labs/axiom-ops) | Papel |
|---|---|
| `/agents/harness` → `services/axiom-agent-harness` | Motor de execução: FastAPI + checkpoints + budget guard + memória ECC, pronto para virar LangGraph. Telemetria v1 (Live Ops) e v2 (eventos de grafo para o Habblaud e o futuro escritório 3D). |
| `/agents/context` | As 7 personas Jarvis (Product Owner/Supervisor, Backend, Frontend, Mobile, Head of Growth, Social Media, Art Director) com frontmatter para LangGraph + RAG |
| `/agents/context/motion-and-animations.md` | Contexto de Animações: receitas de motion por produto, tour interativo e regras de performance |
| `infra/axiom-office-local` | Escritório local Paperclip/Habblaud |

Os repositórios `jarvis-*` estão arquivados (topic `legacy`): o conteúdo já está em `/agents/context` na `main`.

## 4 · Foundations

[axiom-foundations](https://github.com/axiom-innovation-labs/axiom-foundations) reúne os Golden Templates, que também são fonte do RAG de código dos agentes:

| Pasta | Base |
|---|---|
| `/mobile-expo` | Guia do [axiom-mobile-starter](https://github.com/axiom-innovation-labs/axiom-mobile-starter) (Expo 58 + Supabase + RevenueCat/Stripe) |
| `/react-web` | React + Vite com Clean Architecture e Atomic Design (`dragon_community`) |
| `/java-docker` | Java 21 + Spring Boot + Flyway + Docker multi-stage (`desafio-votacao-fullstack`) |
| `/terraform-infra` | AWS EC2 + RDS + S3/CloudFront + SSM, com diagrama de arquitetura |
| `/motion-playbook` | Snippets de motion das landings e do onboarding Duolingo + **`interactive-tour/`** (walkthrough com spotlight do `desafio-votacao-fullstack`) |

## 5 · Tools

| Repo | Papel |
|---|---|
| [post-studio](https://github.com/axiom-innovation-labs/post-studio) | Posts, carrosséis e screenshots de loja gerados com Satori |

## Stack

`Expo / React Native` · `Supabase` · `Next.js / Vercel` · `FastAPI / ECC` · `Stripe` · `Claude API`

## Arquitetura

```
 YouTube · Instagram · Meta/Google Ads
                │
                ▼
 Landing (Next.js na Vercel, GA4 + Meta Pixel)
                │
                ▼
 Stripe Checkout (Web-to-App, Plano Fundador)
                │ webhook
     ┌──────────┼──────────────┐
     ▼          ▼              ▼
 Supabase    Supabase       Supabase
 Norte       Kinetix        Arremate
 (cada um com Auth, RLS, subscriptions e Edge Functions próprios)
                │
                ▼
 App: Android + PWA iOS no Dia 1 → App Store iOS nativa
```

- **Um Supabase por produto.** Dados, Auth e cobrança isolados: um incidente num produto não vaza para outro.
- **`subscriptions` é a fonte da verdade do plano.** Só o webhook escreve nela; o app lê o entitlement e o cliente nunca grava o próprio tier.
- **Web-to-App.** O pagamento acontece na web, pelo Stripe. O app iOS não tem link de checkout (Apple Guideline 3.1.1).
- **Camadas e atomic design** em todos os repositórios: `core` / `infrastructure` / `presentation` / `shared` / `test`.

## Estratégia de distribuição

1. **Dia 1:** Android (APK e depois Google Play) e **PWA no iOS** ("Adicionar à Tela de Início"). Zero custo de loja e validação rápida.
2. **Depois dos primeiros 15 clientes pagantes:** a receita deles paga a conta Apple Developer e o build nativo, e o app entra na App Store iOS.

## Meta do ciclo

**300 assinantes × R$ 50/mês = R$ 15.000 de MRR**, começando pelo Norte.

## Quer contribuir?

Leia o [ONBOARDING](https://github.com/axiom-innovation-labs/.github/blob/main/ONBOARDING.md) e o [CONTRIBUTING](https://github.com/axiom-innovation-labs/.github/blob/main/CONTRIBUTING.md).
