<div align="center">

# Axiom • Software & AI

**Estúdio de produtos digitais com IA aplicada. Um núcleo de engenharia, três verticais.**

[www.useaxiom.cloud](https://www.useaxiom.cloud)

</div>

---

## O que fazemos

A Axiom constrói apps de assinatura para nichos que ainda resolvem tudo na planilha: finanças pessoais, treino e nutrição, leilões de imóveis. Cada produto nasce do mesmo starter mobile e da mesma base de billing. Os agentes do nosso escritório autônomo ajudam a construir, testar e lançar.

## Produtos

| Produto | O que resolve | Landing | App | Status |
|---|---|---|---|---|
| **Norte Finanças** | Inteligência financeira para solteiros e casais: 50/30/20, Módulo Casal e Open Finance (Pluggy) | [norte-landing](https://github.com/axiom-innovation-labs/norte-landing) · [site](https://norte-landing-seven.vercel.app) | [norte-mobile](https://github.com/axiom-innovation-labs/norte-mobile) | 🟢 Golden Master (Sprint atual) |
| **Kinetix Fit** | Treino e nutrição com scanner de refeição por IA | [kinetix-landing](https://github.com/axiom-innovation-labs/kinetix-landing) · [site](https://kinetix-landing-kappa.vercel.app) | [kinetix-mobile](https://github.com/axiom-innovation-labs/kinetix-mobile) | 🟡 MVP, replica o padrão do Norte |
| **Arremate AI** | Auditoria de editais de leilão de imóveis com IA | [arremate-ai-landing](https://github.com/axiom-innovation-labs/arremate-ai-landing) · [site](https://arremate-ai-landing.vercel.app) | [arremate-mobile](https://github.com/axiom-innovation-labs/arremate-mobile) | 🟡 MVP, replica o padrão do Norte |

**Institucional:** [axiom-software](https://github.com/axiom-innovation-labs/axiom-software) é o site [www.useaxiom.cloud](https://www.useaxiom.cloud).

## Motores internos

| Repo | Papel |
|---|---|
| [axiom-ops](https://github.com/axiom-innovation-labs/axiom-ops) | Agent Harness (FastAPI + memória ECC), escritório local Paperclip/Habblaud e docs da operação |
| [post-studio](https://github.com/axiom-innovation-labs/post-studio) | Posts e screenshots de loja gerados com Satori |
| [axiom-mobile-starter](https://github.com/axiom-innovation-labs/axiom-mobile-starter) | Base Expo + Supabase + billing de todos os apps |
| `jarvis-*` | Definições dos agentes do time (Product Owner, Art Director, Growth, Social, Mobile, Frontend, Backend) |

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
