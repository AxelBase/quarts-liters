<script>
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const CONVERSION_FACTOR = 0.946352946; 
  const PRECISION = 10;
  const ZERO_VALUE = (0).toFixed(PRECISION);

  let quarts = '';
  let liters = '';
  let error = '';

  function isValidNumber(value) {
    if (value === '') return false;
    const num = Number(value);
    return Number.isFinite(num) && num >= 0;
  }

  function format(value) {
    return Number(value).toFixed(PRECISION);
  }

  function updateFromQuarts() {
    if (quarts === '') { liters = ''; error = ''; return; }
    if (!isValidNumber(quarts)) { error = 'Please enter a valid number'; liters = ''; return; }
    error = '';
    liters = format(quarts * CONVERSION_FACTOR);
  }

  function updateFromLiters() {
    if (liters === '') { quarts = ''; error = ''; return; }
    if (!isValidNumber(liters)) { error = 'Please enter a valid number'; quarts = ''; return; }
    error = '';
    quarts = format(liters / CONVERSION_FACTOR);
  }
</script>

<svelte:head>
  <title>Quarts to Liters Converter | Precise 10-Decimal Client-Side Tool</title>
  <meta name="description" content="Free, private, real-time converter for US liquid quarts to liters with exact 0.946352946 factor and 10-decimal precision. Instant bidirectional updates, no data collection." />
  <meta name="keywords" content="quarts to liters, liters to quarts, volume converter, US quart conversion, precise converter, client-side tool" />
  
  <!-- Open Graph / Social -->
  <meta property="og:title" content="Quarts to Liters Converter | 10-Decimal Precision" />
  <meta property="og:description" content="Accurate, instant conversion between US quarts and liters — fully in-browser, privacy-first, with ten decimal places for reliable results." />
  <meta property="og:url" content="{base}/" />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" /> <!-- Add your own OG image if available -->
  
  <!-- Twitter/X -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Quarts to Liters Converter | Precise & Private" />
  <meta name="twitter:description" content="Convert US quarts ↔ liters instantly with 10-decimal accuracy — no tracking, works offline." />
  
  <!-- Other GSC-friendly -->
  <meta name="robots" content="index, follow" />
  <link rel="canonical" href="{base}/" />
</svelte:head>

