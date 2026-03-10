<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Quarts to Liters Converter</title>
  <meta name="description" content="Understand the terms governing use of the free, client-side Quarts to Liters Converter." />
  <meta property="og:title" content="Terms and Conditions | Quarts to Liters Converter" />
  <meta property="og:description" content="Understand the terms governing use of the free, client-side Quarts to Liters Converter." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>Quarts to Liters Converter</strong> (the “Service”), you agree to be bound by these Terms and Conditions (“Terms”). If you do not agree, please do not use the Service. These Terms form a legally binding agreement between you and the operator of this site.</p>

    <h2>2. Description of Service</h2>
    <p>The Service is a <strong>free, client-side web utility</strong> that converts values between US liquid quarts and liters with ten-decimal precision. All processing occurs in your browser using JavaScript. <strong>No account, registration, or payment</strong> is required. The tool is provided “as is” without any warranties.</p>

    <h2>3. Permitted Use</h2>
    <p>You may use the Service for:</p>
    <ul>
      <li>Personal, educational, or commercial volume conversions</li>
      <li>Recipe scaling, laboratory calculations, teaching, or casual reference</li>
      <li>Copying or screenshotting results for your own use</li>
    </ul>
    <p>You agree <strong>not to</strong>:</p>
    <ul>
      <li>Attempt to reverse-engineer, decompile, or extract the conversion logic for commercial resale</li>
      <li>Use automated scripts or bots to overload or scrape the site</li>
      <li>Present the Service as your own product or remove attribution</li>
      <li>Use the Service for any unlawful purpose</li>
    </ul>

    <h2>4. Accuracy and Limitations</h2>
    <p>The conversion uses the exact factor <strong>1 US liquid quart = 0.946352946 liters</strong>. Results are mathematically accurate within standard JavaScript floating-point limits and are displayed to ten decimal places. However:</p>
    <ul>
      <li>We provide <strong>no warranty</strong> of fitness for any particular purpose</li>
      <li>Do <strong>not rely</strong> on the tool for safety-critical applications (e.g., medical dosing, aviation fuel)</li>
      <li>Results are rounded for display — use full internal precision if required</li>
    </ul>

    <h2>5. Intellectual Property</h2>
    <p>The design, layout, and client-side logic are owned by us. You may not copy or redistribute the site code or branding without permission. The conversion factor itself is a public standard and not proprietary.</p>

    <h2>6. Third-Party Links and CDNs</h2>
    <p>The site may load Bootstrap from public CDNs. We are not responsible for third-party content or downtime. Any external links are provided for convenience only.</p>

    <h2>7. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we are <strong>not liable</strong> for any direct, indirect, incidental, consequential, or punitive damages arising from use (or inability to use) the Service, even if advised of the possibility of such damages.</p>

    <h2>8. Termination</h2>
    <p>We may modify, suspend, or discontinue the Service at any time without notice or liability. You may stop using the Service at any time.</p>

    <h2>9. Governing Law</h2>
    <p>These Terms are governed by the laws of the jurisdiction where the site operator resides, without regard to conflict-of-law principles.</p>

    <h2>10. Changes to Terms</h2>
    <p>We may update these Terms periodically. Continued use after changes constitutes acceptance. Check this page regularly.</p>

    <h2>11. Contact</h2>
    <p>For questions about these Terms, please use the contact method provided on the site.</p>

    <p class="italic-note">Thank you for using the <strong>Quarts to Liters Converter</strong>. We aim to provide a simple, accurate, and privacy-respecting tool for everyone.</p>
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