# Radar Ambiental BR — Pacote Pronto para GitHub Pages + Automação Diária

Este pacote contém tudo para hospedar o radar gratuitamente online e mantê-lo atualizado todo dia sem que os visitantes precisem de chave de API:

- `index.html` — o painel completo do Radar Ambiental BR (já carrega `./concursos.json` e `./status_fontes.json` automaticamente ao abrir).
- `concursos.json` — base inicial com os 22 concursos verificados.
- `atualizar_radar.py` — robô diário que combina:
  1. Scraping leve dos portais (Estratégia Ambiental + PCI Concursos);
  2. API pública do **Querido Diário** (Diários Oficiais municipais — gratuita e sem chave);
  3. **Gemini 2.5 Flash com Google Search** para estruturar novidades, fases 1–4 e cargos ocultos;
  4. **Health-check** em `status_fontes.json` + alerta opcional via Webhook (Telegram/Discord/ntfy.sh).
- `.github/workflows/atualizar_radar.yml` — agendamento diário gratuito no GitHub Actions (08h BRT).

## Como publicar em 5 minutos (100% grátis)
1. Crie um repositório público no GitHub e suba todos os arquivos desta pasta.
2. Em **Settings → Pages**, selecione a branch `main` (pasta `/root`) e salve — seu site ficará no ar em `https://SEU_USUARIO.github.io/NOME_DO_REPO/`.
3. Em **Settings → Secrets and variables → Actions**, adicione:
   - `GEMINI_API_KEY`: sua chave gratuita gerada em https://aistudio.google.com/apikey
   - `NOTIFY_WEBHOOK_URL` *(opcional)*: URL de um canal `ntfy.sh`, Discord ou Telegram para receber alertas no celular se alguma fonte quebrar ou sair edital novo.
4. Para receber e-mail automático do GitHub quando uma fonte falhar, mude `FAIL_ON_SOURCE_ERROR: "true"` no arquivo `.github/workflows/atualizar_radar.yml`.
