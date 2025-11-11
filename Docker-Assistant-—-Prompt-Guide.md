<h1 data-start="233" data-end="271">🐳 Docker Assistant — Prompt Guide</h1>
<p data-start="272" data-end="350"><em data-start="272" data-end="350">A complete reference on how to interact with the bot using natural language.</em></p>
<hr data-start="352" data-end="355">
<h2 data-start="357" data-end="371">🧭 Overview</h2>
<p data-start="373" data-end="614">You can <strong data-start="381" data-end="430">talk to the Docker Assistant in plain English</strong> — no complex syntax needed.<br data-start="458" data-end="461">
The bot understands intent (e.g., “start container webapp”), asks for clarification if required, and performs the requested Docker actions automatically.</p>
<hr data-start="616" data-end="619">
<h2 data-start="621" data-end="654">🧩 1. Show Containers &amp; Status</h2>
<h3 data-start="656" data-end="675">💬 What to Type</h3>
<pre class="overflow-visible!" data-start="676" data-end="789"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">show</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span> containers
list containers
</span><span><span class="hljs-keyword">show</span></span><span> </span><span><span class="hljs-keyword">running</span></span><span> containers
</span><span><span class="hljs-keyword">show</span></span><span> stopped containers
</span><span><span class="hljs-keyword">show</span></span><span> container health
</span></span></code></div></div></pre>
<h3 data-start="791" data-end="815">🤖 What the Bot Does</h3>
<ul data-start="816" data-end="967">
<li data-start="816" data-end="882">
<p data-start="818" data-end="882">Returns a table or list of containers (name, status, image, id).</p>
</li>
<li data-start="883" data-end="967">
<p data-start="885" data-end="967">For <code data-start="889" data-end="912">show container health</code>, displays 🟢 / 🟠 / 🔴 statuses with healthcheck info.</p>
</li>
</ul>
<h3 data-start="969" data-end="983">🧾 Example</h3>
<pre class="overflow-visible!" data-start="984" data-end="1132"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-attr">You:</span></span><span> </span><span><span class="hljs-string">show</span></span><span> </span><span><span class="hljs-string">stopped</span></span><span> </span><span><span class="hljs-string">containers</span></span><span>
</span><span><span class="hljs-attr">Bot:</span></span><span> </span><span><span class="hljs-string">🔴</span></span><span> </span><span><span class="hljs-string">Stopped</span></span><span> </span><span><span class="hljs-string">Containers</span></span><span>
 </span><span><span class="hljs-bullet">-</span></span><span> </span><span><span class="hljs-string">webapp</span></span><span> </span><span><span class="hljs-string">→</span></span><span> </span><span><span class="hljs-attr">Image:</span></span><span> </span><span><span class="hljs-string">nginx:latest,</span></span><span> </span><span><span class="hljs-attr">Exit Code:</span></span><span> </span><span><span class="hljs-number">0</span></span><span><span class="hljs-string">,</span></span><span> </span><span><span class="hljs-attr">Last stopped at:</span></span><span> </span><span><span class="hljs-number">2025-11-11T12:05:23Z</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1134" data-end="1137">
