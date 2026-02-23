# SOURCE VERIFICATION PROGRAM — MASTER PROJECT FILE
# Version: Claude V2 Final
# ============================================================

## PROJECT OVERVIEW
Two parallel products being built simultaneously:
1. NYT Example — a worked, specific case (Mali jihadist attack, Nov 2 2019)
2. Generalized Script — reusable program that mirrors every step taken on the NYT example

## STEPS COMPLETED
- Step I: Source Genealogy — source diagram + source stats box

## RULES
- Output only what is instructed — no extra additions
- Suggestions in chat only, never in the code
- Left to right flow: underlying sources → intermediary sources → source reviewed
- White background, black text
- Straight lines only (polyline elbows: horizontal → vertical → horizontal)
- All arrows meet intermediary left edge at evenly spaced y points
- Do not use the terms "primary" and "secondary" sources
- Platform/access labels appear on the arrow lines
- No arrow if access is unspecified — flag with "⚑ access unspecified"

## COLOR CODING SYSTEM
- Government sources: BLUE (#1a5fa8, fill #e8f0fb)
- Militant sources: RED (#c0392b, fill #fbeaea)
- Unverified/unnamed: YELLOW (#b8980a, fill #fdfbe8)
- News Agency (intermediary): GREEN (#1e7e34, fill #eafaf1)
- Source Reviewed: GRAY (#888, fill #f5f5f5)

## LEGEND ORDER
Government · Militant · Unverified · News Agency
(Source Reviewed not included in legend)

## STATS BOX: SOURCE STATS
- Source Count: # underlying sources, # intermediary sources
- Traceability: traceable sources as fraction and %
  - ↳ Public statements made online: fraction and % of traceable sources only

---

## CLAUDE V2 FINAL SCRIPT (HTML/SVG)

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Validation Protocol</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=IBM+Plex+Mono:wght@400;500&display=swap');

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: #ffffff;
    color: #111;
    font-family: 'IBM Plex Mono', monospace;
    padding: 16px 12px;
  }

  h1 {
    font-family: 'Playfair Display', serif;
    font-size: 1.3rem;
    color: #111;
    text-align: center;
    margin-bottom: 2px;
  }

  h2 {
    font-family: 'Playfair Display', serif;
    font-size: 0.95rem;
    color: #111;
    text-align: center;
    margin-bottom: 12px;
    font-weight: 400;
  }

  .diagram { width: 100%; margin: 0 auto; }
  .diagram svg { width: 100%; height: auto; display: block; }

  .legend {
    margin: 10px auto 0;
    display: flex;
    gap: 14px;
    flex-wrap: wrap;
    justify-content: center;
  }

  .legend-item {
    display: flex;
    align-items: center;
    gap: 5px;
    font-size: 0.58rem;
    color: #333;
    letter-spacing: 0.04em;
  }

  .legend-swatch { width: 9px; height: 9px; border-radius: 2px; }
</style>
</head>
<body>

<h1>Validation Protocol</h1>
<h2>I. Source Genealogy</h2>

<div class="diagram">
<svg viewBox="0 0 960 520" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid meet">
  <defs>
    <marker id="arr-blue" markerWidth="7" markerHeight="7" refX="5" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#1a5fa8"/>
    </marker>
    <marker id="arr-red" markerWidth="7" markerHeight="7" refX="5" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#c0392b"/>
    </marker>
    <marker id="arr-green" markerWidth="7" markerHeight="7" refX="5" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#1e7e34"/>
    </marker>
  </defs>

  <!-- COLUMN LABELS -->
  <text x="115" y="18" fill="#111" font-family="IBM Plex Mono" font-size="11" font-weight="700" text-anchor="middle" letter-spacing="2">UNDERLYING SOURCES</text>
  <text x="495" y="18" fill="#111" font-family="IBM Plex Mono" font-size="11" font-weight="700" text-anchor="middle" letter-spacing="2">INTERMEDIARY SOURCES</text>
  <text x="820" y="18" fill="#111" font-family="IBM Plex Mono" font-size="11" font-weight="700" text-anchor="middle" letter-spacing="2">SOURCE REVIEWED</text>

  <!-- Malian Government — BLUE -->
  <rect x="10" y="28" width="210" height="100" fill="#e8f0fb" stroke="#1a5fa8" stroke-width="1.5" rx="3"/>
  <text x="115" y="46" fill="#1a5fa8" font-family="Playfair Display, serif" font-size="11" font-weight="700" text-anchor="middle">Malian Government</text>
  <text x="115" y="60" fill="#1a3a6b" font-family="IBM Plex Mono" font-size="8" text-anchor="middle">Yaya Sangare</text>
  <text x="115" y="72" fill="#1a3a6b" font-family="IBM Plex Mono" font-size="8" text-anchor="middle">Government Spokesman</text>
  <text x="115" y="86" fill="#1a3a6b" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">"54 bodies including one civilian"</text>
  <text x="115" y="98" fill="#1a3a6b" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">"Considerable material damage"</text>
  <text x="115" y="110" fill="#1a3a6b" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">"The situation is under control"</text>
  <text x="115" y="122" fill="#1a3a6b" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">10 survivors</text>

  <!-- Malian Army — BLUE -->
  <rect x="10" y="148" width="210" height="60" fill="#e8f0fb" stroke="#1a5fa8" stroke-width="1.5" rx="3"/>
  <text x="115" y="166" fill="#1a5fa8" font-family="Playfair Display, serif" font-size="11" font-weight="700" text-anchor="middle">Malian Army</text>
  <text x="115" y="182" fill="#1a3a6b" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">"terrorist attack"</text>

  <!-- Islamic State / Amaq — RED -->
  <rect x="10" y="228" width="210" height="78" fill="#fbeaea" stroke="#c0392b" stroke-width="1.5" rx="3"/>
  <text x="115" y="246" fill="#c0392b" font-family="Playfair Display, serif" font-size="11" font-weight="700" text-anchor="middle">Islamic State / Amaq</text>
  <text x="115" y="260" fill="#7b1a1a" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">Claimed responsibility for assault</text>
  <text x="115" y="272" fill="#7b1a1a" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">on army post in Indelimane,</text>
  <text x="115" y="284" fill="#7b1a1a" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">Menaka region</text>

  <!-- Unnamed Relatives — YELLOW, no arrow -->
  <rect x="10" y="326" width="210" height="95" fill="#fdfbe8" stroke="#b8980a" stroke-width="1.5" rx="3"/>
  <text x="115" y="344" fill="#7a6200" font-family="Playfair Display, serif" font-size="11" font-weight="700" text-anchor="middle">Unnamed Relatives</text>
  <text x="115" y="358" fill="#7a6200" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">Soldiers have not been</text>
  <text x="115" y="370" fill="#7a6200" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">adequately protected on</text>
  <text x="115" y="382" fill="#7a6200" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">the ground</text>
  <text x="115" y="408" fill="#b8980a" font-family="IBM Plex Mono" font-size="7" text-anchor="middle">⚑ access unspecified</text>

  <!-- REUTERS — GREEN (intermediary) -->
  <rect x="400" y="183" width="190" height="84" fill="#eafaf1" stroke="#1e7e34" stroke-width="1.5" rx="3"/>
  <text x="495" y="200" fill="#1e7e34" font-family="Playfair Display, serif" font-size="13" font-weight="700" text-anchor="middle">Reuters</text>
  <text x="495" y="212" fill="#145226" font-family="IBM Plex Mono" font-size="7" text-anchor="middle">News Agency / News Wire</text>
  <text x="495" y="226" fill="#145226" font-family="IBM Plex Mono" font-size="7" text-anchor="middle">At least 53 soldiers and one civilian</text>
  <text x="495" y="237" fill="#145226" font-family="IBM Plex Mono" font-size="7" text-anchor="middle">killed in a jihadist attack on a</text>
  <text x="495" y="248" fill="#145226" font-family="IBM Plex Mono" font-size="7" text-anchor="middle">military post in northern Mali</text>

  <!-- NYT — GRAY (source reviewed) -->
  <rect x="710" y="190" width="230" height="70" fill="#f5f5f5" stroke="#888" stroke-width="1.5" rx="3"/>
  <text x="825" y="208" fill="#333" font-family="Playfair Display, serif" font-size="13" font-weight="700" text-anchor="middle">The New York Times</text>
  <text x="825" y="222" fill="#555" font-family="IBM Plex Mono" font-size="7" text-anchor="middle">Mali Says 54 Are Killed in Jihadist</text>
  <text x="825" y="233" fill="#555" font-family="IBM Plex Mono" font-size="7" text-anchor="middle">Attack on Army; ISIS Claims</text>
  <text x="825" y="244" fill="#555" font-family="IBM Plex Mono" font-size="7" text-anchor="middle">Responsibility</text>

  <!-- ARROWS: Underlying Sources → Reuters -->
  <polyline points="220,78 320,78 320,210 400,210" fill="none" stroke="#1a5fa8" stroke-width="1.3" marker-end="url(#arr-blue)"/>
  <text x="265" y="72" fill="#1a5fa8" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">Twitter</text>

  <polyline points="220,178 320,178 320,220 400,220" fill="none" stroke="#1a5fa8" stroke-width="1.3" marker-end="url(#arr-blue)"/>
  <text x="265" y="172" fill="#1a5fa8" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">Twitter</text>

  <polyline points="220,267 320,267 320,230 400,230" fill="none" stroke="#c0392b" stroke-width="1.3" marker-end="url(#arr-red)"/>
  <text x="265" y="261" fill="#c0392b" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">Amaq</text>

  <!-- ARROW: Reuters → NYT -->
  <line x1="590" y1="225" x2="708" y2="225" stroke="#111" stroke-width="1.8" marker-end="url(#arr-green)"/>
  <text x="649" y="219" fill="#111" font-family="IBM Plex Mono" font-size="7.5" text-anchor="middle">reprint</text>

</svg>
</div>

<div class="legend">
  <div class="legend-item"><div class="legend-swatch" style="background:#e8f0fb; border: 2px solid #1a5fa8;"></div> Government</div>
  <div class="legend-item"><div class="legend-swatch" style="background:#fbeaea; border: 2px solid #c0392b;"></div> Militant</div>
  <div class="legend-item"><div class="legend-swatch" style="background:#fdfbe8; border: 2px solid #b8980a;"></div> Unverified</div>
  <div class="legend-item"><div class="legend-swatch" style="background:#eafaf1; border: 2px solid #1e7e34;"></div> News Agency</div>
</div>

<div style="max-width:960px; margin:20px auto 0; border:1px solid #ddd; padding:16px 20px; font-family:'IBM Plex Mono',monospace; font-size:0.72rem; color:#333;">
  <div style="font-weight:700; font-size:0.8rem; color:#111; margin-bottom:12px; border-bottom:1px solid #ddd; padding-bottom:6px;">SOURCE STATS</div>
  <div style="display:flex; gap:40px; flex-wrap:wrap;">
    <div>
      <div style="font-weight:700; font-size:0.75rem; color:#111; margin-bottom:6px;">SOURCE COUNT</div>
      <div>Underlying Sources: <strong>4</strong></div>
      <div>Intermediary Sources: <strong>1</strong></div>
    </div>
    <div>
      <div style="font-weight:700; font-size:0.75rem; color:#111; margin-bottom:6px;">TRACEABILITY</div>
      <div>Traceable Sources: <strong>3/4 · 75%</strong></div>
      <div style="margin-left:16px; margin-top:4px; color:#555;">↳ Public statements made online: <strong>3/3 · 100%</strong></div>
    </div>
  </div>
</div>

</body>
</html>
