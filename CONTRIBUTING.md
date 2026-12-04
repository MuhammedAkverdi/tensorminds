# Katkı rehberi (insanlar ve AI ajanları için)

Bu dosyayı kendi AI ajanına (Claude Code, Codex, Gemini vb.) olduğu gibi ver.

## Kim nerede çalışır

| Kişi | GitHub | Dal |
|---|---|---|
| Apo | `Abdulsamet0` | `team/apo` |
| Eren | `kiraceren` | `team/eren` |

- **Yalnızca kendi dalında çalış.** Başkasının dalına push etme.
- `main` ve `int/*` kilitli: oraya doğrudan push, force-push ve silme reddedilir.
- İş `main`'e yalnızca Pull Request ile girer. PR'ı takım lideri birleştirir; sen birleştirme.

## İlk kurulum (bir kez)

1. GitHub'dan gelen collaborator davetini kabul et (e-posta veya https://github.com/MuhammedAkverdi/tensorminds/invitations).
2. GitHub'a giriş yap (tavsiye: `gh auth login` → GitHub.com → HTTPS → tarayıcı ile).
3. Klonla ve kendi dalına geç:

```bash
git clone https://github.com/MuhammedAkverdi/tensorminds.git
cd tensorminds
git switch team/apo      # Eren için: git switch team/eren
```

## Günlük akış

```bash
git switch team/<isim>
git pull                       # kendi dalındaki son hal
# ... çalış ...
git add <dosyalar>
git commit -m "kısa açıklama"
git push                       # yalnızca origin team/<isim>'e gider
```

`main`'deki yenilikleri almak için (lider haber verince):

```bash
git fetch origin
git merge origin/main          # çakışma olursa kendi dalında çöz, sonra push
```

## İş bitince

```bash
gh pr create --base main --head team/<isim> --title "<ne yaptın>" --body "<özet, nasıl test edilir>"
```

veya GitHub'da "Compare & pull request" düğmesi. Birleştirmeyi lider yapar.

## AI ajanı için kurallar

- Yalnızca `team/<isim>` dalına commit ve push et. `main`'e veya başka bir dala asla push etme.
- `git push --force`, `git reset --hard origin/...`, dal silme yasak.
- `.env`, API anahtarı, token, şifre commit etme. Örnek değerler `.env.example` dosyasına.
- `node_modules/`, `.venv/`, `dist/` gibi klasörleri commit etme (`.gitignore` hazır).
- Push reddedilirse (`protected branch` / `rejected`) zorlamaya çalışma; doğru dalda olduğunu `git branch --show-current` ile kontrol et.
- Testleri tek seferlik çalışan komutla koş (watch modu değil).
- `AGENTS.md` kurallarına uy.