<h2 data-start="1139" data-end="1165">▶️ 2. Start a Container</h2>
<h3 data-start="1167" data-end="1186">💬 What to Type</h3>
<pre class="overflow-visible!" data-start="1187" data-end="1280"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">start</span></span><span> container &lt;</span><span><span class="hljs-type">name</span></span><span>&gt;
</span><span><span class="hljs-keyword">start</span></span><span> container
</span><span><span class="hljs-keyword">start</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span> stopped containers
</span><span><span class="hljs-keyword">start</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span> stopped
</span></span></code></div></div></pre>
<h3 data-start="1282" data-end="1327">💡 Follow-Up (if you omit container name)</h3>
<pre class="overflow-visible!" data-start="1328" data-end="1499"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Bot: </span><span><span class="hljs-keyword">Do</span></span><span> you want </span><span><span class="hljs-keyword">to</span></span><span> </span><span><span class="hljs-keyword">start</span></span><span> a specific container </span><span><span class="hljs-keyword">or</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span> stopped containers?
</span><span><span class="hljs-number">1</span></span><span>) Provide container </span><span><span class="hljs-type">name</span></span><span> (e.g., webapp)
</span><span><span class="hljs-number">2</span></span><span>) </span><span><span class="hljs-keyword">Or</span></span><span> </span><span><span class="hljs-keyword">type</span></span><span> </span><span><span class="hljs-string">'all'</span></span><span> </span><span><span class="hljs-keyword">to</span></span><span> </span><span><span class="hljs-keyword">start</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span> stopped containers
</span></span></code></div></div></pre>
<h3 data-start="1501" data-end="1525">🤖 What the Bot Does</h3>
<ul data-start="1526" data-end="1644">
<li data-start="1526" data-end="1565">
<p data-start="1528" data-end="1565">If paused → unpauses automatically.</p>
</li>
<li data-start="1566" data-end="1593">
<p data-start="1568" data-end="1593">If stopped → starts it.</p>
</li>
<li data-start="1594" data-end="1644">
<p data-start="1596" data-end="1644">If already running → reports as already running.</p>
</li>
</ul>
<h3 data-start="1646" data-end="1661">🧾 Examples</h3>
<pre class="overflow-visible!" data-start="1662" data-end="1784"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-symbol">You:</span></span><span> start container
</span><span><span class="hljs-symbol">Bot:</span></span><span> Provide a name </span><span><span class="hljs-built_in">or</span></span><span> type </span><span><span class="hljs-comment">'all'</span></span><span>
</span><span><span class="hljs-symbol">You:</span></span><span> webapp
</span><span><span class="hljs-symbol">Bot:</span></span><span> ✅ Container </span><span><span class="hljs-comment">'webapp' started successfully.</span></span><span>
</span></span></code></div></div></pre>
<pre class="overflow-visible!" data-start="1785" data-end="1852"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-section">You: start all stopped</span></span><span>
</span><span><span class="hljs-section">Bot: ✅ Started 3 stopped containers.</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1854" data-end="1857">
<h2 data-start="1859" data-end="1884">⏹️ 3. Stop a Container</h2>
<h3 data-start="1886" data-end="1905">💬 What to Type</h3>
<pre class="overflow-visible!" data-start="1906" data-end="1995"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>stop container &lt;name&gt;
stop container
stop all running containers
stop all running
</span></span></code></div></div></pre>
<h3 data-start="1997" data-end="2021">🤖 What the Bot Does</h3>
<p data-start="2022" data-end="2097">Stops the specified container(s). If already stopped, the bot notifies you.</p>
<h3 data-start="2099" data-end="2113">🧾 Example</h3>
<pre class="overflow-visible!" data-start="2114" data-end="2234"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-symbol">You:</span></span><span> </span><span><span class="hljs-keyword">stop</span></span><span> container
</span><span><span class="hljs-symbol">Bot:</span></span><span> Which container? (</span><span><span class="hljs-built_in">or</span></span><span> type </span><span><span class="hljs-comment">'all')</span></span><span>
</span><span><span class="hljs-symbol">You:</span></span><span> api
</span><span><span class="hljs-symbol">Bot:</span></span><span> 🛑 Container </span><span><span class="hljs-comment">'api' stopped successfully.</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2236" data-end="2239">
<h2 data-start="2241" data-end="2269">🔁 4. Restart a Container</h2>
<h3 data-start="2271" data-end="2290">💬 What to Type</h3>
<pre class="overflow-visible!" data-start="2291" data-end="2373"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">restart</span></span><span> container &lt;</span><span><span class="hljs-type">name</span></span><span>&gt;
</span><span><span class="hljs-keyword">restart</span></span><span> container
</span><span><span class="hljs-keyword">restart</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span>
</span><span><span class="hljs-keyword">restart</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span> running
</span></span></code></div></div></pre>
<h3 data-start="2375" data-end="2399">🤖 What the Bot Does</h3>
<ul data-start="2400" data-end="2474">
<li data-start="2400" data-end="2449">
<p data-start="2402" data-end="2449">Unpauses paused containers before restarting.</p>
</li>
<li data-start="2450" data-end="2474">
<p data-start="2452" data-end="2474">Confirms upon success.</p>
</li>
</ul>
<h3 data-start="2476" data-end="2490">🧾 Example</h3>
<pre class="overflow-visible!" data-start="2491" data-end="2579"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-symbol">You:</span></span><span> restart container webapp
</span><span><span class="hljs-symbol">Bot:</span></span><span> 🔁 Container </span><span><span class="hljs-comment">'webapp' restarted successfully.</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2581" data-end="2584">
<h2 data-start="2586" data-end="2621">⏸️ 5. Pause / Resume a Container</h2>
<h3 data-start="2623" data-end="2642">💬 What to Type</h3>
<pre class="overflow-visible!" data-start="2643" data-end="2722"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml">pause container <span class="hljs-tag">&lt;<span class="hljs-name">name</span></span></span></span><span>&gt;
resume container </span><span><span class="hljs-tag">&lt;<span class="hljs-name">name</span></span></span><span>&gt;
unpause container </span><span><span class="hljs-tag">&lt;<span class="hljs-name">name</span></span></span><span>&gt;
</span></span></code></div></div></pre>
<h3 data-start="2724" data-end="2748">🤖 What the Bot Does</h3>
<p data-start="2749" data-end="2813">Pauses (suspends) or resumes (unpauses) containers as requested.</p>
<h3 data-start="2815" data-end="2829">🧾 Example</h3>
<pre class="overflow-visible!" data-start="2830" data-end="2975"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-symbol">You:</span></span><span> pause container db
</span><span><span class="hljs-symbol">Bot:</span></span><span> ⏸️ Container </span><span><span class="hljs-comment">'db' paused successfully.</span></span><span>
</span><span><span class="hljs-symbol">You:</span></span><span> </span><span><span class="hljs-keyword">resume</span></span><span> container db
</span><span><span class="hljs-symbol">Bot:</span></span><span> ▶️ Container </span><span><span class="hljs-comment">'db' resumed successfully.</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2977" data-end="2980">
<h2 data-start="2982" data-end="3018">🗑️ 6. Remove / Delete Containers</h2>
<h3 data-start="3020" data-end="3039">💬 What to Type</h3>
<pre class="overflow-visible!" data-start="3040" data-end="3137"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>remove container &lt;name&gt;
remove container
remove all stopped containers
</span><span><span class="hljs-keyword">delete</span></span><span> all stopped
</span></span></code></div></div></pre>
<h3 data-start="3139" data-end="3163">🤖 What the Bot Does</h3>
<p data-start="3164" data-end="3215">Removes the container(s) — force remove by default.</p>
<h3 data-start="3217" data-end="3231">🧾 Example</h3>
<pre class="overflow-visible!" data-start="3232" data-end="3373"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-symbol">You:</span></span><span> remove container
</span><span><span class="hljs-symbol">Bot:</span></span><span> Provide name </span><span><span class="hljs-built_in">or</span></span><span> </span><span><span class="hljs-comment">'all' to remove all stopped</span></span><span>
</span><span><span class="hljs-symbol">You:</span></span><span> all
</span><span><span class="hljs-symbol">Bot:</span></span><span> 🗑️ All stopped containers deleted successfully.
</span></span></code></div></div></pre>
<hr data-start="3375" data-end="3378">
<h2 data-start="3380" data-end="3417">🚀 7. Create / Run a New Container</h2>
<h3 data-start="3419" data-end="3438">💬 What to Type</h3>
<pre class="overflow-visible!" data-start="3439" data-end="3535"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">create</span></span><span> container &lt;</span><span><span class="hljs-type">name</span></span><span>&gt; </span><span><span class="hljs-keyword">from</span></span><span> &lt;image&gt;
</span><span><span class="hljs-keyword">create</span></span><span> container &lt;</span><span><span class="hljs-type">name</span></span><span>&gt; </span><span><span class="hljs-keyword">from</span></span><span> &lt;image&gt; </span><span><span class="hljs-keyword">on</span></span><span> port &lt;port&gt;
</span></span></code></div></div></pre>
<h3 data-start="3537" data-end="3561">🤖 What the Bot Does</h3>
<p data-start="3562" data-end="3693">Creates and starts a new container from the specified image.<br data-start="3622" data-end="3625">
If details are missing, it shows a usage template and common images.</p>
<h3 data-start="3695" data-end="3709">🧾 Example</h3>
<pre class="overflow-visible!" data-start="3710" data-end="3854"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>You: </span><span><span class="hljs-keyword">create</span></span><span> container myweb </span><span><span class="hljs-keyword">from</span></span><span> nginx:latest </span><span><span class="hljs-keyword">on</span></span><span> port </span><span><span class="hljs-number">8080</span></span><span>
Bot: 🚀 </span><span><span class="hljs-built_in">New</span></span><span> container </span><span><span class="hljs-string">'myweb'</span></span><span> started </span><span><span class="hljs-keyword">from</span></span><span> image </span><span><span class="hljs-string">'nginx:latest'</span></span><span> </span><span><span class="hljs-keyword">on</span></span><span> port </span><span><span class="hljs-number">8080.</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3856" data-end="3859">
<h2 data-start="3861" data-end="3885">📜 8. Logs &amp; Analysis</h2>
<h3 data-start="3887" data-end="3906">💬 What to Type</h3>
<pre class="overflow-visible!" data-start="3907" data-end="3998"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="language-xml">show logs for <span class="hljs-tag">&lt;<span class="hljs-name">container_name</span></span></span></span><span>&gt;
get logs </span><span><span class="hljs-tag">&lt;<span class="hljs-name">container_name</span></span></span><span>&gt;
tail logs </span><span><span class="hljs-tag">&lt;<span class="hljs-name">container_name</span></span></span><span>&gt;
</span></span></code></div></div></pre>
<h3 data-start="4000" data-end="4024">🤖 What the Bot Does</h3>
<p data-start="4025" data-end="4082">Shows recent logs and may analyze them for common issues.</p>
<h3 data-start="4084" data-end="4098">🧾 Example</h3>
<pre class="overflow-visible!" data-start="4099" data-end="4254"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>You: </span><span><span class="hljs-keyword">show</span></span><span> logs </span><span><span class="hljs-keyword">for</span></span><span> webapp
Bot: 📄 Logs </span><span><span class="hljs-keyword">for</span></span><span> </span><span><span class="hljs-string">'webapp'</span></span><span>:
&lt;last </span><span><span class="hljs-number">400</span></span><span> chars&gt;
Bot: 🔍 Likely cause: port </span><span><span class="hljs-keyword">conflict</span></span><span> / missing env var / DB </span><span><span class="hljs-keyword">connection</span></span><span> refused
</span></span></code></div></div></pre>
<hr data-start="4256" data-end="4259">
<h2 data-start="4261" data-end="4299">🧰 9. Troubleshooting &amp; Diagnostics</h2>
<h3 data-start="4301" data-end="4322">💬 Useful Prompts</h3>
<pre class="overflow-visible!" data-start="4323" data-end="4426"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>troubleshooting
</span><span><span class="hljs-keyword">show</span></span><span> troubleshooting
</span><span><span class="hljs-keyword">show</span></span><span> port conflicts
</span><span><span class="hljs-keyword">check</span></span><span> ports
</span><span><span class="hljs-keyword">restart</span></span><span> stopped containers
</span></span></code></div></div></pre>
<h3 data-start="4428" data-end="4452">🤖 What the Bot Does</h3>
<ul data-start="4453" data-end="4588">
<li data-start="4453" data-end="4512">
<p data-start="4455" data-end="4512">Checks for port 80/443 conflicts (e.g., Apache or Nginx).</p>
</li>
<li data-start="4513" data-end="4554">
<p data-start="4515" data-end="4554">Suggests stopping conflicting services.</p>
</li>
<li data-start="4555" data-end="4588">
<p data-start="4557" data-end="4588">Provides troubleshooting steps.</p>
</li>
</ul>
<h3 data-start="4590" data-end="4604">🧾 Example</h3>
<pre class="overflow-visible!" data-start="4605" data-end="4724"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-symbol">You:</span></span><span> show port conflicts
</span><span><span class="hljs-symbol">Bot:</span></span><span> Port </span><span><span class="hljs-number">80</span></span><span> </span><span><span class="hljs-keyword">in</span></span><span> use </span><span><span class="hljs-keyword">by</span></span><span> apache2 (pid </span><span><span class="hljs-number">1047</span></span><span>)
</span><span><span class="hljs-symbol">Bot:</span></span><span> Suggestion: sudo systemctl </span><span><span class="hljs-keyword">stop</span></span><span> apache2
</span></span></code></div></div></pre>
<hr data-start="4726" data-end="4729">
<h2 data-start="4731" data-end="4766">⚙️ 10. Bulk / Shorthand Commands</h2>
<h3 data-start="4768" data-end="4783">💬 Examples</h3>
<pre class="overflow-visible!" data-start="4784" data-end="4857"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-keyword">start</span></span><span> </span><span><span class="hljs-keyword">all</span></span><span> stopped
stop </span><span><span class="hljs-keyword">all</span></span><span> </span><span><span class="hljs-keyword">running</span></span><span>
restart </span><span><span class="hljs-keyword">all</span></span><span>
remove </span><span><span class="hljs-keyword">all</span></span><span> stopped
</span></span></code></div></div></pre>
<h3 data-start="4859" data-end="4883">🤖 What the Bot Does</h3>
<p data-start="4884" data-end="4954">Performs the bulk action and returns a summary (count + confirmation).</p>
<hr data-start="4956" data-end="4959">
<h2 data-start="4961" data-end="4995">🧩 11. Interactive Flow Summary</h2>
<h3 data-start="4997" data-end="5013">Example Flow</h3>
<pre class="overflow-visible!" data-start="5014" data-end="5141"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-symbol">You:</span></span><span> </span><span><span class="hljs-keyword">stop</span></span><span> container
</span><span><span class="hljs-symbol">Bot:</span></span><span> Would you </span><span><span class="hljs-built_in">like</span></span><span> </span><span><span class="hljs-keyword">to</span></span><span> specify a name </span><span><span class="hljs-built_in">or</span></span><span> type </span><span><span class="hljs-comment">'all'?</span></span><span>
</span><span><span class="hljs-symbol">You:</span></span><span> all
</span><span><span class="hljs-symbol">Bot:</span></span><span> 🛑 Stopped </span><span><span class="hljs-number">4</span></span><span> running containers.
</span></span></code></div></div></pre>
<hr data-start="5143" data-end="5146">
<h2 data-start="5148" data-end="5178">❗ 12. Common Errors &amp; Fixes</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Error | Meaning / Fix
-- | --
cannot start a paused container, try unpause instead | Bot now detects paused state and unpauses automatically.
address already in use | Port conflict (80/443). Bot suggests stopping Apache/Nginx.
container not found | Check spelling with show all containers. Names are case-sensitive.

</div></div>