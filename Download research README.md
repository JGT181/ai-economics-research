# AI Economics Research Lab

Independent research by Jamie Turner. Repository proposed: `JGT181/ai-economics-research`.

## Website

`index.html` is a standalone interactive dashboard designed for GitHub Pages. It uses embedded CSS and JavaScript and requires no build tooling or external packages.

## What is measured

- Windows 11, NVIDIA RTX 2060 SUPER 8 GB, 64 GB system RAM, local Ollama models.
- Overnight synthetic HLS benchmark: 2,688 jobs; 2,240 provisional automated passes; 7,514,304 combined input/output tokens.
- A short Llama 3.2 3B test observed approximately 116.6 output tokens/second.
- A generated multi-section software artifact failed practical acceptance despite preliminary structural plausibility.

These are lab observations, not evidence of clinical accuracy or production readiness.

## What is modeled

- One illustrative 100,000-employee enterprise.
- 10 requests per employee per day, 20 workdays/month, 3,000 input + 4,000 output tokens per request.
- Illustrative premium and rightsized cloud cost proxies: $92 and $46 per 1,000 requests.
- Illustrative local operating cost: $50,000/month; successful offload sensitivity: 20%, 40%, 60%.
- All requests routed to a cheaper model or local endpoint are assumed accepted in the scenario. This has **not** been validated.
- Fleet capacity is a theoretical ceiling, not an observed 100,000-device deployment.

## Financial calculation

- Requests/month = 100,000 × requests/day × 20.
- Premium = requests × $0.092.
- Rightsized = requests × $0.046.
- Hybrid = rightsized × (1 − accepted offload fraction) + local operating costs.
- Total modeled recovery = premium − hybrid. Rightsizing and local recovery are sequential and not double-counted.

## Review and publication

This package is **not yet approved for public publication**. Verify vendor capabilities, model pricing, evidence, citations, disclosures and all files before enabling GitHub Pages. Do not commit raw benchmark logs, credentials, proprietary material or private learning records.

## Disclosure

This is independent personal research using personally owned hardware. Microsoft 365 Copilot Premium assisted with experimental design, scripting, troubleshooting and analysis. Findings and conclusions are the researcher's own, not Microsoft's official positions or product claims.

## Attribution

Prior work includes FrugalGPT and RouteLLM. Product capability documentation is linked within the dashboard. Editorial vendor marks are provisional and not independently benchmarked.
