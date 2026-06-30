# faro-keepwarm

Mantiene despierto el servidor gratuito de **El Faro** en Render.

Una GitHub Action ([`.github/workflows/keep-warm.yml`](.github/workflows/keep-warm.yml))
llama a `https://faro-nzb8.onrender.com/healthz` cada 10 minutos para que el servicio no
se duerma por inactividad (y así no haya espera de ~30 s al entrar a jugar).

Este repo es público a propósito: así los minutos de GitHub Actions son ilimitados. **No
contiene nada del juego** — solo este ping. El juego vive en otro repo privado.

Para pausarlo: en la pestaña **Actions** → workflow *keep-warm* → *Disable workflow*.
