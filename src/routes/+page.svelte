<script>
	import { onMount } from 'svelte';

	onMount(() => {
		const observer = new IntersectionObserver(
			(entries) => {
				entries.forEach((entry) => {
					if (entry.isIntersecting) {
						entry.target.classList.add('visible');
					}
				});
			},
			{ threshold: 0.1 }
		);

		document.querySelectorAll('.container').forEach((container) => {
			observer.observe(container);
		});
	});
</script>

<section id="hero">
	<div
		class="geo-shape triangle"
		style="top: 10%; right: 5%; color: var(--color-yellow); transform: rotate(15deg);"
	></div>
	<div
		class="geo-shape square"
		style="bottom: 15%; left: 5%; color: var(--color-white); opacity: 0.05;"
	></div>
	<div
		class="geo-shape rectangle"
		style="top: 40%; left: -10%; color: var(--color-white); opacity: 0.03;"
	></div>

	<div class="container">
		<h1>ANCHORFORGE<br />DIGITAL</h1>
		<p>
			WE FORGE DIGITAL EXPERIENCES THAT SHOW THEM WHO'S BOSS. HIGH-PERFORMANCE WEB DEVELOPMENT. NO
			COMPROMISES.
		</p>
	</div>
</section>

<section id="mission">
	<div
		class="geo-shape square"
		style="top: 10%; left: -5%; color: var(--color-cyan); opacity: 0.1;"
	></div>
	<div class="container">
		<h2 class="section-title">THE MISSION</h2>
		<div class="grid">
			<div class="item">
				<h3>DOMINANCE</h3>
				<p>
					WE DON'T JUST BUILD WEBSITES. WE BUILD DIGITAL WEAPONS DESIGNED TO OUTPERFORM, OUTLAST,
					AND OUTSHINE THE COMPETITION.
				</p>
			</div>
			<div class="item">
				<h3>PRECISION</h3>
				<p>
					EVERY LINE OF CODE IS HAMMERED INTO PLACE WITH SURGICAL PRECISION. NO BLOAT. NO EXCUSES.
					JUST RAW POWER.
				</p>
			</div>
		</div>
	</div>
</section>

<section id="what-i-do">
	<div
		class="geo-shape square"
		style="top: 20%; right: -5%; color: var(--color-black); opacity: 0.1;"
	></div>
	<div
		class="geo-shape triangle"
		style="bottom: 10%; left: 10%; color: var(--color-black); opacity: 0.05; transform: rotate(-30deg);"
	></div>

	<div class="container">
		<h2 class="section-title">WHAT I DO</h2>
		<div class="grid">
			<div class="item">
				<h3>CUSTOM WEB DEV</h3>
				<p>HARDCORE PERFORMANCE. SCALABLE ARCHITECTURE. BUILT TO WIN.</p>
			</div>
			<div class="item">
				<h3>UI/UX DESIGN</h3>
				<p>AGGRESSIVE AESTHETICS. INTUITIVE FLOWS. BRAND DOMINANCE.</p>
			</div>
			<div class="item">
				<h3>STRATEGY</h3>
				<p>DIGITAL WARFARE. MARKET PENETRATION. GROWTH HACKING.</p>
			</div>
		</div>
	</div>
</section>

<section id="specs">
	<div
		class="geo-shape triangle"
		style="bottom: -5%; right: 10%; color: var(--color-white); opacity: 0.1;"
	></div>
	<div class="container">
		<h2 class="section-title">THE SPECS</h2>
		<div class="grid">
			<div class="item">
				<h3>&gt; 95/100</h3>
				<p>LIGHTHOUSE PERFORMANCE SCORE. WE DON'T SETTLE FOR LESS THAN AN A+.</p>
			</div>
			<div class="item">
				<h3>&lt; 1000MS</h3>
				<p>AVERAGE LOAD TIME. SPEED ISN'T A FEATURE, IT'S A REQUIREMENT.</p>
			</div>
			<div class="item">
				<h3>REACTIVE</h3>
				<p>ULTRA-REACTIVE INTERFACES. SVELTE-POWERED FLUIDITY THAT FEELS ALIVE.</p>
			</div>
			<div class="item">
				<h3>ZERO BLOAT</h3>
				<p>VANILLA JS CORE. NO UNNECESSARY LIBRARIES. JUST PURE, UNADULTERATED SPEED.</p>
			</div>
		</div>
	</div>
</section>

