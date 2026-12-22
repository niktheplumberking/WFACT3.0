# Common Mistakes

Read at session start. Each item was paid for in a real incident (see `PROGRESS.md` for evidence).

1. **Pushing `main` deploys the Cockpit to production.** Work on `huraira-work`; push `main` only when Huraira says so
   (Factory Completion Plan Part C). Local `main` can lag `origin/main`; check `git rev-parse main origin/main` first.
2. **Marking a step done on your own report.** Done means a separate check passed (test, SQL, CI run id, browser).
   Run `/step-close <id>`, then `node scripts/check-trackers.mjs` must print OK.
3. **Vercel Hobby has a 12-serverless-function ceiling** (Step 20). It caused a silent outage once. Do not add API routes
   to the Cockpit without checking the count.
4. **A Vercel git-deploy can build empty** when Root Directory / env vars are wrong. Deploys here come only from CI
   (`apps/cockpit/vercel.json` disables git deploys on `main`).
5. **Supabase `dispatch-job` Edge Function secrets are not in Doppler** (`GITHUB_DISPATCH_TOKEN`, `GITHUB_REPO`,
   `GITHUB_DISPATCH_REF`). If Cockpit jobs never start, check these first. Its CORS allowlist is hardcoded.
6. **Never print or commit a secret.** Names only. Secrets live in Doppler project `wfact-3-0-codebase`; the only GitHub
   secret is `DOPPLER_TOKEN`. `.env.example` is the shape, not the source.
7. **Agent 37 (the builder's provider) fails in three known ways:** HTTP 402 when credits run out, dropped connections
   (ECONNRESET; retried since `734ded5`), and token cost that is only an estimate (`price_basis 'estimated'`, $3/$15 per M token).
8. **Same-vendor review is not independent.** Since 2026-10-13 the screenshot reviewer and the evaluator are Anthropic and the
   builder is Agent 37, so they differ; OpenAI still returns 429 (no credits). Say which vendors ran in any cross-model report.
9. **Synthetic inputs must stay labelled.** `clients/summit-line-roofing`, `dreamsign-pilot`, `lanternworks-studio` and the two
   `example-*` clients are stand-ins, not real clients. Do not let them count toward Blueprint goal 1.
10. **Do not trust a doc over the code or the Blueprint.** Where docs disagree, `docs/HANDOFF.md` section 2 says which governs.
11. **Other sessions work in this checkout at the same time.** On 2026-10-01 one committed another agent's uncommitted
    `PROGRESS.md` edit (`03138d9`) and pushed `main`, deploying a commit nobody meant to ship (`eaea97b`). Stage named paths only,
    leave no shared-file edits uncommitted, and check `git reflog show origin/main` before and after committing.
