<script lang="ts">
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Introducing the Converter', 
      tag: 'News',
      description: 'Discover this simple, privacy-first tool for instant and precise conversion between US liquid quarts and liters.' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'Bidirectional Logic', 
      tag: 'Technical',
      description: 'Explore the flow: instant updates on every keystroke and the precise logic running entirely in your browser.' 
    },
    { 
      href: '/blog/posts/post3', 
      title: 'Getting Started Guide', 
      tag: 'Guide',
      description: 'Step-by-step walkthrough — enter a value, watch the opposite update live, and see how empty inputs default to zero.' 
    },
    { 
      href: '/blog/posts/post4', 
      title: '10-Decimal Accuracy', 
      tag: 'Science',
      description: 'Learn why results are shown to exactly 10 decimal places and why this level of precision matters for scientific use.' 
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Validation Mechanics', 
      tag: 'Technical',
      description: 'Deep dive into graceful error detection: rejecting negative numbers and handling non-numeric input.' 
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Handling Edge Cases', 
      tag: 'Tips',
      description: 'Best practices for using the tool with blank inputs, very large values, or switching rapidly between fields.' 
    },
    { 
      href: '/blog/posts/post7', 
      title: 'The Conversion Factor', 
      tag: 'Education',
      description: 'A clear explanation of the exact US liquid quart to liter factor (0.946352946) and its origin.' 
    }
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Converter Insights</title>
  <meta name="description" content="In-depth guides and technical explanations for using the AxelBase quarts/liters utility." />
</svelte:head>

<div class="container blog-container py-5">
  <header class="blog-header mb-5 text-center" in:fade={{ duration: 800 }}>
    <h1 class="display-4 fw-bold mb-3 bubble-title">AxelBase <span style="color: var(--accent-gold)">Insights</span></h1>
    <p class="subtitle mx-auto">
      Practical articles and deep dives into accurate volume conversion. 
      Fully private calculations, performed right in your browser.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, delay: i * 100, duration: 800 }}>
        <a href="{base}{post.href}" class="bubble-card post-card h-100">
          <div class="card-body p-4 d-flex flex-column">
            <span class="category-tag mb-3">{post.tag}</span>
            <h2 class="post-title mb-3">{post.title}</h2>
            <p class="post-description flex-grow-1">{post.description}</p>
            <div class="read-more mt-3">
              Read Article <span>→</span>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .blog-container {
    padding-top: 4rem;
    padding-bottom: 6rem;
  }

  .bubble-title {
    letter-spacing: -1.5px;
    color: var(--brand-charcoal);
  }

  .subtitle {
    font-size: 1.1rem;
    color: #666;
    max-width: 600px;
    line-height: 1.6;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
    gap: 2rem;
  }

  .post-card {
    text-decoration: none;
    display: block;
    color: inherit;
    border: none;
    /* Uses the .bubble-card class from app.css, but we'll add specifics here */
  }

  .category-tag {
    display: inline-block;
    background: var(--oyster-dark);
    color: var(--brand-charcoal);
    padding: 4px 12px;
    border-radius: 50px;
    font-size: 0.75rem;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    width: fit-content;
  }

  .post-title {
    font-size: 1.4rem;
    font-weight: 700;
    color: var(--brand-charcoal);
    line-height: 1.3;
    transition: var(--transition-smooth);
  }

  .post-card:hover .post-title {
    color: var(--accent-gold);
  }

  .post-description {
    font-size: 0.95rem;
    color: #555;
    line-height: 1.5;
  }

  .read-more {
    font-weight: 700;
    font-size: 0.9rem;
    color: var(--brand-charcoal);
    text-transform: uppercase;
    letter-spacing: 1px;
    display: flex;
    align-items: center;
    gap: 5px;
  }

  .read-more span {
    transition: transform 0.3s ease;
  }

  .post-card:hover .read-more span {
    transform: translateX(8px);
  }

  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>