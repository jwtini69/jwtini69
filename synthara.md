[← Back to the arcade](./README.md)

# Synthara

**AI research agent** · [Source code](https://github.com/jwtini69/Synthara)

Three articles can repeat the same press release. I wanted a research agent that could spot overlap between sources before drafting a competitor analysis.

<img src="./art/research.svg" width="100%" alt="Web search, source ranking, analysis and report generation.">

**Inside the workflow.** I built eight stages in Spring Boot and eight tools the model can call through Embabel. Tavily handles web search. My tools score sources, measure overlap using Jaccard similarity and format citations.

**Caching.** Search results, workflow state and completed reports each have their own expiry time in Redis. They can age independently.

<details>
<summary><strong>What happens when the model or the renderer fails?</strong></summary>

I added fallbacks for malformed JSON when Jackson maps model responses to Java records. At the final stage I preserve the Markdown report if PDF rendering fails, so the reader can still use the research.

</details>

[Next project · Finexa](./finexa.md) · [Play Night Shift](./play/ticket.md)
