# Self-host web fonts and audit third-party browser requests

Researched 2026-12-01.

## Strengths and best use

Self-hosting a font removes the browser's request to that font provider. The same network audit can identify analytics, embeds, and other dependencies that receive requests during a page visit.

## What the court documents say

On January 20, 2022, the Munich Regional Court I ordered the operator in case 3 O 17493/20 to stop the IP disclosure at issue and awarded €100 in damages. The order mentions up to €250,000 as a coercive penalty for disobeying the injunction. GDPR administrative fines fall under Article 83. In separate case C-654/25, InfoCuria lists a November 5, 2026 Advocate General's opinion and marks the case pending as checked December 1. [Munich ruling](https://www.gesetze-bayern.de/Content/Document/Y-300-Z-GRURRS-B-2022-N-612) - [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj) - [InfoCuria docket](https://infocuria.curia.europa.eu/tabs/redirect/juris/liste.jsf?language=en&num=C-654%2F25) - [Advocate General's opinion](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A62025CC0654)

## Replace and verify

Copy a licensed WOFF2 file and its license into your project. Declare the weights the file contains, then remove the external font stylesheet, imports, and preconnect hints. In Next.js, `next/font/local` serves developer-supplied font files. Confirm the deployed network behavior as well as the code. [Google Fonts repository](https://github.com/google/fonts) - [CSS font declaration](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@font-face) - [Next.js font reference](https://nextjs.org/docs/app/api-reference/components/font)

```css
@font-face {
  font-family: "Site Sans";
  src: url("/fonts/site-sans-regular.woff2") format("woff2");
  font-style: normal;
  font-weight: 400;
  font-display: swap;
}
body { font-family: "Site Sans", system-ui, sans-serif; }
```

## Project idea

In a fresh browser session, capture Network requests on several deployed routes before and after the change. Disable the cache, confirm no request reaches `fonts.googleapis.com` or `fonts.gstatic.com`, and check the same-origin file, computed font, and fallback. Repeat with relevant consent states and list remaining third-party hosts with their initiator and purpose. [Chrome Network reference](https://developer.chrome.com/docs/devtools/network/reference)

## Reusable prompt

```text
Audit browser requests on these site routes. Replace remote font dependencies with licensed same-origin files. Compare font requests and computed styles before and after, then list the remaining third-party requests and their initiators.
```


## Original sources
- https://www.instagram.com/reel/DfgU9aIRhNo/