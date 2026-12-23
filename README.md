<div align="right">
<sub><strong>RU</strong> &nbsp;/&nbsp; <a href="./README.en.md">EN</a></sub>
</div>
​<picture>
<source media="(prefers-color-scheme: dark)" srcset="./header-dark.svg">
<source media="(prefers-color-scheme: light)" srcset="./header-light.svg">
<img alt="ML / LLM Engineer — Python, C++, Local Inference, AI Agents" src="./header-light.svg" width="100%">
</picture>
​<p>
<strong>Данила</strong> &nbsp;·&nbsp; Открыт к стажировкам и Junior ML / LLM-позициям (удалённо / СПб)


​<a href="t.me/g1tm4estr0"><kbd> Telegram </kbd></a>  
<a href="mailto:g1tm4estr0@gmail.com"><kbd> Почта </kbd></a>  
<a href="(https://m.vk.ru/id738302555)"><kbd> ВК </kbd></a>
</p>
​Проекты
​<table>
<tr>
<td width="50%" valign="top">
<strong>Jarvis</strong> &nbsp;<sub>Локальный AI-ассистент · <a href="https://github.com/g1tm4estr0/bonch-autocheck">Ссылка</a></sub>
<br/><br/>
<ul>
<li>Локальный инференс квантованных MoE и dense LLM (<code>llama.cpp</code>, Strata) на 11 ГБ VRAM с контекстом 64k–256k.</li>
<li>Мультипрофильный агент (<code>work</code> / <code>base</code> / <code>fast</code>), веб-поиск через MCP и локальный роутер команд.</li>
<li>Голосовой пайплайн: <code>GigaAM</code> (STT) + <code>Silero</code> / <code>Piper</code> (CPU TTS).</li>
</ul>
<kbd>Python</kbd> <kbd>llama.cpp</kbd> <kbd>MCP</kbd> <kbd>STT/TTS</kbd>
</td>
<td width="50%" valign="top">
<strong>Pulse</strong> &nbsp;<sub>Android &amp; iOS PWA · <a href="https://github.com/g1tm4estr0/bonch-autocheck">Код</a></sub>
<br/><br/>
<ul>
<li>Клиент для вуза: расписание, автоотметка посещаемости, дедлайны и сообщения.</li>
<li>Stateless batch-прокси на <strong>Cloudflare Workers</strong> с защитой от лимитов и резервным пулом.</li>
<li>Хранение сессий строго в локальном <code>IndexedDB</code>, сборка бандла через Python.</li>
</ul>
<kbd>JS</kbd> <kbd>Cloudflare Workers</kbd> <kbd>PWA</kbd> <kbd>Python</kbd>
</td>
</tr>
</table>
​<details>
<summary><sub>Архитектура Jarvis: как устроен быстрый контекст 64k–256k на 11 ГБ VRAM</sub></summary>


​KV-кэш: общий побайтовый префикс системного промпта для всех профилей; сброс диалога очищает только историю на клиенте без сброса кэша сервера.
​Роутинг без LLM: системные команды (громкость, окна, отмена) перехватываются детерминированным роутером до обращения к модели.
​Память по требованию: поиск по базе знаний через локальный SQLite FTS5 с русской морфологией вместо автоподстановки в контекст.
​</details>
​Стек и компетенции
