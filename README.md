<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MRI Parts Hub — Advanced Listings Filter</title>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
  <!-- Font Awesome 6 (free icons) -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <style>
    /* ========== RESET & BASE ========== */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background: #ffffff;
      color: #1e293b;
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    button {
      font-family: inherit;
      cursor: pointer;
      border: none;
      background: none;
    }

    /* ========== VARIABLES ========== */
    :root {
      --primary: #0a5c7e;        /* deep medical teal */
      --primary-light: #e6f0f5;
      --primary-hover: #084a65;
      --accent: #1e88a8;
      --text-main: #1e293b;
      --text-muted: #64748b;
      --border: #e2e8f0;
      --border-light: #f1f5f9;
      --bg-subtle: #f8fafc;
      --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.03);
      --shadow-md: 0 4px 12px rgba(0, 0, 0, 0.06);
      --shadow-lg: 0 8px 24px rgba(0, 0, 0, 0.08);
      --radius: 10px;
      --radius-sm: 6px;
    }

    /* ========== TOP BAR (placeholder for site header) ========== */
    .top-bar {
      background: #ffffff;
      border-bottom: 1px solid var(--border);
      padding: 12px 24px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: var(--shadow-sm);
    }

    .logo {
      font-size: 1.5rem;
      font-weight: 700;
      color: var(--primary);
      letter-spacing: -0.02em;
    }

    .logo span {
      color: var(--accent);
    }

    .top-nav {
      display: flex;
      gap: 28px;
      font-size: 0.9rem;
      font-weight: 500;
      color: var(--text-muted);
    }

    .top-nav a:hover {
      color: var(--primary);
    }

    .top-actions {
      display: flex;
      gap: 16px;
      align-items: center;
    }

    .btn-outline {
      padding: 8px 16px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      font-size: 0.85rem;
      font-weight: 500;
      color: var(--text-main);
      background: #fff;
      transition: all 0.15s;
    }

    .btn-outline:hover {
      border-color: var(--primary);
      color: var(--primary);
    }

    .btn-primary {
      padding: 8px 18px;
      background: var(--primary);
      color: #fff;
      border-radius: var(--radius-sm);
      font-size: 0.85rem;
      font-weight: 600;
      transition: background 0.15s;
    }

    .btn-primary:hover {
      background: var(--primary-hover);
    }

    /* ========== MAIN LAYOUT ========== */
    .page-wrapper {
      max-width: 1440px;
      margin: 0 auto;
      padding: 28px 24px 60px;
    }

    /* ========== PAGE HEADER ========== */
    .page-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 24px;
      gap: 16px;
    }

    .page-header h1 {
      font-size: 1.8rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: var(--text-main);
    }

    .page-header h1 small {
      font-size: 0.9rem;
      font-weight: 400;
      color: var(--text-muted);
      margin-left: 8px;
    }

    .results-meta {
      display: flex;
      align-items: center;
      gap: 20px;
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    .results-meta strong {
      color: var(--text-main);
      font-weight: 600;
    }

    /* ========== SEARCH BAR ========== */
    .search-container {
      position: relative;
      margin-bottom: 24px;
    }

    .search-bar {
      display: flex;
      align-items: center;
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 0 18px;
      height: 52px;
      box-shadow: var(--shadow-sm);
      transition: border-color 0.15s, box-shadow 0.15s;
    }

    .search-bar:focus-within {
      border-color: var(--primary);
      box-shadow: 0 0 0 3px rgba(10, 92, 126, 0.12);
    }

    .search-bar i {
      color: var(--text-muted);
      font-size: 1.1rem;
      margin-right: 12px;
    }

    .search-bar input {
      flex: 1;
      border: none;
      outline: none;
      font-size: 1rem;
      font-family: inherit;
      color: var(--text-main);
      background: transparent;
    }

    .search-bar input::placeholder {
      color: #94a3b8;
    }

    .search-bar .search-btn {
      background: var(--primary);
      color: #fff;
      border-radius: 8px;
      padding: 8px 22px;
      font-weight: 600;
      font-size: 0.9rem;
      margin-left: 12px;
      transition: background 0.15s;
    }

    .search-bar .search-btn:hover {
      background: var(--primary-hover);
    }

    /* ========== FILTER + RESULTS GRID ========== */
    .listings-layout {
      display: grid;
      grid-template-columns: 280px 1fr;
      gap: 32px;
      align-items: start;
    }

    /* ========== SIDEBAR FILTERS ========== */
    .filter-sidebar {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 0;
      box-shadow: var(--shadow-sm);
      position: sticky;
      top: 80px;
      max-height: calc(100vh - 100px);
      overflow-y: auto;
      scrollbar-width: thin;
    }

    .filter-sidebar::-webkit-scrollbar {
      width: 5px;
    }

    .filter-sidebar::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 10px;
    }

    .filter-header {
      padding: 18px 20px 12px;
      border-bottom: 1px solid var(--border-light);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .filter-header h3 {
      font-size: 0.95rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-muted);
    }

    .filter-header .clear-all {
      font-size: 0.8rem;
      color: var(--primary);
      font-weight: 600;
      cursor: pointer;
    }

    .filter-header .clear-all:hover {
      text-decoration: underline;
    }

    /* Filter group accordion */
    .filter-group {
      border-bottom: 1px solid var(--border-light);
    }

    .filter-group:last-child {
      border-bottom: none;
    }

    .filter-group-header {
      padding: 14px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      cursor: pointer;
      user-select: none;
      transition: background 0.1s;
    }

    .filter-group-header:hover {
      background: var(--bg-subtle);
    }

    .filter-group-header h4 {
      font-size: 0.9rem;
      font-weight: 600;
      color: var(--text-main);
    }

    .filter-group-header i {
      font-size: 0.75rem;
      color: var(--text-muted);
      transition: transform 0.2s;
    }

    .filter-group.open .filter-group-header i {
      transform: rotate(180deg);
    }

    .filter-group-content {
      display: none;
      padding: 0 20px 18px;
    }

    .filter-group.open .filter-group-content {
      display: block;
    }

    /* Checkbox option */
    .filter-option {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 7px 0;
      font-size: 0.85rem;
      color: var(--text-main);
      cursor: pointer;
    }

    .filter-option:hover {
      color: var(--primary);
    }

    .filter-option label {
      display: flex;
      align-items: center;
      gap: 8px;
      cursor: pointer;
      flex: 1;
    }

    .filter-option input[type="checkbox"] {
      accent-color: var(--primary);
      width: 16px;
      height: 16px;
      cursor: pointer;
    }

    .filter-count {
      font-size: 0.78rem;
      color: var(--text-muted);
      background: var(--bg-subtle);
      padding: 2px 8px;
      border-radius: 12px;
      font-weight: 500;
      min-width: 26px;
      text-align: center;
    }

    /* Price inputs */
    .price-inputs {
      display: flex;
      gap: 10px;
      align-items: center;
      margin-top: 8px;
    }

    .price-inputs input {
      width: 100%;
      padding: 8px 10px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      font-size: 0.85rem;
      font-family: inherit;
      outline: none;
    }

    .price-inputs input:focus {
      border-color: var(--primary);
    }

    .price-inputs span {
      color: var(--text-muted);
      font-size: 0.85rem;
    }

    .currency-select {
      margin-top: 10px;
      width: 100%;
      padding: 8px 10px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      font-size: 0.85rem;
      font-family: inherit;
      background: #fff;
      outline: none;
    }

    /* Searchable dropdown (simplified visual) */
    .dropdown-search {
      position: relative;
      margin-bottom: 8px;
    }

    .dropdown-search input {
      width: 100%;
      padding: 8px 12px 8px 34px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      font-size: 0.85rem;
      font-family: inherit;
      outline: none;
      background: #fff;
    }

    .dropdown-search input:focus {
      border-color: var(--primary);
    }

    .dropdown-search i {
      position: absolute;
      left: 12px;
      top: 50%;
      transform: translateY(-50%);
      color: var(--text-muted);
      font-size: 0.8rem;
    }

    /* Selected filter chips */
    .selected-filters {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 20px;
    }

    .filter-chip {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      background: var(--primary-light);
      color: var(--primary);
      padding: 5px 10px;
      border-radius: 20px;
      font-size: 0.8rem;
      font-weight: 500;
    }

    .filter-chip button {
      color: var(--primary);
      font-size: 0.9rem;
      line-height: 1;
      padding: 0 2px;
    }

    .filter-chip button:hover {
      color: #b91c1c;
    }

    /* ========== RESULTS AREA ========== */
    .results-area {
      min-width: 0;
    }

    .results-toolbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 20px;
      gap: 12px;
    }

    .results-toolbar .sort-select {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .results-toolbar .sort-select select {
      padding: 7px 12px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      font-size: 0.85rem;
      font-family: inherit;
      background: #fff;
      outline: none;
      cursor: pointer;
    }

    .results-toolbar .per-page {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .results-toolbar .per-page select {
      padding: 6px 10px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      font-size: 0.85rem;
      font-family: inherit;
      background: #fff;
      outline: none;
      cursor: pointer;
    }

    /* Product grid */
    .product-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }

    /* Product card */
    .product-card {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      transition: box-shadow 0.2s, transform 0.15s;
      display: flex;
      flex-direction: column;
      position: relative;
    }

    .product-card:hover {
      box-shadow: var(--shadow-md);
      transform: translateY(-2px);
    }

    .product-card .card-image {
      aspect-ratio: 4/3;
      background: var(--bg-subtle);
      display: flex;
      align-items: center;
      justify-content: center;
      color: #cbd5e1;
      font-size: 2.4rem;
      position: relative;
      overflow: hidden;
    }

    .product-card .card-image img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .wishlist-btn {
      position: absolute;
      top: 10px;
      right: 10px;
      width: 32px;
      height: 32px;
      background: rgba(255, 255, 255, 0.9);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: var(--shadow-sm);
      color: var(--text-muted);
      font-size: 0.9rem;
      transition: color 0.15s, background 0.15s;
    }

    .wishlist-btn:hover {
      color: #ef4444;
      background: #fff;
    }

    .card-body {
      padding: 16px 16px 14px;
      flex: 1;
      display: flex;
      flex-direction: column;
    }

    .card-brand {
      font-size: 0.72rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--primary);
      margin-bottom: 4px;
    }

    .card-title {
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--text-main);
      margin-bottom: 8px;
      line-height: 1.35;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .card-specs {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 10px;
    }

    .spec-tag {
      font-size: 0.72rem;
      font-weight: 500;
      color: var(--text-muted);
      background: var(--bg-subtle);
      padding: 3px 8px;
      border-radius: 4px;
    }

    .spec-tag.oem {
      background: #f1f5f9;
      color: #475569;
      font-family: monospace;
    }

    .card-location {
      font-size: 0.78rem;
      color: var(--text-muted);
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      gap: 4px;
    }

    .card-price {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--text-main);
      margin-bottom: 12px;
    }

    .card-price .quote {
      font-size: 0.85rem;
      font-weight: 500;
      color: var(--primary);
    }

    .card-actions {
      display: flex;
      gap: 8px;
      margin-top: auto;
    }

    .card-actions .btn-contact {
      flex: 1;
      padding: 9px 0;
      background: var(--primary);
      color: #fff;
      border-radius: var(--radius-sm);
      font-size: 0.82rem;
      font-weight: 600;
      text-align: center;
      transition: background 0.15s;
    }

    .card-actions .btn-contact:hover {
      background: var(--primary-hover);
    }

    .card-actions .btn-wishlist-card {
      width: 38px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--text-muted);
      font-size: 0.9rem;
      transition: all 0.15s;
    }

    .card-actions .btn-wishlist-card:hover {
      border-color: #ef4444;
      color: #ef4444;
    }

    /* ========== PAGINATION ========== */
    .pagination {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 6px;
      margin-top: 36px;
    }

    .pagination button {
      min-width: 36px;
      height: 36px;
      padding: 0 10px;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      font-size: 0.85rem;
      font-weight: 500;
      color: var(--text-main);
      background: #fff;
      transition: all 0.15s;
    }

    .pagination button:hover:not(:disabled) {
      border-color: var(--primary);
      color: var(--primary);
    }

    .pagination button.active {
      background: var(--primary);
      color: #fff;
      border-color: var(--primary);
    }

    .pagination button:disabled {
      opacity: 0.4;
      cursor: not-allowed;
    }

    /* ========== NO RESULTS ========== */
    .no-results {
      text-align: center;
      padding: 60px 20px;
      background: var(--bg-subtle);
      border-radius: var(--radius);
      border: 1px dashed var(--border);
    }

    .no-results i {
      font-size: 3rem;
      color: #cbd5e1;
      margin-bottom: 16px;
    }

    .no-results h3 {
      font-size: 1.2rem;
      font-weight: 600;
      margin-bottom: 8px;
    }

    .no-results p {
      color: var(--text-muted);
      font-size: 0.9rem;
      margin-bottom: 20px;
    }

    .no-results .btn-primary {
      display: inline-block;
      padding: 10px 24px;
    }

    /* ========== MOBILE FILTER DRAWER ========== */
    .mobile-filter-btn {
      display: none;
      align-items: center;
      gap: 8px;
      background: #fff;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 10px 16px;
      font-size: 0.85rem;
      font-weight: 600;
      color: var(--text-main);
      box-shadow: var(--shadow-sm);
      margin-bottom: 16px;
    }

    .mobile-filter-btn .badge {
      background: var(--primary);
      color: #fff;
      font-size: 0.7rem;
      padding: 2px 7px;
      border-radius: 12px;
      font-weight: 600;
    }

    .filter-drawer-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.5);
      z-index: 200;
      backdrop-filter: blur(2px);
    }

    .filter-drawer {
      position: fixed;
      top: 0;
      right: -360px;
      width: 340px;
      max-width: 90vw;
      height: 100vh;
      background: #fff;
      z-index: 201;
      transition: right 0.3s ease;
      display: flex;
      flex-direction: column;
      box-shadow: -4px 0 24px rgba(0, 0, 0, 0.1);
    }

    .filter-drawer.open {
      right: 0;
    }

    .filter-drawer-header {
      padding: 18px 20px;
      border-bottom: 1px solid var(--border);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .filter-drawer-header h3 {
      font-size: 1.05rem;
      font-weight: 700;
    }

    .filter-drawer-header button {
      font-size: 1.2rem;
      color: var(--text-muted);
    }

    .filter-drawer-body {
      flex: 1;
      overflow-y: auto;
      padding: 0;
    }

    .filter-drawer-footer {
      padding: 16px 20px;
      border-top: 1px solid var(--border);
      display: flex;
      gap: 10px;
    }

    .filter-drawer-footer button {
      flex: 1;
      padding: 11px 0;
      border-radius: var(--radius-sm);
      font-size: 0.85rem;
      font-weight: 600;
    }

    .filter-drawer-footer .btn-clear {
      background: #fff;
      border: 1px solid var(--border);
      color: var(--text-main);
    }

    .filter-drawer-footer .btn-apply {
      background: var(--primary);
      color: #fff;
    }

    /* ========== RESPONSIVE ========== */
    @media (max-width: 1100px) {
      .product-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 900px) {
      .listings-layout {
        grid-template-columns: 1fr;
      }

      .filter-sidebar {
        display: none;
      }

      .mobile-filter-btn {
        display: inline-flex;
      }
    }

    @media (max-width: 600px) {
      .page-wrapper {
        padding: 18px 14px 50px;
      }

      .top-bar {
        padding: 10px 14px;
      }

      .top-nav {
        display: none;
      }

      .page-header h1 {
        font-size: 1.35rem;
      }

      .product-grid {
        grid-template-columns: 1fr;
      }

      .search-bar {
        height: 46px;
        padding: 0 12px;
      }

      .search-bar .search-btn {
        padding: 6px 14px;
        font-size: 0.8rem;
      }

      .results-toolbar {
        flex-direction: column;
        align-items: flex-start;
      }
    }

    /* Utility */
    .sr-only {
      position: absolute;
      width: 1px;
      height: 1px;
      overflow: hidden;
      clip: rect(0, 0, 0, 0);
    }
  </style>
</head>
<body>

  <!-- ========== TOP BAR (placeholder header) ========== -->
  <header class="top-bar">
    <a href="#" class="logo">MRI<span>PartsHub</span></a>
    <nav class="top-nav">
      <a href="#">Browse</a>
      <a href="#">Sell</a>
      <a href="#">Services</a>
      <a href="#">About</a>
    </nav>
    <div class="top-actions">
      <button class="btn-outline"><i class="far fa-heart"></i> Wishlist</button>
      <button class="btn-primary">Sign In</button>
    </div>
  </header>

  <!-- ========== MAIN PAGE ========== -->
  <main class="page-wrapper">

    <!-- Page header -->
    <div class="page-header">
      <h1>MRI &amp; CT Equipment <small>120,500+ listings</small></h1>
      <div class="results-meta">
        <span><strong id="resultCount">1,248</strong> results</span>
        <span><i class="far fa-clock"></i> Updated just now</span>
      </div>
    </div>

    <!-- Search bar -->
    <div class="search-container">
      <div class="search-bar">
        <i class="fas fa-search"></i>
        <input type="text" placeholder="Search by product name, OEM part number, manufacturer, model, SKU…" aria-label="Search listings">
        <button class="search-btn">Search</button>
      </div>
    </div>

    <!-- Mobile filter button -->
    <button class="mobile-filter-btn" id="mobileFilterBtn">
      <i class="fas fa-sliders-h"></i> Filters
      <span class="badge" id="mobileFilterCount">3</span>
    </button>

    <!-- Selected filter chips -->
    <div class="selected-filters" id="selectedFilters">
      <span class="filter-chip">GE Healthcare <button aria-label="Remove filter">×</button></span>
      <span class="filter-chip">MRI Coils <button aria-label="Remove filter">×</button></span>
      <span class="filter-chip">1.5T <button aria-label="Remove filter">×</button></span>
      <span class="filter-chip">Refurbished <button aria-label="Remove filter">×</button></span>
      <span class="filter-chip">USA <button aria-label="Remove filter">×</button></span>
    </div>

    <!-- ========== LAYOUT: SIDEBAR + RESULTS ========== -->
    <div class="listings-layout">

      <!-- ===== FILTER SIDEBAR (DESKTOP) ===== -->
      <aside class="filter-sidebar" id="filterSidebar">
        <div class="filter-header">
          <h3><i class="fas fa-sliders-h" style="margin-right:6px;"></i> Filters</h3>
          <span class="clear-all" id="clearAllDesktop">Clear All</span>
        </div>

        <!-- Category -->
        <div class="filter-group open">
          <div class="filter-group-header">
            <h4>Equipment Category</h4>
            <i class="fas fa-chevron-down"></i>
          </div>
          <div class="filter-group-content">
            <div class="filter-option"><label><input type="checkbox" checked> MRI Coils</label><span class="filter-count">84</span></div>
            <div class="filter-option"><label><input type="checkbox"> MRI RF Amplifiers</label><span class="filter-count">32</span></div>
            <div class="filter-option"><label><input type="checkbox"> MRI Gradient Amplifiers</label><span class="filter-count">18</span></div>
            <div class="filter-option"><label><input type="checkbox"> MRI Magnets</label><span class="filter-count">12</span></div>
            <div class="filter-option"><label><input type="checkbox"> MRI Cold Heads</label><span class="filter-count">27</span></div>
            <div class="filter-option"><label><input type="checkbox"> CT Tubes</label><span class="filter-count">41</span></div>
            <div class="filter-option"><label><input type="checkbox"> CT Parts &amp; Accessories</label><span class="filter-count">95</span></div>
          </div>
        </div>

        <!-- Manufacturer -->
        <div class="filter-group open">
          <div class="filter-group-header">
            <h4>Manufacturer / Brand</h4>
            <i class="fas fa-chevron-down"></i>
          </div>
          <div class="filter-group-content">
            <div class="dropdown-search">
              <i class="fas fa-search"></i>
              <input type="text" placeholder="Search manufacturers…">
            </div>
            <div class="filter-option"><label><input type="checkbox" checked> GE Healthcare</label><span class="filter-count">142</span></div>
            <div class="filter-option"><label><input type="checkbox"> Siemens Healthineers</label><span class="filter-count">98</span></div>
            <div class="filter-option"><label><input type="checkbox"> Philips</label><span class="filter-count">76</span></div>
            <div class="filter-option"><label><input type="checkbox"> Canon Medical</label><span class="filter-count">54</span></div>
            <div class="filter-option"><label><input type="checkbox"> Toshiba</label><span class="filter-count">33</span></div>
            <div class="filter-option"><label><input type="checkbox"> Hitachi</label><span class="filter-count">21</span></div>
          </div>
        </div>

        <!-- Model -->
        <div class="filter-group">
          <div class="filter-group-header">
            <h4>Equipment Model</h4>
            <i class="fas fa-chevron-down"></i>
          </div>
          <div class="filter-group-content">
            <div class="dropdown-search">
              <i class="fas fa-search"></i>
              <input type="text" placeholder="Search models…">
            </div>
            <div class="filter-option"><label><input type="checkbox"> SIGNA Explorer 1.5T</label><span class="filter-count">18</span></div>
            <div class="filter-option"><label><input type="checkbox"> SIGNA Artist 1.5T</label><span class="filter-count">14</span></div>
            <div class="filter-option"><label><input type="checkbox"> SIGNA Premier 3.0T</label><span class="filter-count">9</span></div>
            <div class="filter-option"><label><input type="checkbox"> Discovery MR750</label><span class="filter-count">7</span></div>
          </div>
        </div>

        <!-- MRI Field Strength -->
        <div class="filter-group open">
          <div class="filter-group-header">
            <h4>MRI Field Strength</h4>
            <i class="fas fa-chevron-down"></i>
          </div>
          <div class="filter-group-content">
            <div class="filter-option"><label><input type="checkbox"> 0.2T</label><span class="filter-count">4</span></div>
            <div class="filter-option"><label><input type="checkbox"> 0.3T</label><span class="filter-count">7</span></div>
            <div class="filter-option"><label><input type="checkbox"> 0.5T</label><span class="filter-count">11</span></div>
            <div class="filter-option"><label><input type="checkbox"> 1.0T</label><span class="filter-count">8</span></div>
            <div class="filter-option"><label><input type="checkbox" checked> 1.5T</label><span class="filter-count">63</span></div>
            <div class="filter-option"><label><input type="checkbox"> 3.0T</label><span class="filter-count">29</span></div>
            <div class="filter-option"><label><input type="checkbox"> 7.0T</label><span class="filter-count">3</span></div>
          </div>
        </div>

        <!-- Condition -->
        <div class="filter-group open">
          <div class="filter-group-header">
            <h4>Product Condition</h4>
            <i class="fas fa-chevron-down"></i>
          </div>
          <div class="filter-group-content">
            <div class="filter-option"><label><input type="checkbox"> Brand New</label><span class="filter-count">210</span></div>
            <div class="filter-option"><label><input type="checkbox"> New Other</label><span class="filter-count">45</span></div>
            <div class="filter-option"><label><input type="checkbox" checked> Refurbished</label><span class="filter-count">88</span></div>
            <div class="filter-option"><label><input type="checkbox"> Professionally Tested</label><span class="filter-count">62</span></div>
            <div class="filter-option"><label><input type="checkbox"> Used</label><span class="filter-count">121</span></div>
            <div class="filter-option"><label><input type="checkbox"> For Parts / Repair</label><span class="filter-count">34</span></div>
          </div>
        </div>

        <!-- Price -->
        <div class="filter-group">
          <div class="filter-group-header">
            <h4>Price</h4>
            <i class="fas fa-chevron-down"></i>
          </div>
          <div class="filter-group-content">
            <div class="price-inputs">
              <input type="number" placeholder="Min" aria-label="Minimum price">
              <span>—</span>
              <input type="number" placeholder="Max" aria-label="Maximum price">
            </div>
            <select class="currency-select" aria-label="Currency">
              <option>USD ($)</option>
              <option>EUR (€)</option>
              <option>GBP (£)</option>
            </select>
            <div class="filter-option" style="margin-top:10px;"><label><input type="checkbox"> Negotiable price</label></div>
            <div class="filter-option"><label><input type="checkbox"> Request a Quote</label></div>
            <div class="filter-option"><label><input type="checkbox"> Contact for Pricing</label></div>
          </div>
        </div>

        <!-- Location -->
        <div class="filter-group">
          <div class="filter-group-header">
            <h4>Location</h4>
            <i class="fas fa-chevron-down"></i>
          </div>
          <div class="filter-group-content">
            <div class="filter-option"><label><input type="checkbox" checked> USA</label><span class="filter-count">312</span></div>
            <div class="filter-option"><label><input type="checkbox"> Germany</label><span class="filter-count">87</span></div>
            <div class="filter-option"><label><input type="checkbox"> United Kingdom</label><span class="filter-count">64</span></div>
            <div class="filter-option"><label><input type="checkbox"> Canada</label><span class="filter-count">41</span></div>
            <div class="filter-option"><label><input type="checkbox"> Japan</label><span class="filter-count">29</span></div>
            <div class="filter-option"><label><input type="checkbox"> Worldwide Shipping</label><span class="filter-count">156</span></div>
          </div>
        </div>

        <!-- Listing Type -->
        <div class="filter-group">
          <div class="filter-group-header">
            <h4>Listing Type</h4>
            <i class="fas fa-chevron-down"></i>
          </div>
          <div class="filter-group-content">
            <div class="filter-option"><label><input type="checkbox"> For Sale</label><span class="filter-count">1,102</span></div>
            <div class="filter-option"><label><input type="checkbox"> Wanted / Looking to Buy</label><span class="filter-count">87</span></div>
            <div class="filter-option"><label><input type="checkbox"> Auction</label><span class="filter-count">12</span></div>
          </div>
        </div>

        <!-- Availability -->
        <div class="filter-group">
          <div class="filter-group-header">
            <h4>Availability</h4>
            <i class="fas fa-chevron-down"></i>
          </div>
          <div class="filter-group-content">
            <div class="filter-option"><label><input type="checkbox"> Available</label><span class="filter-count">1,045</span></div>
            <div class="filter-option"><label><input type="checkbox"> In Stock</label><span class="filter-count">876</span></div>
            <div class="filter-option"><label><input type="checkbox"> Made to Order</label><span class="filter-count">45</span></div>
            <div class="filter-option"><label><input type="checkbox"> Contact Seller</label><span class="filter-count">122</span></div>
          </div>
        </div>
      </aside>

      <!-- ===== RESULTS AREA ===== -->
      <section class="results-area">

        <!-- Toolbar: sort + per page -->
        <div class="results-toolbar">
          <div class="sort-select">
            <label for="sortBy">Sort by:</label>
            <select id="sortBy">
              <option>Relevance</option>
              <option>Recently Added</option>
              <option>Oldest First</option>
              <option>Price: Low to High</option>
              <option>Price: High to Low</option>
              <option>Product Name: A–Z</option>
              <option>Most Viewed</option>
            </select>
          </div>
          <div class="per-page">
            <label for="perPage">Show:</label>
            <select id="perPage">
              <option>12</option>
              <option selected>24</option>
              <option>48</option>
              <option>96</option>
            </select>
          </div>
        </div>

        <!-- Product grid -->
        <div class="product-grid" id="productGrid">

          <!-- Card 1 -->
          <article class="product-card">
            <div class="card-image">
              <i class="fas fa-microscope"></i>
              <button class="wishlist-btn" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
            </div>
            <div class="card-body">
              <div class="card-brand">GE Healthcare</div>
              <h3 class="card-title">8-Channel High-Resolution Knee Coil for SIGNA 1.5T</h3>
              <div class="card-specs">
                <span class="spec-tag">MRI Coils</span>
                <span class="spec-tag">1.5T</span>
                <span class="spec-tag">Refurbished</span>
                <span class="spec-tag oem">OEM: 2345678-1</span>
              </div>
              <div class="card-location"><i class="fas fa-map-marker-alt"></i> Houston, TX, USA</div>
              <div class="card-price">$4,250 <span style="font-weight:400;font-size:0.8rem;color:var(--text-muted);">USD</span></div>
              <div class="card-actions">
                <button class="btn-contact">Contact Seller</button>
                <button class="btn-wishlist-card" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
              </div>
            </div>
          </article>

          <!-- Card 2 -->
          <article class="product-card">
            <div class="card-image">
              <i class="fas fa-bolt"></i>
              <button class="wishlist-btn" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
            </div>
            <div class="card-body">
              <div class="card-brand">Siemens Healthineers</div>
              <h3 class="card-title">RF Amplifier 4kW for Magnetom Avanto 1.5T</h3>
              <div class="card-specs">
                <span class="spec-tag">MRI RF Amplifiers</span>
                <span class="spec-tag">1.5T</span>
                <span class="spec-tag">Professionally Tested</span>
                <span class="spec-tag oem">OEM: 10123456</span>
              </div>
              <div class="card-location"><i class="fas fa-map-marker-alt"></i> Munich, Germany</div>
              <div class="card-price"><span class="quote">Request Quote</span></div>
              <div class="card-actions">
                <button class="btn-contact">Contact Seller</button>
                <button class="btn-wishlist-card" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
              </div>
            </div>
          </article>

          <!-- Card 3 -->
          <article class="product-card">
            <div class="card-image">
              <i class="fas fa-fan"></i>
              <button class="wishlist-btn" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
            </div>
            <div class="card-body">
              <div class="card-brand">Philips</div>
              <h3 class="card-title">Cold Head Replacement for Achieva 3.0T</h3>
              <div class="card-specs">
                <span class="spec-tag">MRI Cold Heads</span>
                <span class="spec-tag">3.0T</span>
                <span class="spec-tag">Brand New</span>
              </div>
              <div class="card-location"><i class="fas fa-map-marker-alt"></i> Amsterdam, Netherlands</div>
              <div class="card-price">$8,900 <span style="font-weight:400;font-size:0.8rem;color:var(--text-muted);">USD</span></div>
              <div class="card-actions">
                <button class="btn-contact">Contact Seller</button>
                <button class="btn-wishlist-card" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
              </div>
            </div>
          </article>

          <!-- Card 4 -->
          <article class="product-card">
            <div class="card-image">
              <i class="fas fa-circle-notch"></i>
              <button class="wishlist-btn" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
            </div>
            <div class="card-body">
              <div class="card-brand">Canon Medical</div>
              <h3 class="card-title">CT Tube Assembly for Aquilion ONE</h3>
              <div class="card-specs">
                <span class="spec-tag">CT Tubes</span>
                <span class="spec-tag">Used</span>
                <span class="spec-tag oem">OEM: CT-9012</span>
              </div>
              <div class="card-location"><i class="fas fa-map-marker-alt"></i> Tokyo, Japan</div>
              <div class="card-price">$12,500 <span style="font-weight:400;font-size:0.8rem;color:var(--text-muted);">USD</span></div>
              <div class="card-actions">
                <button class="btn-contact">Contact Seller</button>
                <button class="btn-wishlist-card" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
              </div>
            </div>
          </article>

          <!-- Card 5 -->
          <article class="product-card">
            <div class="card-image">
              <i class="fas fa-microscope"></i>
              <button class="wishlist-btn" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
            </div>
            <div class="card-body">
              <div class="card-brand">GE Healthcare</div>
              <h3 class="card-title">Head Coil 8-Channel for SIGNA Artist 1.5T</h3>
              <div class="card-specs">
                <span class="spec-tag">MRI Coils</span>
                <span class="spec-tag">1.5T</span>
                <span class="spec-tag">Refurbished</span>
              </div>
              <div class="card-location"><i class="fas fa-map-marker-alt"></i> Chicago, IL, USA</div>
              <div class="card-price">$3,800 <span style="font-weight:400;font-size:0.8rem;color:var(--text-muted);">USD</span></div>
              <div class="card-actions">
                <button class="btn-contact">Contact Seller</button>
                <button class="btn-wishlist-card" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
              </div>
            </div>
          </article>

          <!-- Card 6 -->
          <article class="product-card">
            <div class="card-image">
              <i class="fas fa-temperature-low"></i>
              <button class="wishlist-btn" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
            </div>
            <div class="card-body">
              <div class="card-brand">Siemens Healthineers</div>
              <h3 class="card-title">Gradient Amplifier for Magnetom Skyra 3.0T</h3>
              <div class="card-specs">
                <span class="spec-tag">MRI Gradient Amplifiers</span>
                <span class="spec-tag">3.0T</span>
                <span class="spec-tag">Professionally Tested</span>
                <span class="spec-tag oem">OEM: 10234567</span>
              </div>
              <div class="card-location"><i class="fas fa-map-marker-alt"></i> Berlin, Germany</div>
              <div class="card-price"><span class="quote">Contact for Pricing</span></div>
              <div class="card-actions">
                <button class="btn-contact">Contact Seller</button>
                <button class="btn-wishlist-card" aria-label="Add to wishlist"><i class="far fa-heart"></i></button>
              </div>
            </div>
          </article>

        </div>

        <!-- Pagination -->
        <div class="pagination">
          <button disabled><i class="fas fa-chevron-left"></i></button>
          <button class="active">1</button>
          <button>2</button>
          <button>3</button>
          <button>…</button>
          <button>52</button>
          <button><i class="fas fa-chevron-right"></i></button>
        </div>

      </section>
    </div>
  </main>

  <!-- ========== MOBILE FILTER DRAWER ========== -->
  <div class="filter-drawer-overlay" id="filterOverlay"></div>
  <aside class="filter-drawer" id="filterDrawer">
    <div class="filter-drawer-header">
      <h3>Filters</h3>
      <button id="closeDrawer" aria-label="Close filters"><i class="fas fa-times"></i></button>
    </div>
    <div class="filter-drawer-body">
      <!-- The drawer mirrors the sidebar; for brevity, we show a subset -->
      <div class="filter-group open">
        <div class="filter-group-header"><h4>Equipment Category</h4><i class="fas fa-chevron-down"></i></div>
        <div class="filter-group-content">
          <div class="filter-option"><label><input type="checkbox" checked> MRI Coils</label><span class="filter-count">84</span></div>
          <div class="filter-option"><label><input type="checkbox"> MRI RF Amplifiers</label><span class="filter-count">32</span></div>
          <div class="filter-option"><label><input type="checkbox"> CT Tubes</label><span class="filter-count">41</span></div>
        </div>
      </div>
      <div class="filter-group open">
        <div class="filter-group-header"><h4>Manufacturer</h4><i class="fas fa-chevron-down"></i></div>
        <div class="filter-group-content">
          <div class="filter-option"><label><input type="checkbox" checked> GE Healthcare</label><span class="filter-count">142</span></div>
          <div class="filter-option"><label><input type="checkbox"> Siemens Healthineers</label><span class="filter-count">98</span></div>
          <div class="filter-option"><label><input type="checkbox"> Philips</label><span class="filter-count">76</span></div>
        </div>
      </div>
      <div class="filter-group open">
        <div class="filter-group-header"><h4>MRI Field Strength</h4><i class="fas fa-chevron-down"></i></div>
        <div class="filter-group-content">
          <div class="filter-option"><label><input type="checkbox" checked> 1.5T</label><span class="filter-count">63</span></div>
          <div class="filter-option"><label><input type="checkbox"> 3.0T</label><span class="filter-count">29</span></div>
        </div>
      </div>
    </div>
    <div class="filter-drawer-footer">
      <button class="btn-clear" id="clearDrawer">Clear All</button>
      <button class="btn-apply" id="applyDrawer">Apply Filters</button>
    </div>
  </aside>

  <!-- ========== SCRIPTS ========== -->
  <script>
    (function() {
      // Accordion toggle
      document.querySelectorAll('.filter-group-header').forEach(header => {
        header.addEventListener('click', () => {
          const group = header.parentElement;
          group.classList.toggle('open');
        });
      });

      // Mobile drawer open/close
      const mobileBtn = document.getElementById('mobileFilterBtn');
      const drawer = document.getElementById('filterDrawer');
      const overlay = document.getElementById('filterOverlay');
      const closeBtn = document.getElementById('closeDrawer');

      function openDrawer() {
        drawer.classList.add('open');
        overlay.style.display = 'block';
        document.body.style.overflow = 'hidden';
      }

      function closeDrawer() {
        drawer.classList.remove('open');
        overlay.style.display = 'none';
        document.body.style.overflow = '';
      }

      mobileBtn.addEventListener('click', openDrawer);
      closeBtn.addEventListener('click', closeDrawer);
      overlay.addEventListener('click', closeDrawer);

      // Apply / clear in drawer
      document.getElementById('applyDrawer').addEventListener('click', () => {
        closeDrawer();
        // Here you would trigger filter application
      });

      document.getElementById('clearDrawer').addEventListener('click', () => {
        // Uncheck all checkboxes in drawer
        drawer.querySelectorAll('input[type="checkbox"]').forEach(cb => cb.checked = false);
        // Update filter count badge
        updateFilterCount();
      });

      // Clear all from desktop sidebar
      document.getElementById('clearAllDesktop').addEventListener('click', () => {
        document.querySelectorAll('#filterSidebar input[type="checkbox"]').forEach(cb => cb.checked = false);
        document.querySelectorAll('#filterSidebar input[type="number"]').forEach(inp => inp.value = '');
        updateFilterCount();
      });

      // Remove filter chip
      document.querySelectorAll('.filter-chip button').forEach(btn => {
        btn.addEventListener('click', (e) => {
          const chip = e.target.closest('.filter-chip');
          chip.remove();
          updateFilterCount();
        });
      });

      // Update mobile filter count badge (simulated)
      function updateFilterCount() {
        const checked = document.querySelectorAll('#filterSidebar input[type="checkbox"]:checked').length;
        document.getElementById('mobileFilterCount').textContent = checked;
      }

      // Initialize count
      updateFilterCount();

      // Simulate result count update when filters change (demo only)
      document.querySelectorAll('#filterSidebar input[type="checkbox"]').forEach(cb => {
        cb.addEventListener('change', () => {
          updateFilterCount();
          // In a real implementation, this would fetch updated results via AJAX
        });
      });

      // Smooth scroll for filter sidebar (optional)
      // Keep as is.
    })();
  </script>
</body>
</html>
