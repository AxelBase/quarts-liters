<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Quarts to Liters Converter</title>
  <meta name="description" content="Read how the Quarts to Liters Converter protects your privacy with a strict no-data-collection policy." />
  <meta property="og:title" content="Privacy Policy | Quarts to Liters Converter" />
  <meta property="og:description" content="Read how the Quarts to Liters Converter protects your privacy with a strict no-data-collection policy." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>Quarts to Liters Converter</strong>, a simple, fully client-side web utility for converting between US liquid quarts and liters. We (“we,” “us,” or “our”) are deeply committed to user privacy. This tool performs all calculations <strong>entirely in your browser</strong> — <strong>no data is ever sent to us or any third party</strong>. This Privacy Policy explains our zero-collection approach in clear detail so you can use the converter with complete confidence.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>Because the Quarts to Liters Converter is a <strong>purely client-side application</strong>, we do not collect any information from you. Specifically, we never obtain:</p>
    <ul>
      <li><strong>Personal Identifiable Information (PII)</strong> — no names, emails, phone numbers, or addresses</li>
      <li><strong>Usage or Technical Data</strong> — no IP addresses, browser fingerprints, device types, operating systems, or approximate locations</li>
      <li><strong>Input Values</strong> — any numbers you enter in the quarts or liters fields stay exclusively on your device</li>
      <li><strong>Analytics or Tracking Data</strong> — we do not use Google Analytics, Matomo, cookies, pixels, or any telemetry service</li>
    </ul>
    <p>Your entered values are processed using JavaScript in real time and are never transmitted, logged, or stored on any server we control.</p>

    <h2>3. How the Tool Operates</h2>
    <p>When you visit and use the converter:</p>
    <ul>
      <li>All math (multiplication by 0.946352946 or division) happens locally in your browser</li>
      <li>Input validation, error messages, and ten-decimal formatting are handled entirely client-side</li>
      <li>The browser may temporarily hold your current input in memory during the session, but nothing is saved persistently or sent anywhere</li>
      <li>Clearing fields or refreshing the page resets everything — no traces remain</li>
    </ul>
    <p>This architecture guarantees <strong>maximum data isolation</strong> and makes the tool suitable even for privacy-sensitive contexts.</p>

    <h2>4. Third-Party Services and CDNs</h2>
    <p>The site uses Bootstrap via a public CDN for styling. CDNs do not collect personal data from our usage of static CSS/JS files. No advertising networks, analytics providers, or external APIs are involved. Any interaction with external services (e.g., sharing a screenshot) is initiated and controlled solely by you.</p>

    <h2>5. Cookies and Similar Technologies</h2>
    <p>We <strong>do not use cookies</strong>, localStorage (beyond temporary session use by the browser), sessionStorage for tracking, or any other persistent identifiers. Your visit is completely <strong>stateless</strong> from our perspective.</p>

    <h2>6. Data Security Considerations</h2>
    <p>Although we collect nothing, we recommend basic precautions:</p>
    <ul>
      <li>Use up-to-date browsers with strong security settings</li>
      <li>Avoid entering sensitive values if you plan to share screenshots</li>
      <li>Keep your device protected against malware</li>
    </ul>

    <h2>7. Children’s Privacy</h2>
    <p>The converter is not directed to children under 13. We do not knowingly process data from children. If you are a parent or guardian and have concerns, please reach out.</p>

    <h2>8. International Users & Compliance</h2>
    <p>Since <strong>no personal data is collected</strong>, the tool complies by design with major privacy frameworks including <strong>GDPR</strong>, <strong>CCPA/CPRA</strong>, <strong>POPIA</strong> (South Africa), and others. No consent mechanisms are needed because no data processing occurs on our end.</p>

    <h2>9. Updates to This Policy</h2>
    <p>We may revise this Privacy Policy occasionally. Any changes will appear here with an updated effective date. Continued use after changes constitutes acceptance.</p>

    <h2>10. Contact</h2>
    <p>For questions about this policy, please use the contact form on the site or email provided in the footer (if available).</p>

    <p class="italic-note">Our <strong>zero-data-collection model</strong> is the foundation of trust in this tool. Thank you for choosing privacy-first conversion.</p>
  </article>
</div>

<style>
  /* Paste your full prose + layout style block here – identical to the example you provided */
  .post-layout { max-width: 800px; padding-top: 2rem; padding-bottom: 4rem; }
  .breadcrumbs { display: flex; align-items: center; gap: 0.5rem; margin-bottom: 1.5rem; font-size: 0.9rem; color: var(--text-secondary); }
  .breadcrumbs a { color: var(--accent-secondary); }
  .breadcrumbs a:hover { text-decoration: underline; }
  .breadcrumbs p { margin: 0; }
  .prose { line-height: 1.8; }
  .prose .post-meta { color: var(--text-secondary); font-size: 0.9rem; margin-bottom: 2rem; border-bottom: 1px solid var(--border-color); padding-bottom: 1rem; }
  .prose h1, .prose h2 { color: var(--accent-secondary); }
  .prose h1 { font-size: 2.5rem; margin-bottom: 0.5rem; }
  .prose h2 { margin-top: 2.5rem; border-bottom: 1px solid var(--secondary-bg); padding-bottom: 0.5rem; }
  .prose p { color: var(--text-primary); }
  .prose ul { list-style-type: '→ '; padding-left: 1.5rem; color: var(--text-primary); }
  .prose ul li::marker { color: var(--accent-primary); }
  .prose ul li { padding-left: 0.5rem; margin-bottom: 0.5rem; }
  .prose .italic-note { font-style: italic; color: var(--text-secondary); text-align: center; margin-top: 3rem; }
</style>