# TrustShield AI

Paste a suspicious link, message or email and find out whether it looks safe, and why.

## How a scan works

1. A **rule engine** checks for known warning signs: lookalike characters, IP addresses used as domains, unusual ports, link shorteners, too many subdomains and phishing keywords.
2. An **AI model** through OpenRouter explains the result in plain language and suggests what to do next.
3. You get a verdict of *safe*, *suspicious* or *dangerous* with a score and the reasons behind it.

You can also turn the AI step off and scan with the rules alone.

## Also included

- Scan history with saved results
- A learning section with content and quizzes about online scams
- A daily scan limit per user
- An admin area for users, scans and learning content

## Stack

Next.js 16, React 19, TypeScript, Supabase, OpenRouter, Zod, Zustand, Recharts, GSAP, Tailwind CSS

## Run it locally

```bash
git clone https://github.com/Praashon/trustshield_ai.git
cd trustshield_ai
npm install
```

Create a Supabase project, run `supabase/schema.sql` in its SQL editor, then add a `.env.local` file:

```env
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
OPENROUTER_API_KEY=
```

```bash
npm run dev
```

## A note on results

TrustShield gives a second opinion, not a guarantee. If a message asks for money, passwords or codes, check with the sender another way.
