# WalletVision — Plateforme bancaire

Application bancaire Full Stack réalisée avec **Next.js**, **TypeScript** et **Tailwind CSS**. Elle permet de connecter ses comptes bancaires, de suivre son solde et ses transactions, et d'envoyer de l'argent entre comptes.

## Fonctionnalités

- Inscription et connexion avec rendu côté serveur (SSR) via **Appwrite**
- Connexion des comptes bancaires avec **Plaid Link**
- Tableau de bord : solde total animé, graphique en anneau (**Chart.js**), transactions récentes
- Page **Mes banques** avec les cartes de chaque compte
- **Historique des transactions** paginé et classé par catégorie
- **Virements** entre comptes via **Dwolla**
- Formulaires validés avec **React Hook Form** et **Zod**
- Suivi des erreurs avec **Sentry**
- Mode démo sans services externes (`NEXT_PUBLIC_USE_MOCK_AUTH=true`)

## Technologies

| Domaine | Outils |
| --- | --- |
| Frontend | Next.js (App Router), React, TypeScript |
| Interface | Tailwind CSS, Shadcn UI (Radix UI), lucide-react |
| Graphiques | Chart.js, react-chartjs-2, react-countup |
| Backend | Server Actions Next.js, Appwrite (node-appwrite) |
| Paiement | Plaid, Dwolla, Stripe |
| Monitoring | Sentry |

## Lancer le projet

Prérequis : Node.js 20 ou plus récent, et des comptes de test Appwrite, Plaid (sandbox) et Dwolla (sandbox).

```bash
npm install
npm run dev
```

L'application s'ouvre sur http://localhost:3000

### Variables d'environnement

Crée un fichier `.env.local` à la racine :

```env
# Appwrite
NEXT_PUBLIC_APPWRITE_ENDPOINT=
NEXT_PUBLIC_APPWRITE_PROJECT=
NEXT_APPWRITE_KEY=
APPWRITE_DATABASE_ID=
APPWRITE_USER_COLLECTION_ID=
APPWRITE_BANK_COLLECTION_ID=
APPWRITE_TRANSACTION_COLLECTION_ID=

# Plaid
PLAID_CLIENT_ID=
PLAID_SECRET=

# Dwolla
DWOLLA_KEY=
DWOLLA_SECRET=
DWOLLA_ENV=sandbox

# Stripe
STRIPE_SECRET_KEY=

# Mode démo sans services externes
NEXT_PUBLIC_USE_MOCK_AUTH=false
```

## Structure

```
app/
├── (auth)/sign-in, sign-up        Authentification
└── (root)/                        Espace connecté
    ├── page.tsx                   Tableau de bord
    ├── my-banks/
    ├── transaction-history/
    └── payment-transfer/
components/                        Cartes, tableaux, formulaires, graphiques, ui/ (Shadcn)
lib/
├── actions/                       Server Actions (user, bank, transaction, dwolla, stripe)
├── appwrite.ts, plaid.ts, stripe.ts
└── mock-auth.ts                   Mode démo
types/index.d.ts
```