<section id="the-forge">
	<div
		class="geo-shape triangle"
		style="top: -10%; left: 10%; color: var(--color-black); transform: rotate(-20deg); opacity: 0.1;"
	></div>
	<div
		class="geo-shape rectangle"
		style="bottom: 20%; right: 5%; color: var(--color-black); opacity: 0.05; transform: rotate(10deg);"
	></div>

	<div class="container">
		<h2 class="section-title">THE FORGE</h2>
		<div class="grid">
			<div class="item">
				<h3>IGNITION</h3>
				<p>STRATEGIC PLANNING. REQUIREMENT GATHERING. SETTING THE STAGE FOR DOMINANCE.</p>
			</div>
			<div class="item">
				<h3>HAMMERING</h3>
				<p>RAPID PROTOTYPING. AGGRESSIVE CODING. FORGING THE CORE ARCHITECTURE.</p>
			</div>
			<div class="item">
				<h3>TEMPERING</h3>
				<p>RIGOROUS TESTING. PERFORMANCE TUNING. ENSURING UNBREAKABLE QUALITY.</p>
			</div>
		</div>
	</div>
</section>

<section id="arsenal">
	<div
		class="geo-shape square"
		style="bottom: -10%; right: 10%; color: var(--color-black); transform: rotate(15deg); opacity: 0.1;"
	></div>
	<div
		class="geo-shape triangle"
		style="top: 15%; left: 5%; color: var(--color-black); opacity: 0.05; transform: rotate(45deg);"
	></div>

	<div class="container">
		<h2 class="section-title">ARSENAL</h2>
		<div class="grid">
			<div class="item">
				<h3>FRONTEND</h3>
				<p>SVELTEKIT. HIGH-SPEED INTERFACES. MODERN WEB STANDARDS.</p>
			</div>
			<div class="item">
				<h3>BACKEND</h3>
				<p>VANILLA JAVASCRIPT. NODEMAILER. CUSTOM SERVER LOGIC.</p>
			</div>
			<div class="item">
				<h3>TOOLS</h3>
				<p>GIT. VERCEL. CLOUDFLARE. PRECISION DEPLOYMENT.</p>
			</div>
		</div>
	</div>
</section>

<section id="proof">
	<div class="container">
		<h2>
			NEED MORE PROOF?<br />WE DON'T JUST TALK.<br />WE BACK IT UP WITH COLD, HARD CERTIFICATION.
		</h2>
	</div>
</section>

<section id="certificates">
	<div
		class="geo-shape triangle"
		style="top: 20%; right: 5%; color: var(--color-white); opacity: 0.1; transform: rotate(45deg);"
	></div>
	<div
		class="geo-shape square"
		style="bottom: 10%; left: 5%; color: var(--color-white); opacity: 0.05; transform: rotate(-15deg);"
	></div>

	<div class="container">
		<h2 class="section-title">CERTIFICATES</h2>
		<div class="grid">
			<div class="item">
				<h3>JS DEVELOPER</h3>
				<p>W3SCHOOLS - ADVANCED LEVEL CERTIFIED.</p>
			</div>
			<div class="item">
				<h3>JS ESSENTIALS</h3>
				<p>CISCO NETWORKING ACADEMY - CORE MASTERY.</p>
			</div>
			<div class="item">
				<h3>CYBERSECURITY</h3>
				<p>COURSERA - FUNDAMENTAL DEFENSE.</p>
			</div>
		</div>
	</div>
</section>

<section id="contact">
	<div
		class="geo-shape triangle"
		style="bottom: 10%; left: -5%; color: var(--color-white); opacity: 0.1; transform: rotate(-15deg);"
	></div>
	<div
		class="geo-shape rectangle"
		style="top: 15%; right: 10%; color: var(--color-white); opacity: 0.05; transform: rotate(20deg);"
	></div>

	<div class="container">
		<h2 class="section-title">CONTACT</h2>
		<h2>LET'S FORGE<br />SOMETHING<br />MASSIVE.</h2>
		<a href="mailto:anchorforgedigital@gmail.com" class="cta-email">anchorforgedigital@gmail.com</a>
	</div>
</section>

<nav class="bottom-nav">
	<div class="nav-links">
		<a href="#hero">HOME</a>
		<a href="#mission">MISSION</a>
		<a href="#what-i-do">SERVICES</a>
		<a href="#specs">SPECS</a>
		<a href="#the-forge">PROCESS</a>
		<a href="#arsenal">ARSENAL</a>
		<a href="#proof">PROOF</a>
		<a href="#contact">CONTACT</a>
	</div>
	<div class="copyright">
		&copy; {new Date().getFullYear()} ANCHORFORGE DIGITAL
	</div>
</nav>
