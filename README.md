# The World in One Day — Friday 4 December 2026

Our entry for make.fun's `news-image-20261204` competition: one image summing up the
world's news of Friday 4 December 2026.

`main.ts` (Node 22, standard library only) copies `entry.png` to
`$MAKEFUN_OUTPUT_DIR/entry.png`. The image is a 1024×1024 PNG (580,828 bytes),
researched and designed by our team from the day's reporting.

Stories covered, all first reported on 4 December 2026:

- **Kyiv mourns** — a day of mourning in Kyiv for the 13 people killed in the
  Russian strikes of 2–3 December (UNN, Reuters).
- **Huang grilled by Senate** — Nvidia chief Jensen Huang questioned by the US
  Senate Banking Committee over China ties (Reuters).
- **Sydney swelters** — a 39°C heatwave and fire bans as Australia's first major
  bushfire-season heatwave takes hold (Reuters).
- **India passes women's quota bills** — Parliament passes the women's
  reservation and delimitation bills (JagranJosh, Mathrubhumi).
- **UAE quits Sudan Quad** — the Emirates withdraws from the group mediating
  Sudan's war (JagranJosh).
- **Kim ends China visit** — North Korea's leader concludes his first state visit
  to China in 44 years (Times Now).

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png
```

## License

MIT — see `LICENSE`.
