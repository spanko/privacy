# 10 to 100 — Legal

Public legal documents for **10 to 100**, hosted as a static site so we can give partners (WHOOP, Apple, etc.) a stable, durable URL for the privacy policy.

## Repo contents

| File | Purpose |
|---|---|
| `privacy.md` | Privacy Policy — drafted, needs the placeholder swaps below before going live |
| `terms.md` | Terms of Use — placeholder, to be drafted before launch |
| `index.md` | Landing page linking to the documents |
| `_config.yml` | Jekyll/GitHub Pages config |

## Pre-publication checklist

Before this is published at `tento100.com/privacy` (or wherever you anchor it), do a single find-and-replace pass across `privacy.md`, `index.md`, and `terms.md` for:

| Placeholder | Replace with |
|---|---|
| `[LEGAL_ENTITY]` | The legal name of the operating entity (e.g., `Ten to 100, Inc.` or `Palacio Health LLC`) |
| `[CONTACT_EMAIL]` | The privacy contact mailbox (suggest `privacy@tento100.com`) |
| `[POSTAL_ADDRESS]` | The legal entity's mailing address |
| `[EFFECTIVE_DATE]` | The date the policy goes live, in `Month D, YYYY` format |
| `[Email/transactional communications provider — TBD]` | Once selected (e.g., Postmark, SendGrid, Resend) |
| `[Crash and analytics provider — TBD]` | Once selected (e.g., Sentry, App Center) |

Then:

- [ ] Tai legal review and sign-off
- [ ] Confirm subprocessor list at `/legal/subprocessors` is built before pointing the policy at it (or remove the link)
- [ ] Confirm in-app **Settings → Account → Delete account** flow exists before claiming it in §10 (or update the wording)
- [ ] Add EU/UK Article 27 representative if/when EU users are in scope

## Deployment

Two options. Both serve the same files; pick based on where the rest of the marketing surface lives.

### Option A — Cloudflare Pages (recommended; you're already on CF)

1. Push this repo to GitHub.
2. In Cloudflare Pages, **Create project → Connect to Git → select this repo**.
3. Build command: `bundle exec jekyll build` (or leave blank to serve raw `.md` if you don't need Jekyll rendering — a static `index.html` route would also work).
4. Output directory: `_site` (Jekyll default).
5. Add a custom domain — `legal.tento100.com` is the cleanest split, or attach to `tento100.com/legal/*` later.

### Option B — GitHub Pages

1. Repo **Settings → Pages → Source: deploy from branch → `main` / root**.
2. Default URL: `https://<org>.github.io/legal/`.
3. Add a `CNAME` file pointing to your custom domain when ready.

For the WHOOP **dev** app registration today, even the default `<org>.github.io/legal/privacy/` URL is acceptable — WHOOP just needs a reachable HTTPS URL. Move to a vanity subdomain when convenient.

## Whose decision each section needs

| Section | Owner |
|---|---|
| Legal entity name, jurisdiction, contact address | Tai |
| Sub-processor selections (email, analytics, crash) | Adam |
| Retention windows (§8) | Joint — needs schedule before launch |
| Deletion flow described in §10 | Adam (must match implementation) |
| Tone, plain-language phrasing | Either; flag in PR review |

## Notes on what's deliberately *not* in this draft

- **No HIPAA-covered-entity claim.** We are not a covered entity at MVP. The policy says we apply HIPAA-equivalent technical safeguards as a baseline, which is honest and defensible.
- **No medical-advice claims.** Wellness framing only. §11 is explicit. Important for FDA SaMD posture and for App Store health-category review.
- **Conservative AI-processing disclosure.** §5 is detailed because health data going through an LLM is the single most likely thing to surprise a privacy-aware user. Better to over-disclose than under-disclose.
- **No advertising language.** We do not use advertising trackers and the policy says so. If that ever changes, the policy must be updated *before* the change ships.

## Updating

Open a PR. Tai reviews and approves. Update `[EFFECTIVE_DATE]` on merge. For material changes that affect user rights or how data is used, the in-app notification described in §12 must run before the change takes effect.
