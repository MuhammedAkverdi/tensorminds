# AGENTS.md — TensorMinds

Bu depoda çalışan her insan ve AI ajanı için bağlayıcı kurallar:

1. `main` ve `int/*` dallarına doğrudan yazma yok; yalnızca PR.
2. Her katkıcı/ajan yalnızca kendisine atanan dal ve worktree içinde çalışır; başka bir worktree'ye dokunmaz.
3. Gizli bilgi (`.env`, anahtarlar) commit edilmez.
4. Testler tek seferlik çalışan komutlarla koşulur (watch modu yok).
