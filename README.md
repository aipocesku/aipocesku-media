# aipocesku-media

Videa @aipocesku připravená k vydání. Repozitář je veřejný, aby si Instagram/TikTok API mohly video stáhnout z veřejné URL
(např. `https://cdn.jsdelivr.net/gh/aipocesku/aipocesku-media@main/media/<datum>/<nazev>.mp4`).

- Struktura: `media/<datum>/<poradi>-<nazev>.mp4`
- Po vydání se video odsud maže (repozitář drží jen zásobu k vydání).
- Zdroj: pipeline v projektu „AI po česku“ (jarvis/pipeline), zvuk AAC 48 kHz stereo, −14 LUFS.

## Pravidla z kontroly kvality 20.12
- Seznam delší než ~3 položky / ~5 s s Čipem samotným rozbij uprostřed reakcí Kuby nebo Mámy (lab:false řádek nebo cutaway). Dlouhý úsek bez postav ztrácí diváky.
- Nadpis telefonu (cutaway "app") i titulky položek seznamu se automaticky zmenší, aby se vešly; přesto drž "app" do ~25 znaků.
