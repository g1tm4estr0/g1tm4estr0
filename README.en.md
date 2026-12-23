<div align="right">
<sub><a href="https://github.com/g1tm4estr0">RU</a> &nbsp;/&nbsp; <strong>EN</strong></sub>
</div>
​<picture>
<source media="(prefers-color-scheme: dark)" srcset="./header-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="./header-light.svg">
<img alt="ML / LLM Engineer — Python, C++, Local Inference, AI Agents" src="./header-light.svg" width="100%">
</picture>
​<p>
<strong>Danila</strong> &nbsp;·&nbsp; Open to ML / LLM Engineering internships &amp; Junior roles (Remote)


​<a href="t.me/g1tm4estr0"><kbd> Telegram </kbd></a>  
<a href="mailto:g1tm4estr0@gmail.com"><kbd> Email </kbd></a>  
</p>
​Projects
​<table>
<tr>
<td width="50%" valign="top">
<strong>Jarvis</strong> &nbsp;<sub>Local AI Assistant · <a href="[repo-or-demo-link]">Link</a></sub>
<br/><br/>
<ul>
<li>Local inference of quantized MoE &amp; dense LLMs (<code>llama.cpp</code>, Strata) on 11 GB VRAM with 64k–256k context.</li>
<li>Multi-profile agent (<code>work</code> / <code>base</code> / <code>fast</code>), MCP web search, and deterministic command router.</li>
<li>Voice pipeline: <code>GigaAM</code> (STT) + <code>Silero</code> / <code>Piper</code> (CPU TTS).</li>
</ul>
<kbd>Python</kbd> <kbd>llama.cpp</kbd> <kbd>MCP</kbd> <kbd>STT/TTS</kbd>
</td>
<td width="50%" valign="top">
<strong>Pulse</strong> &nbsp;<sub>Android &amp; iOS PWA · <a href="https://github.com/g1tm4estr0/bonch-autocheck">Code</a></sub>
<br/><br/>
<ul>
<li>University companion app for schedules, automated check-ins, deadlines, and messaging.</li>
<li>Stateless batched <strong>Cloudflare Workers</strong> proxy with rate-limit guards and failover pool.</li>
<li>Local-only <code>IndexedDB</code> session storage; single-file build pipeline in Python.</li>
</ul>
<kbd>JS</kbd> <kbd>Cloudflare Workers</kbd> <kbd>PWA</kbd> <kbd>Python</kbd>
</td>
</tr>
</table>
​<details>
<summary><sub>Jarvis architecture: keeping 64k–255k context fast on 11 GB VRAM</sub></summary>


​KV cache: byte-identical system prompt prefix across profiles; resetting a session clears only client history without wiping server cache.
​Zero-LLM fast path: desktop commands (audio, windows, abort) are intercepted by a deterministic router before hitting the model.
​On-demand memory: explicit local SQLite FTS5 retrieval with Russian stemming instead of blind prompt auto-injection.
​</details>
​Stack & Skills
