# GLEAM map site

GLEAM is a research prototype that scores how news portrays the environmental, social and governance (ESG) conduct of 20 European and Japanese energy firms, and proposes five checks before a manager uses a score.

Live site: https://yonghongzhang-io.github.io/gleam-map/

## What is here

- `index.html`: the site (animated map, firm table, TotalEnergies case, method, limits, team).
- `gleam_data.json`: firm-level readings and article-level scores from the GLEAM release of 16 July 2026 (news) and 22 July 2026 (annual-report excerpts). Article entries hold the outlet, language, link and scores only, not article text.
- `world-50m.json`: country outlines from [world-atlas](https://github.com/topojson/world-atlas) 2.0.2 (Natural Earth 1:50m), licence in `LICENSE-world-atlas.txt`.

## Notes

- Scores describe how the sampled texts portray a firm. They do not measure ESG performance or stakeholder opinion.
- The TotalEnergies sensitivity figures are provisional until a co-author signs off the attribution and grouping decisions.
- News index: GDELT Project.

Yonghong Zhang, Isabel María Parra Oller and Ricardo Correia, Universidad Autónoma de Madrid.
