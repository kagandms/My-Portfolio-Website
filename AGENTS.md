# Agent Instructions — My Portfolio Website

## Environment & Dependencies
- Node.js 20 (`npm ci`, `package-lock.json`) + Python 3.12 (`python -m pip install -r requirements.txt`).
- Default / production branch: `главно`.

## Commands
| Task | Command |
|------|---------|
| Static site regression test | `npm test` |
| Syntax, security & JSON check | `npm run verify:syntax` |
| Full local CI check | `npm run verify` |
| Live site check | `npm run verify:live` |
| Full release verification | `npm run verify:release` |

## External References
| Need | File |
|------|------|
| Cloudflare Worker deploy guide | `CLOUDFLARE_DEPLOY.md` |
| Security policy | `SECURITY.md` |
| Growth & implementation docs | `docs/` |
| CI workflow | `.github/workflows/static-regression.yml` |

## Key Conventions & Invariants
- Static trilingual site (Turkish, English, Russian root `.html` files) served via Cloudflare Worker (`worker.js`, `wrangler.jsonc`) and Vercel (`vercel.json`).
- Keep security headers and CSP aligned across `vercel.json`, `worker.js`, and `patch_security.py`.
- Always run `npm run verify` before committing; CI enforces `npm run verify` on pushes and PRs.
- Keep localized page pairs (TR/EN/RU), `sitemap.xml`, `robots.txt`, and `CNAME` synchronized when adding or renaming routes.
- Do not commit secrets or unoptimized backup images.

## Ajan Devir, Branch ve Kota Protokolü (Seviye 2)

### Öncelik
- Bu repoda yerel `AGENTS.md` kuralları `~/.gemini/GEMINI.md`, `~/.claude/CLAUDE.md` ve `~/.codex/AGENTS.md` üzerindeki çakışan yetkilerden üstündür. Hiçbir ajan veya orkestratör varsayılan dala otomatik merge veya production deploy yapamaz; merge/deploy yalnızca repo sahibinin onayıyla yapılır.
- Otonom veya bulut `agent/` oturumlarında ajan, bu dosya gereği aktif `agent/<gorev>` dalına atomik commit ve hemen ardından `git push` atmaya açıkça yetkilidir.

### Branch ve yayın
- Varsayılan dal: **`главно`**. Bu dala doğrudan commit, push veya merge yok; dal adı değiştirilmez.
- `главно` dalı GitHub Pages (`kagansametdurmus.com.tr`) ile canlı yayına çıkar; `vercel.json` ve `wrangler.jsonc` (Cloudflare Worker) da mevcut. `главно`'ya giren her commit production'dır. `static-regression` workflow'u her dala push'ta çalışır (agent dalları dahil).
- Her iş `agent/<kisa-gorev-adi>` dalında yapılır; teslim Draft PR ile. Force-push yok.
- Her alt görev doğrulandıktan sonra ayrı, açıklayıcı bir commit ve hemen ardından `git push`.
- Oturum başında `git fetch --all --prune`; açık `agent/*` dallarını ve açık PR'ları kontrol et, kullanıcı başka dal demediyse en güncel aktif `agent/*` dalında devam et.

### Doğrulama (2026-12-10'da temiz klonda çalıştırıldı, geçti)
```bash
npm ci
npm test                # tools/verify-static-site.mjs
npm run verify:syntax   # node --check + py_compile + patch_security --check + jq
```
- `npm run verify:live` canlı siteye istek atar; otonom koşuda çalıştırma.

### Kota ve döngü korumaları
- Tek otonom koşuda en fazla **2 küçük alt görev**; kapsam dışı fikirleri yapma, PR açıklamasında öner.
- **3-Hata Devre Kesicisi:** Aynı build/test/doğrulama hatası üst üste 3 denemede çözülmezse dur; mevcut durumu aktif `agent/*` dalına (yoksa `wip/<gorev>`) commit + push et, hatayı ve denenen 3 yaklaşımı kullanıcıya (PR açıklaması veya son mesaj) raporlayıp oturumu bitir.
- **Kota / Limit Acil Devir ve Detaylı Commit (5 saatlik / 5 günlük / haftalık limitler):**
  - Ajanlar uygulamanın kalan abonelik kotasını kendi kendine okuyamaz; ani kesintide bağlam kaybını önlemek için her küçük alt görev sonrası açıklayıcı commit gövdesiyle (`Tamamlanan`, `Kalan tam adım (dosya/satır)`, `Denenip başarısız olanlar`, `Son doğrulama çıktısı`) commit atılıp anında `git push` yapılır.
  - Kullanıcı *"kota/limit azaldı, devir yap"* dediğinde veya sistem hız/bağlam limiti uyarısı verdiğinde yeni işe başlama; derhal dur, yarım kalan işi bozmadan `wip(<konu>): ...` ve yukarıdaki 4 başlığı içeren detaylı commit gövdesiyle aktif `agent/*` dalına commit + `git push` at ve aynı özeti açık Draft PR açıklamasına/yorumuna yazarak diğer uygulamadan kesintisiz devralınmasını sağla.

### Gizli veri ve silme
- `.env*`, API anahtarı, token, şifre, müşteri/kişisel veri asla commit edilmez, loglanmaz.
- Dosya, dal veya veri silmek repo sahibinin onayını gerektirir.
