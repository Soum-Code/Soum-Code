<a href="https://soum-code.github.io/">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/banner-still.jpg">
    <img src="assets/banner.webp" width="100%" alt="P. Somnath Reddy. I build LLM agent systems, then check where they fail. A 3D scene of glowing particles between concrete pillars.">
  </picture>
</a>

I'm an M.Tech student in AI and Data Science at KIIT University (with LTIMindtree, class of 2027). I also work full-time at Saviom Software, maintaining a C#/.NET product. I'm looking for AI, ML and LLM engineering roles.

**[Portfolio](https://soum-code.github.io/)** · **[CV](https://soum-code.github.io/Somnath-Reddy-CV.pdf)** · **[LinkedIn](https://www.linkedin.com/in/somnath-reddy-ai)** · **[soumc9de.ai@gmail.com](mailto:soumc9de.ai@gmail.com)**

## Projects

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/Soum-Code/agentpulse"><img src="assets/card-agentpulse.jpg" width="100%" alt="AgentPulse"></a>
      <p>An SDK that scores every step of a multi-agent LLM system for grounding risk, with two small local models and no LLM judge.</p>
      <p><b>0.005 ms</b> added per call. F1 <b>0.93 to 0.95</b> on 47 held-out cases.</p>
      <p><a href="https://agentpulse.centralindia.cloudapp.azure.com">Live demo</a> · <a href="https://github.com/Soum-Code/agentpulse">Code</a></p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/Soum-Code/agenttrace"><img src="assets/card-agenttrace.jpg" width="100%" alt="AgentTrace"></a>
      <p>Finds the step where an LLM agent's run goes wrong. M.Tech research with a team of three; I lead the research and the architecture.</p>
      <p>One simple tool-claim check beat all four first-layer checks combined: <b>0.90 vs 0.68</b> step recall. Both still raise too many false alarms (precision 0.37 and 0.29).</p>
      <p><a href="https://github.com/Soum-Code/agenttrace">Code</a></p>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/Soum-Code/CAR"><img src="assets/card-car.jpg" width="100%" alt="CAR"></a>
      <p>A study of what step-level verification misses, over 93,129 reasoning steps from 25,971 GSM8K solutions.</p>
      <p><b>78.5%</b> of wrong steps with a sum in them get the sum right. The mistake came earlier.</p>
      <p><a href="https://github.com/Soum-Code/CAR">Code and findings</a></p>
    </td>
  </tr>
</table>

In each picture, the red part is the one that failed.

**Also here:**

- [Halfway](https://github.com/Soum-Code/halfway), which kills an MCP server in the middle of a tool call, retries, and checks the data. **16 of 68** tools tested on 30 servers lost data, got stuck, or broke their promise that a retry is safe
- [Semantic search](https://github.com/Soum-Code/semantic-search-engine), which finds Amazon reviews by meaning across 50,000 of them, with FAISS and a re-ranker ([live demo](https://huggingface.co/spaces/Soum25/semantic-search-engine))
- [RLMs](https://github.com/Soum-Code/RLMs), on what happens when an LLM keeps refining its own answer
- [Fine_Tuning](https://github.com/Soum-Code/Fine_Tuning), a LoRA pipeline that trains small models on step-by-step reasoning
- [Multi-Modal-Convergence-Detection](https://github.com/Soum-Code/Multi-Modal-Convergence-Detection), a prototype that checks if refining an answer and its image caption still helps

## What I work with

- **LLM systems:** LangGraph, RAG, evaluation, hallucination detection
- **Models:** PyTorch, Transformers, PEFT, QLoRA, Sentence-Transformers, DeBERTa-NLI
- **Services:** Python, FastAPI, Docker, Azure, SQLite, React
- **At work:** C#, .NET
