# Where Does Your Robot Stand?

A robotics investment readiness tool, built as an open collaboration between [FORWARD.one](https://forward.one) and [HTGF (High-Tech Gründerfonds)](https://htgf.de) to help back the best robot companies in Europe.

Live at **[wheredoesyourrobotstand.com](https://wheredoesyourrobotstand.com)**.

## What it does

The tool places a robotics startup on a two-axis matrix:

- **Startup Readiness** captures everything on the company's side of the equation: the team, the technology, the defensibility, and the early commercial signals.
- **Market Attractiveness** captures the external conditions: timing, the size and shape of the opportunity, and whether the economics make sense.

It scores a company across 11 weighted criteria, each rated 1 to 5, and works for both founders running a self-assessment and investors sizing up a deal.

There are three ways in:

1. **Founder self-assessment**, walking through the criteria one by one.
2. **Investor assessment**, the same framework from the other side of the table.
3. **AI pitchdeck analysis**, where you upload a deck and a language model produces a first-pass score that pre-fills the sliders for you to review and adjust.

Criteria are unset by default. A partial assessment surfaces an honest "one dimension still unclear" verdict rather than forcing a company into a quadrant it has not earned.

## How it is built

The entire app is a single, self-contained `index.html` file. There is no build step, no framework, and no server-side code. It is plain HTML, CSS, and vanilla JavaScript, with [Chart.js](https://www.chartjs.org/) loaded from a CDN for the matrix visualization and Roboto / Roboto Mono / Instrument Serif from Google Fonts. The FORWARD.one and HTGF logos are inlined as base64, so the file has no local asset dependencies.

To run it, open `index.html` in a browser. To deploy it, drop the file onto any static host.

## The AI pitchdeck flow

The AI analysis path calls a language model provider directly from the browser. Supported providers are **Anthropic**, **OpenAI**, and **Mistral**.

There is no backend and no shared key. The user pastes in their own API key, which lives only in the browser for the duration of the session and is sent only to the provider they selected. Nothing is stored or proxied. The model is asked to return a structured `SCORES_JSON` block, which the app parses to pre-fill the editable sliders.

A note on the TRL criterion: Technology Readiness Level is a 1 to 9 scale, mapped onto the tool's 1 to 5 bar (1 = TRL 1-2, 2 = TRL 3-4, 3 = TRL 5-6, 4 = TRL 7-8, 5 = TRL 9). The mapping is shown in the UI and kept consistent in the AI prompt.

## Privacy

The tool runs entirely client-side. Assessment inputs and any uploaded deck stay in the browser. When the AI flow is used, the deck contents and the user's API key are sent to the chosen provider and to no one else.

## Deploying

The project is currently hosted on [Netlify](https://www.netlify.com/) via a static file drop, with DNS on [Cloudflare](https://www.cloudflare.com/) (DNS-only, SSL set to Full). Any equivalent static host works. To deploy a new version, replace `index.html`.

## Contributing

This is an open collaboration. Issues and pull requests are welcome. For anything else:

- FORWARD.one: `robot@forward.one`
- HTGF: `industrial-tech@htgf.de`

## License

Released under the MIT License. See [LICENSE](LICENSE).
