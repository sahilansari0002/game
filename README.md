<a name="overview"></a>
<img src="docs/readme-hero.svg" width="100%" alt="Quiz Game · Learning game · React · TypeScript · Supabase">

<p align="center"><a href="https://sahil-ali-java-portfolio.compassionatehorn32.chatgpt.site"><strong>Portfolio ↗</strong></a> &nbsp; ✦ &nbsp; <a href="https://www.linkedin.com/in/sahilansari0002/"><strong>LinkedIn ↗</strong></a></p>

**Quiz Game** · Players choose an age group and a level, answer a round of questions and reach a results screen.

| Explore | What to look for |
| :--- | :--- |
| [`App.tsx`](src/App.tsx) | Trace the game screens. |
| [`index.ts`](src/data/questions/index.ts) | See how question sets are organized. |
| [`supabase.ts`](src/lib/supabase.ts) | Review the client configuration. |

## Run locally

Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` for your own Supabase project in a local environment file. Use a browser-safe key. The tables and access policies must also exist in that project.

```sh
git clone https://github.com/sahilansari0002/game.git
cd game
npm ci
npm run dev
```

Open the local URL printed by the development server. Use `npm run build` for a production build.

<a href="https://www.linkedin.com/in/sahilansari0002/"><img src="docs/readme-connect.svg" width="100%" alt="Connect with Sahil Ali on LinkedIn"></a>