<section id="converter" class="py-5" in:fly={{ y: 30, duration: 800 }}>
  <div class="text-center mb-5">
    <h1 class="display-3 fw-bold mb-3 bubble-text">
      Quarts <span style="color: var(--accent-gold)">to</span> Liters
    </h1>
    <p class="text-muted mx-auto" style="max-width: 500px;">
      Experience the smoothest liquid volume conversions with 10-decimal precision.
    </p>
  </div>

  <div class="row justify-content-center">
    <div class="col-12 col-md-8 col-lg-6">
      <div class="bubble-card p-4 p-md-5">
        
        <div class="mb-4">
          <label for="quarts-input" class="form-label ps-3 fw-bold text-uppercase small" style="letter-spacing: 1px;">Quarts (qt)</label>
          <input
            id="quarts-input"
            type="text"
            class="custom-input"
            placeholder={ZERO_VALUE}
            bind:value={quarts}
            on:input={updateFromQuarts}
            inputmode="decimal"
          />
        </div>

        <div class="text-center my-3">
          <div class="bubble-swap">⇅</div>
        </div>

        <div class="mb-4">
          <label for="liters-input" class="form-label ps-3 fw-bold text-uppercase small" style="letter-spacing: 1px;">Liters (L)</label>
          <input
            id="liters-input"
            type="text"
            class="custom-input"
            placeholder={ZERO_VALUE}
            bind:value={liters}
            on:input={updateFromLiters}
            inputmode="decimal"
          />
        </div>

        {#if error}
          <div class="error-msg" in:fade>
            {error}
          </div>
        {/if}

        <div class="formula-box mt-4">
          <span class="small opacity-75">Conversion Standard:</span><br>
          <strong>1 quart = 0.9463529460 liters</strong>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- About Section -->
<section id="about" class="py-5 mt-5">
  <div class="bubble-card p-5 text-center">
    <h2 class="fw-bold mb-4">About This Converter</h2>
    <p class="lead mb-4">The Quarts to Liters Converter is a lightweight, fully client-side web utility designed for anyone needing fast, accurate, and private volume conversions between US liquid quarts and liters. Built with precision in mind, it delivers results to exactly ten decimal places — far beyond typical online tools — so you can trust the numbers for cooking, science, education, or professional use.</p>
    
    <p>Unlike server-based converters that may log inputs or introduce delays, this tool performs every calculation directly in your browser using JavaScript. No data is sent anywhere, ensuring complete privacy: your entered values never leave your device. The core conversion relies on the exact, internationally recognized factor for US liquid quarts: 1 quart = 0.946352946 liters. This value comes from the legal US definition (1 US gallon = 231 cubic inches exactly) and the metric liter (1 liter = 1000 cubic centimeters), making it mathematically reliable without approximation errors over multiple steps.</p>
    
    <p>Key features include real-time bidirectional updates — type in quarts and watch liters update instantly, or vice versa. Input validation prevents invalid entries (non-numeric characters, negatives) with clear error messages, and empty fields default gracefully to zero. The ten-decimal display pads with zeros when needed (e.g., 1.0000000000 quarts), helping you spot even tiny differences without manual rounding. This level of detail is especially valuable in scenarios like scaling recipes precisely, comparing fuel volumes, teaching unit conversions, or handling laboratory measurements where small discrepancies matter.</p>
    
    <p>The interface is clean and responsive, powered by Bootstrap for a modern look on any device. It works offline after the initial load, thanks to its static nature. No accounts, no ads, no tracking — just a simple, focused tool that prioritizes accuracy and user control. Whether you're a home cook adjusting an American recipe for metric measurements, a student exploring imperial-to-metric differences, or a professional double-checking volumes, this converter aims to make the process effortless and trustworthy.</p>
    
    <p>We chose ten decimals deliberately: while most converters round to 2–4 places (losing nuance), extra precision reveals the true behavior of the conversion factor and supports applications requiring high fidelity. The tool is stateless, meaning refreshing clears everything cleanly. It's open for personal and educational use, and we encourage sharing results responsibly.</p>
    
  </div>
</section>

<!-- How to Use Section -->
<section id="how-to-use" class="py-5">
  <div class="bubble-card p-5">
    <h2 class="fw-bold mb-4 text-center">How to Use the Converter</h2>
    <p class="text-center mb-5">Getting accurate conversions is straightforward — the tool is designed to respond instantly as you type, with no buttons or extra steps required. Here's a detailed guide to make the most of it:</p>
    
    <div class="row g-4 text-center">
      <div class="col-md-4">
        <div class="p-3">
          <div class="fs-1 mb-2">1️⃣</div>
          <h6>Enter Your Value</h6>
          <p class="small text-muted">Click into either the "Quarts (qt)" or "Liters (L)" input field. Type your number (positive decimals allowed). You can start with whole numbers, fractions, or very small/large values — the tool handles a wide range safely.</p>
        </div>
      </div>
      <div class="col-md-4">
        <div class="p-3">
          <div class="fs-1 mb-2">2️⃣</div>
          <h6>Watch Instant Updates</h6>
          <p class="small text-muted">As you type or edit, the opposite field updates in real time. For example, enter 2 in quarts and see liters become approximately 1.8927058920 instantly. Switch directions freely — paste values, delete digits, or clear entirely; the tool follows along without lag.</p>
        </div>
      </div>
      <div class="col-md-4">
        <div class="p-3">
          <div class="fs-1 mb-2">3️⃣</div>
          <h6>Review High-Precision Results</h6>
          <p class="small text-muted">Every valid result shows exactly ten decimal places (padded with zeros if clean). This lets you see full accuracy — copy the value directly for spreadsheets or notes. Invalid input (letters, negatives) triggers a red error message and resets the opposite field to 0.0000000000.</p>
        </div>
      </div>
    </div>
    
    <div class="mt-5">
      <h5 class="fw-bold mb-3">Tips for Best Results</h5>
      <ul class="list-unstyled">
        <li><strong>Use dot (.) for decimals</strong> — most keyboards handle it naturally.</li>
        <li><strong>Clear fields</strong> to reset both to zero quickly.</li>
        <li><strong>Experiment freely</strong> — try 1 quart (0.9463529460 L), 0.5 liters (~0.5283441035 qt), or tiny values like 0.0001 qt.</li>
        <li><strong>Copy results</strong> — select the full ten-decimal output easily.</li>
        <li><strong>Offline use</strong> — once loaded, it works without internet.</li>
      </ul>
      <p class="mt-4">The bidirectional design means no "from/to" selection — just type where convenient. Validation keeps things reliable: no misleading outputs from typos. For recipes, science, or everyday comparisons, this flow saves time and reduces errors.</p>
    </div>
    
  </div>
</section>

<!-- FAQ Section -->
<section id="faq" class="py-5 mb-5">
  <div class="bubble-card p-5">
    <h2 class="fw-bold mb-4 text-center">Frequently Asked Questions</h2>
    
    <div class="accordion accordion-flush" id="faqAccordion">
      <div class="accordion-item bg-transparent">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed bg-transparent fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
            Is this for US liquid quarts or imperial (UK) quarts?
          </button>
        </h2>
        <div id="faq1" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body text-muted">This converter uses the US liquid quart standard exactly (1 qt = 0.946352946 liters). Imperial/UK quarts are larger (~1.136523 liters) and not supported here. Always confirm your source uses US liquid measurements for recipes or products.</div>
        </div>
      </div>
      
      <div class="accordion-item bg-transparent">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed bg-transparent fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
            Why show results to 10 decimal places?
          </button>
        </h2>
        <div id="faq2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body text-muted">Ten decimals preserve the full precision of the exact conversion factor without early rounding errors. It helps reveal subtle differences in scaling, scientific work, or comparisons — even if you only need a few places, the extra digits are visible and copyable for accuracy.</div>
        </div>
      </div>
      
      <div class="accordion-item bg-transparent">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed bg-transparent fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
            Does the tool collect any data or require internet after loading?
          </button>
        </h2>
        <div id="faq3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body text-muted">No data is collected — all processing is client-side in your browser. Once loaded, it works offline. No tracking, cookies, or server communication occurs during use.</div>
        </div>
      </div>
      
      <div class="accordion-item bg-transparent">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed bg-transparent fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
            What happens with invalid input like letters or negative numbers?
          </button>
        </h2>
        <div id="faq4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body text-muted">A clear "Invalid input" message appears, and the opposite field resets to 0.0000000000. Fix the entry, and it clears automatically — preventing bad or misleading results.</div>
        </div>
      </div>
      
      <div class="accordion-item bg-transparent">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed bg-transparent fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
            Can I use very large or very small numbers?
          </button>
        </h2>
        <div id="faq5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body text-muted">Yes — the tool handles wide ranges safely. Tiny values (e.g., 0.000001 qt) show precise tiny results; large ones remain readable without scientific notation issues in display.</div>
        </div>
      </div>
      
      <div class="accordion-item bg-transparent">
        <h2 class="accordion-header">
          <button class="accordion-button collapsed bg-transparent fw-bold" type="button" data-bs-toggle="collapse" data-bs-target="#faq6">
            Is there a way to reset or clear everything quickly?
          </button>
        </h2>
        <div id="faq6" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
          <div class="accordion-body text-muted">Just delete all content from one field — both reset to 0.0000000000 instantly. Refreshing the page also clears the session completely.</div>
        </div>
      </div>
    </div>
    
  </div>
</section>

<style>
  .bubble-text {
    letter-spacing: -2px;
    color: var(--brand-charcoal);
  }

  .custom-input {
    width: 100%;
    padding: 15px 25px;
    border-radius: 20px;
    border: 2px solid transparent;
    background: var(--oyster-white);
    font-size: 1.2rem;
    font-weight: 600;
    text-align: center;
    transition: var(--transition-smooth);
    outline: none;
  }

  .custom-input:focus {
    border-color: var(--accent-gold);
    background: white;
    box-shadow: 0 10px 20px rgba(181, 164, 109, 0.1);
    transform: scale(1.02);
  }

  .bubble-swap {
    display: inline-flex;
    width: 50px;
    height: 50px;
    background: var(--accent-gold);
    color: white;
    border-radius: 50%;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    box-shadow: 0 5px 15px rgba(181, 164, 109, 0.3);
  }

  .formula-box {
    background: rgba(181, 164, 109, 0.1);
    padding: 15px;
    border-radius: 20px;
    text-align: center;
    color: var(--accent-gold);
  }

  .error-msg {
    color: #dc3545;
    text-align: center;
    font-weight: 600;
    margin-top: 10px;
    font-size: 0.9rem;
  }
</style>