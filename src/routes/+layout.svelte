<script lang="ts">
  import "../app.css";
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';
  
  const currentYear = new Date().getFullYear();
  let isDropdownOpen = false;
  
  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }
  
  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() { document.removeEventListener('click', handleClick, true); }
    };
  }
</script>

<header class="custom-navbar shadow-sm sticky-top">
  <nav class="container d-flex justify-content-between align-items-center py-3">
    
    <div class="d-flex align-items-center gap-3">
      <a href="{base}/" class="d-flex align-items-center text-decoration-none brand-group">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img me-2" />
        <span class="brand-name">AxelBase</span>
      </a>

      <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="bmac-button"
          on:click={toggleDropdown}
          aria-label="Support options"
        >
          <span class="d-none d-md-inline">Buy me a Coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="bmac-dropdown" transition:fly={{ y: 15, duration: 400 }}>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener">
              <span class="amount">$3</span> Espresso
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener">
              <span class="amount">$5</span> Latte
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener">
              <span class="amount">$10</span> Cold Brew
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" rel="noopener" class="custom-amount">
              Own Amount
            </a>

            <a
              href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
              on:click={closeDropdown}
              class="custom-amount"
            >
              Bitcoin
            </a>


          </div>
        {/if}
      </div>
    </div>

    <ul class="d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
      <li><a class="nav-link-custom" href="{base}/">Home</a></li>
      <li><a class="nav-link-custom" href="{base}/#about">About</a></li>
      <li><a class="nav-link-custom" href="{base}/#how-to-use">How to Use</a></li>
      <li><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
      <li><a class="nav-link-custom" href="{base}/blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main class="container my-5 pb-5">
  <slot />
</main>

<footer class="fixed-bottom-footer">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center">
    <p class="m-0">© {currentYear} AxelBase Quarts to Liters Converter</p>
    <div class="d-flex gap-4">
      <a href="{base}/privacy">Privacy Policy</a>
      <a href="{base}/terms">Terms</a>
    </div>
  </div>
</footer>

<style>
  .custom-navbar {
    background: rgba(234, 230, 202, 0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(0,0,0,0.05);
  }

  .logo-img {
    height: 35px;
    transition: var(--transition-smooth);
  }

  .brand-group:hover .logo-img {
    transform: rotate(15deg) scale(1.1);
  }

  .brand-name {
    font-weight: 700;
    font-size: 1.4rem;
    color: var(--brand-charcoal);
    letter-spacing: -0.5px;
  }

  .bmac-button {
    background: var(--brand-charcoal);
    color: white;
    border: none;
    padding: 8px 20px;
    border-radius: 50px;
    font-weight: 600;
    font-size: 0.9rem;
    display: flex;
    align-items: center;
    gap: 8px;
    transition: var(--transition-smooth);
  }

  .bmac-button:hover {
    background: var(--accent-gold);
    transform: scale(1.05);
    box-shadow: 0 5px 15px rgba(181, 164, 109, 0.4);
  }

  .bmac-dropdown {
    position: absolute;
    top: 120%;
    left: 0;
    width: 200px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.1);
    padding: 10px;
    z-index: 1000;
  }

  .bmac-dropdown a {
    display: flex;
    justify-content: space-between;
    padding: 10px 15px;
    color: var(--brand-charcoal);
    text-decoration: none;
    border-radius: 12px;
    transition: 0.2s;
    font-weight: 500;
  }

  .bmac-dropdown a:hover {
    background: var(--oyster-white);
    color: var(--accent-gold);
  }

  .amount { font-weight: 700; color: var(--accent-gold); }

  .nav-link-custom {
    color: var(--brand-charcoal);
    text-decoration: none;
    font-weight: 600;
    font-size: 0.95rem;
    position: relative;
    transition: 0.3s;
  }

  .nav-link-custom::after {
    content: '';
    position: absolute;
    bottom: -5px;
    left: 0;
    width: 0;
    height: 2px;
    background: var(--accent-gold);
    transition: 0.3s;
  }

  .nav-link-custom:hover::after { width: 100%; }

  .fixed-bottom-footer {
    background: rgba(255, 255, 255, 0.7);
    backdrop-filter: blur(10px);
    padding: 15px 0;
    border-top: 1px solid rgba(0,0,0,0.05);
    font-size: 0.85rem;
    color: #666;
    position: relative;
  }

  .fixed-bottom-footer a {
    color: var(--brand-charcoal);
    text-decoration: none;
    transition: 0.3s;
  }

  .fixed-bottom-footer a:hover { color: var(--accent-gold); }
</style>