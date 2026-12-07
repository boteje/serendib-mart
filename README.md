:root {
  --primary: #165DFF;
  --primary-hover: #0E49DB;
  --primary-soft: #EEF4FF;
  --primary-border: #D6E4FF;
  --accent: #FF7D00;
  --accent-hover: #E56F00;
  --accent-soft: #FFF4E8;
  --bg-page: #FFFFFF;
  --bg-subtle: #F7F8FA;
  --bg-muted: #F0F2F5;
  --bg-footer: #0F172A;
  --border: #E5E7EB;
  --border-light: #EEF0F4;
  --text-primary: #111827;
  --text-secondary: #4B5563;
  --text-muted: #6B7280;
  --text-inverse: #FFFFFF;
  --success: #00B42A;
  --success-soft: #E8F8EC;
  --star: #F59E0B;
  --shadow-sm: 0 2px 8px rgba(17, 24, 39, 0.04);
  --shadow-md: 0 8px 24px rgba(17, 24, 39, 0.06);
  --shadow-lg: 0 18px 44px rgba(17, 24, 39, 0.12);
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 18px;
  --radius-xl: 24px;
  --radius-full: 9999px;
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --transition: 200ms cubic-bezier(0.22, 1, 0.36, 1);
  --container-max: 1240px;
}

*, *::before, *::after { box-sizing: border-box; }
html { scroll-behavior: smooth; -webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale; }
body { margin: 0; font-family: var(--font-sans); font-size: 15px; line-height: 1.6; color: var(--text-primary); background-color: var(--bg-page); overflow-x: hidden; }
img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }
button, input, select { font-family: inherit; }
button { cursor: pointer; }
[hidden] { display: none !important; }
:focus-visible { outline: 2px solid var(--primary); outline-offset: 2px; }
.sr-only { position: absolute; width: 1px; height: 1px; padding: 0; margin: -1px; overflow: hidden; clip: rect(0,0,0,0); white-space: nowrap; border: 0; }
.container { width: 100%; max-width: var(--container-max); margin: 0 auto; padding: 0 20px; }

.btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; font-weight: 600; font-size: 14px; line-height: 1; border-radius: var(--radius-md); border: 1px solid transparent; padding: 12px 20px; transition: transform var(--transition), background-color var(--transition), border-color var(--transition), box-shadow var(--transition), color var(--transition); }
.btn:active { transform: translateY(1px); }
.btn-lg { padding: 14px 26px; font-size: 15px; }
.btn-sm { padding: 10px 16px; font-size: 13px; }
.btn-full { width: 100%; padding: 14px 20px; }
.btn-primary { background-color: var(--primary); color: var(--text-inverse); box-shadow: 0 4px 12px rgba(22, 93, 255, 0.22); }
.btn-primary:hover { background-color: var(--primary-hover); }
.btn-accent { background-color: var(--accent); color: var(--text-inverse); box-shadow: 0 4px 14px rgba(255, 125, 0, 0.26); }
.btn-accent:hover { background-color: var(--accent-hover); transform: translateY(-1px); }
.btn-outline-primary { background-color: rgba(255, 255, 255, 0.92); color: var(--primary); border-color: var(--primary-border); }
.btn-outline-primary:hover { background-color: var(--primary-soft); border-color: var(--primary); }

.announcement-bar { background-color: var(--primary); color: var(--text-inverse); font-size: 13px; line-height: 1.4; }
.announcement-inner { display: flex; align-items: center; justify-content: center; position: relative; min-height: 40px; padding: 6px 36px 6px 20px; }
.announcement-text { margin: 0; display: flex; flex-wrap: wrap; align-items: center; justify-content: center; gap: 8px; text-align: center; }
.announcement-dot { opacity: 0.6; }
.promo-chip { background: rgba(255, 255, 255, 0.16); color: #FFFFFF; border: 1px solid rgba(255, 255, 255, 0.28); border-radius: var(--radius-full); padding: 2px 10px; font-size: 12px; }
.announcement-close { position: absolute; right: 16px; top: 50%; transform: translateY(-50%); background: transparent; border: none; color: rgba(255, 255, 255, 0.85); width: 28px; height: 28px; display: inline-flex; align-items: center; justify-content: center; border-radius: var(--radius-full); }

.site-header { position: sticky; top: 0; z-index: 40; background-color: rgba(255, 255, 255, 0.96); backdrop-filter: blur(12px); border-bottom: 1px solid var(--border-light); }
.header-inner { display: flex; align-items: center; justify-content: space-between; gap: 16px; height: 74px; }
.brand-logo { display: inline-flex; align-items: center; gap: 10px; flex-shrink: 0; }
.brand-mark { display: inline-flex; align-items: center; }
.brand-name { font-size: 20px; font-weight: 800; letter-spacing: -0.03em; color: var(--text-primary); }
.brand-name.text-white { color: #FFFFFF; }
.brand-accent { color: var(--primary); }
.site-footer .brand-accent { color: #6096FF; }
.main-nav { display: flex; align-items: center; gap: 24px; }
.nav-link { font-size: 14px; font-weight: 500; color: var(--text-secondary); padding: 6px 2px; position: relative; white-space: nowrap; }
.nav-link:hover, .nav-link.active { color: var(--primary); }
.nav-link.active::after { content: ''; position: absolute; left: 0; right: 0; bottom: -2px; height: 2px; border-radius: 2px; background-color: var(--primary); }

.header-search { position: relative; flex: 1; max-width: 310px; min-width: 180px; }
.header-search input, .mobile-search-wrap input { width: 100%; height: 40px; border-radius: var(--radius-full); border: 1px solid var(--border); background-color: var(--bg-subtle); padding: 0 36px 0 38px; font-size: 13.5px; color: var(--text-primary); }
.header-search input:focus, .mobile-search-wrap input:focus { outline: none; background-color: #FFFFFF; border-color: var(--primary); box-shadow: 0 0 0 3px rgba(22, 93, 255, 0.12); }
.search-icon { position: absolute; left: 13px; top: 50%; transform: translateY(-50%); color: var(--text-muted); pointer-events: none; }
.clear-search-btn { position: absolute; right: 10px; top: 50%; transform: translateY(-50%); width: 24px; height: 24px; border: none; background: var(--border); color: var(--text-secondary); border-radius: var(--radius-full); display: inline-flex; align-items: center; justify-content: center; }

.header-actions { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }
.icon-btn { position: relative; width: 40px; height: 40px; border-radius: var(--radius-md); border: 1px solid transparent; background-color: transparent; color: var(--text-primary); display: inline-flex; align-items: center; justify-content: center; }
.icon-btn:hover { background-color: var(--bg-subtle); color: var(--primary); }
.badge-dot { position: absolute; top: 4px; right: 4px; min-width: 17px; height: 17px; padding: 0 4px; border-radius: var(--radius-full); font-size: 11px; font-weight: 700; line-height: 17px; text-align: center; color: #FFFFFF; }
.badge-blue { background-color: var(--primary); }
.cart-btn { display: inline-flex; align-items: center; gap: 8px; height: 40px; padding: 0 14px; border-radius: var(--radius-md); border: 1px solid var(--border); background-color: #FFFFFF; color: var(--text-primary); font-weight: 600; font-size: 13.5px; }
.cart-btn:hover { border-color: var(--primary-border); background-color: var(--primary-soft); color: var(--primary); }
.badge-pill { min-width: 22px; height: 22px; padding: 0 6px; border-radius: var(--radius-full); background-color: var(--accent); color: #FFFFFF; font-size: 12px; font-weight: 700; line-height: 22px; text-align: center; font-variant-numeric: tabular-nums; }
.mobile-only { display: none; }
.mobile-nav { border-top: 1px solid var(--border-light); background-color: #FFFFFF; padding: 14px 0 18px; }
.mobile-search-wrap { position: relative; margin-bottom: 12px; }
.mobile-links { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 6px; }
.mobile-nav-link { padding: 10px 12px; border-radius: var(--radius-sm); font-size: 14px; font-weight: 500; color: var(--text-secondary); background-color: var(--bg-subtle); }

.hero-section { padding: 24px 0 16px; }
.hero-card { position: relative; border-radius: var(--radius-xl); overflow: hidden; background-color: #F4F7FC; border: 1px solid var(--border-light); box-shadow: var(--shadow-md); min-height: 490px; display: flex; align-items: center; }
.hero-bg-media { position: absolute; inset: 0; z-index: 0; }
.hero-bg-img { width: 100%; height: 100%; object-fit: cover; object-position: right center; }
.hero-scrim { position: absolute; inset: 0; background: linear-gradient(90deg, rgba(255,255,255,0.96) 0%, rgba(255,255,255,0.92) 45%, rgba(244,248,255,0.65) 68%, rgba(244,248,255,0.12) 100%); }
.hero-content { position: relative; z-index: 1; max-width: 600px; padding: 52px 48px; }
.hero-kicker { margin: 0 0 12px; font-size: 13px; font-weight: 600; letter-spacing: 0.06em; text-transform: uppercase; color: var(--primary); }
.hero-title { margin: 0 0 16px; font-size: clamp(30px, 4.2vw, 46px); font-weight: 800; line-height: 1.12; letter-spacing: -0.03em; color: var(--text-primary); }
.hero-subtitle { margin: 0 0 28px; font-size: 16px; line-height: 1.62; color: var(--text-secondary); max-width: 520px; }
.hero-cta-group { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; margin-bottom: 32px; }
.hero-metrics { display: flex; flex-wrap: wrap; align-items: center; gap: 20px; padding-top: 20px; border-top: 1px solid rgba(17, 24, 39, 0.08); }
.metric-item { display: flex; flex-direction: column; }
.metric-item strong { font-size: 17px; font-weight: 700; color: var(--text-primary); font-variant-numeric: tabular-nums; }
.metric-item span { font-size: 12.5px; color: var(--text-muted); }
.metric-divider { width: 1px; height: 28px; background-color: var(--border); }

.section { padding: 56px 0; }
.section-header { display: flex; align-items: flex-end; justify-content: space-between; gap: 16px; margin-bottom: 28px; flex-wrap: wrap; }
.section-header.centered { justify-content: center; text-align: center; }
.section-title { margin: 0 0 6px; font-size: clamp(22px, 2.5vw, 28px); font-weight: 700; letter-spacing: -0.025em; color: var(--text-primary); }
.section-subtitle { margin: 0; font-size: 14.5px; color: var(--text-muted); }
.section-link { display: inline-flex; align-items: center; gap: 4px; font-size: 14px; font-weight: 600; color: var(--primary); }

.categories-section { padding-top: 44px; padding-bottom: 24px; }
.categories-grid { display: grid; grid-template-columns: repeat(6, minmax(0, 1fr)); gap: 14px; }
.category-card { display: flex; flex-direction: column; align-items: center; text-align: center; padding: 20px 14px; border-radius: var(--radius-lg); border: 1px solid var(--border-light); background-color: var(--bg-page); box-shadow: var(--shadow-sm); transition: transform var(--transition), border-color var(--transition), box-shadow var(--transition); }
.category-card:hover { transform: translateY(-3px); border-color: var(--primary-border); box-shadow: var(--shadow-md); }
.category-icon { width: 48px; height: 48px; border-radius: var(--radius-md); background-color: var(--primary-soft); color: var(--primary); display: inline-flex; align-items: center; justify-content: center; margin-bottom: 12px; }
.category-card:hover .category-icon { background-color: var(--primary); color: #FFFFFF; }
.category-name { font-size: 14px; font-weight: 600; color: var(--text-primary); margin-bottom: 3px; }
.category-count { font-size: 12px; color: var(--text-muted); }

.products-controls { display: flex; flex-wrap: wrap; align-items: center; gap: 12px; min-width: 0; max-width: 100%; }
.filter-tabs { display: flex; align-items: center; gap: 6px; overflow-x: auto; min-width: 0; max-width: 100%; padding-bottom: 2px; scrollbar-width: none; }
.filter-tabs::-webkit-scrollbar { display: none; }
.filter-tab { border: 1px solid var(--border); background-color: var(--bg-page); color: var(--text-secondary); border-radius: var(--radius-full); padding: 8px 15px; font-size: 13px; font-weight: 500; white-space: nowrap; }
.filter-tab.active { background-color: var(--primary); border-color: var(--primary); color: #FFFFFF; font-weight: 600; }
.sort-select { height: 36px; border-radius: var(--radius-full); border: 1px solid var(--border); background-color: var(--bg-subtle); color: var(--text-primary); padding: 0 14px; font-size: 13px; font-weight: 500; }
.products-grid { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 20px; }
.product-card { display: flex; flex-direction: column; background-color: var(--bg-page); border: 1px solid var(--border-light); border-radius: var(--radius-lg); overflow: hidden; box-shadow: var(--shadow-sm); transition: transform var(--transition), box-shadow var(--transition), border-color var(--transition); }
.product-card:hover { transform: translateY(-4px); box-shadow: var(--shadow-md); border-color: var(--primary-border); }
.product-media { position: relative; aspect-ratio: 1 / 1; background-color: var(--bg-subtle); overflow: hidden; cursor: pointer; }
.product-media img { width: 100%; height: 100%; object-fit: cover; transition: transform 360ms cubic-bezier(0.22, 1, 0.36, 1); }
.product-card:hover .product-media img { transform: scale(1.04); }
.product-badge { position: absolute; top: 12px; left: 12px; padding: 4px 10px; border-radius: var(--radius-full); font-size: 11.5px; font-weight: 700; color: #FFFFFF; }
.product-badge.badge-orange { background-color: var(--accent); }
.product-badge.badge-blue { background-color: var(--primary); }
.wishlist-toggle { position: absolute; top: 10px; right: 10px; width: 34px; height: 34px; border-radius: var(--radius-full); border: 1px solid rgba(17,24,39,0.06); background-color: rgba(255,255,255,0.92); color: var(--text-secondary); display: inline-flex; align-items: center; justify-content: center; }
.wishlist-toggle.active { color: #EF4444; }
.wishlist-toggle.active svg { fill: #EF4444; }
.quickview-pill { position: absolute; left: 50%; bottom: 12px; transform: translate(-50%, 10px); opacity: 0; background-color: rgba(17,24,39,0.84); color: #FFFFFF; border: none; border-radius: var(--radius-full); padding: 6px 14px; font-size: 12px; font-weight: 500; white-space: nowrap; transition: opacity var(--transition), transform var(--transition); }
.product-card:hover .quickview-pill { opacity: 1; transform: translate(-50%, 0); }
.product-body { display: flex; flex-direction: column; flex: 1; padding: 16px; }
.product-category-label { font-size: 11.5px; font-weight: 600; color: var(--primary); text-transform: uppercase; letter-spacing: 0.04em; margin-bottom: 4px; }
.product-title { margin: 0 0 8px; font-size: 15px; font-weight: 600; line-height: 1.38; color: var(--text-primary); cursor: pointer; }
.product-rating { display: flex; align-items: center; gap: 6px; font-size: 12.5px; color: var(--text-muted); margin-bottom: 12px; }
.rating-star { color: var(--star); font-weight: 700; }
.product-footer { margin-top: auto; display: flex; align-items: center; justify-content: space-between; gap: 10px; }
.product-price-wrap { display: flex; flex-direction: column; }
.product-price { font-size: 17px; font-weight: 700; color: var(--text-primary); font-variant-numeric: tabular-nums; }
.product-old-price { font-size: 12px; color: var(--text-muted); text-decoration: line-through; font-variant-numeric: tabular-nums; }
.add-cart-btn { border: 1px solid var(--primary-border); background-color: var(--primary-soft); color: var(--primary); border-radius: var(--radius-md); padding: 9px 13px; font-size: 13px; font-weight: 600; display: inline-flex; align-items: center; gap: 6px; }
.add-cart-btn:hover { background-color: var(--primary); border-color: var(--primary); color: #FFFFFF; }
.empty-state { text-align: center; padding: 48px 20px; border-radius: var(--radius-lg); background-color: var(--bg-subtle); border: 1px dashed var(--border); }
.empty-title { margin: 0 0 6px; font-size: 17px; font-weight: 600; }
.empty-desc { margin: 0 0 18px; color: var(--text-muted); font-size: 14px; }

.trust-section { background-color: var(--bg-subtle); border-top: 1px solid var(--border-light); border-bottom: 1px solid var(--border-light); }
.trust-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 20px; }
.trust-card { background-color: var(--bg-page); border: 1px solid var(--border-light); border-radius: var(--radius-lg); padding: 28px 24px; box-shadow: var(--shadow-sm); }
.trust-icon-wrap { width: 52px; height: 52px; border-radius: var(--radius-md); background-color: var(--primary-soft); color: var(--primary); display: inline-flex; align-items: center; justify-content: center; margin-bottom: 16px; }
.trust-icon-wrap.trust-icon-orange { background-color: var(--accent-soft); color: var(--accent); }
.trust-title { margin: 0 0 8px; font-size: 17px; font-weight: 700; color: var(--text-primary); }
.trust-desc { margin: 0; font-size: 14px; line-height: 1.6; color: var(--text-secondary); }

.rating-summary { display: inline-flex; align-items: center; gap: 8px; padding: 8px 14px; border-radius: var(--radius-full); background-color: var(--bg-subtle); border: 1px solid var(--border-light); font-size: 13.5px; color: var(--text-secondary); }
.rating-stars { color: var(--star); letter-spacing: 1px; }
.testimonials-grid { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 20px; }
.testimonial-card { background-color: var(--bg-page); border: 1px solid var(--border-light); border-radius: var(--radius-lg); padding: 24px; box-shadow: var(--shadow-sm); display: flex; flex-direction: column; }
.testimonial-top { display: flex; align-items: center; justify-content: space-between; margin-bottom: 14px; }
.stars { color: var(--star); font-size: 14px; letter-spacing: 1.5px; }
.verified-tag { font-size: 11.5px; font-weight: 600; color: var(--success); background-color: var(--success-soft); padding: 3px 9px; border-radius: var(--radius-full); }
.testimonial-quote { margin: 0 0 20px; font-size: 14.5px; line-height: 1.65; color: var(--text-secondary); flex: 1; }
.testimonial-author { display: flex; align-items: center; gap: 12px; padding-top: 14px; border-top: 1px solid var(--border-light); }
.author-avatar { width: 40px; height: 40px; border-radius: var(--radius-full); background-color: var(--primary-soft); color: var(--primary); font-size: 13px; font-weight: 700; display: inline-flex; align-items: center; justify-content: center; flex-shrink: 0; }
.author-avatar.avatar-orange { background-color: var(--accent-soft); color: var(--accent); }
.author-name { margin: 0; font-size: 14px; font-weight: 600; color: var(--text-primary); }
.author-location { margin: 0; font-size: 12px; color: var(--text-muted); }

.site-footer { background-color: var(--bg-footer); color: #CBD5E1; padding: 56px 0 28px; }
.footer-grid { display: grid; grid-template-columns: 1.4fr 0.85fr 0.85fr 1.2fr; gap: 36px; padding-bottom: 40px; border-bottom: 1px solid rgba(255,255,255,0.1); }
.footer-logo { margin-bottom: 14px; }
.footer-desc { margin: 0 0 20px; font-size: 13.5px; line-height: 1.65; color: #94A3B8; max-width: 310px; }
.social-links { display: flex; align-items: center; gap: 10px; }
.social-btn { width: 36px; height: 36px; border-radius: var(--radius-md); background-color: rgba(255,255,255,0.07); color: #E2E8F0; display: inline-flex; align-items: center; justify-content: center; }
.social-btn:hover { background-color: var(--primary); color: #FFFFFF; }
.footer-heading { margin: 0 0 16px; font-size: 14px; font-weight: 600; color: #FFFFFF; }
.footer-links, .footer-contact-list { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 10px; font-size: 13.5px; color: #94A3B8; }
.footer-contact-list { margin-bottom: 16px; }
.footer-links a:hover, .footer-contact-list a:hover { color: #FFFFFF; }
.newsletter-form { display: flex; gap: 8px; }
.newsletter-form input { flex: 1; min-width: 0; height: 40px; border-radius: var(--radius-md); border: 1px solid rgba(255,255,255,0.14); background-color: rgba(255,255,255,0.06); padding: 0 12px; font-size: 13px; color: #FFFFFF; }
.footer-bottom { padding-top: 24px; display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 16px; }
.copyright { margin: 0; font-size: 13px; color: #94A3B8; }
.payment-methods { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
.payment-badge { display: inline-flex; align-items: center; justify-content: center; padding: 5px 10px; border-radius: 6px; background-color: rgba(255,255,255,0.08); border: 1px solid rgba(255,255,255,0.12); color: #F1F5F9; font-size: 11.5px; font-weight: 600; }
.payment-qr { border-color: rgba(255,125,0,0.45); color: #FFB366; }

.drawer-backdrop, .modal-backdrop { position: fixed; inset: 0; z-index: 60; background-color: rgba(15,23,42,0.48); backdrop-filter: blur(3px); }
.modal-backdrop { display: flex; align-items: center; justify-content: center; padding: 20px; }
.cart-drawer { position: fixed; top: 0; right: 0; bottom: 0; z-index: 70; width: min(410px, 100vw); background-color: #FFFFFF; box-shadow: var(--shadow-lg); display: flex; flex-direction: column; }
.drawer-header { display: flex; align-items: center; justify-content: space-between; padding: 18px 20px; border-bottom: 1px solid var(--border-light); }
.drawer-header h2 { margin: 0; font-size: 17px; font-weight: 700; }
.free-shipping-bar { padding: 12px 20px; background-color: var(--primary-soft); border-bottom: 1px solid var(--primary-border); }
.shipping-text { margin: 0 0 8px; font-size: 12.5px; color: var(--text-primary); }
.progress-track { height: 6px; border-radius: var(--radius-full); background-color: rgba(22,93,255,0.18); overflow: hidden; }
.progress-fill { height: 100%; width: 0%; background-color: var(--primary); border-radius: var(--radius-full); transition: width 300ms ease; }
.cart-items-list { flex: 1; overflow-y: auto; padding: 16px 20px; display: flex; flex-direction: column; gap: 14px; }
.cart-item { display: flex; gap: 12px; padding-bottom: 14px; border-bottom: 1px solid var(--border-light); }
.cart-item-img { width: 68px; height: 68px; border-radius: var(--radius-md); object-fit: cover; background-color: var(--bg-subtle); flex-shrink: 0; }
.cart-item-info { flex: 1; min-width: 0; }
.cart-item-title { margin: 0 0 4px; font-size: 13.5px; font-weight: 600; }
.cart-item-price { margin: 0 0 8px; font-size: 13px; font-weight: 600; color: var(--primary); font-variant-numeric: tabular-nums; }
.cart-qty-row { display: flex; align-items: center; justify-content: space-between; }
.qty-control { display: inline-flex; align-items: center; border: 1px solid var(--border); border-radius: var(--radius-sm); overflow: hidden; }
.qty-btn { width: 28px; height: 26px; border: none; background-color: var(--bg-subtle); font-weight: 600; }
.qty-val { min-width: 28px; text-align: center; font-size: 13px; font-weight: 600; font-variant-numeric: tabular-nums; }
.remove-btn { border: none; background: transparent; color: var(--text-muted); font-size: 12px; padding: 4px; }
.drawer-footer { padding: 18px 20px; border-top: 1px solid var(--border-light); background-color: var(--bg-subtle); }
.cart-summary-row { display: flex; align-items: center; justify-content: space-between; margin-bottom: 6px; font-size: 15px; }
.cart-summary-row.sub-note { font-size: 13px; color: var(--text-muted); margin-bottom: 14px; }
.modal-dialog { position: relative; width: min(740px, 100%); max-height: 90vh; overflow-y: auto; background-color: #FFFFFF; border-radius: var(--radius-xl); box-shadow: var(--shadow-lg); padding: 28px; }
.modal-dialog.modal-sm { width: min(420px, 100%); }
.modal-close { position: absolute; top: 16px; right: 16px; width: 34px; height: 34px; border-radius: var(--radius-full); border: 1px solid var(--border-light); background-color: var(--bg-subtle); color: var(--text-secondary); display: inline-flex; align-items: center; justify-content: center; }
.qv-body { display: grid; grid-template-columns: 1fr 1.15fr; gap: 24px; align-items: center; }
.qv-img { width: 100%; aspect-ratio: 1 / 1; object-fit: cover; border-radius: var(--radius-lg); background-color: var(--bg-subtle); }
.qv-origin { font-size: 12px; font-weight: 600; color: var(--primary); margin: 0 0 6px; }
.qv-title { margin: 0 0 8px; font-size: 22px; font-weight: 700; line-height: 1.25; }
.qv-price { font-size: 22px; font-weight: 800; margin: 12px 0; font-variant-numeric: tabular-nums; }
.qv-desc { margin: 0 0 20px; font-size: 14px; line-height: 1.6; color: var(--text-secondary); }
.account-box h2 { margin: 0 0 6px; font-size: 20px; }
.account-sub { margin: 0 0 18px; font-size: 13.5px; color: var(--text-muted); }
.account-form { display: flex; flex-direction: column; gap: 10px; }
.account-form label { font-size: 13px; font-weight: 600; color: var(--text-secondary); }
.account-form input { height: 42px; border-radius: var(--radius-md); border: 1px solid var(--border); padding: 0 12px; font-size: 14px; }
.account-form button { margin-top: 8px; }
.toast { position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%); z-index: 80; background-color: var(--text-primary); color: #FFFFFF; padding: 11px 18px; border-radius: var(--radius-full); font-size: 13.5px; font-weight: 500; box-shadow: var(--shadow-lg); }

@media (max-width: 1100px) {
  .main-nav { gap: 16px; }
  .header-search { max-width: 240px; }
  .categories-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  .products-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  .footer-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 900px) {
  .main-nav, .header-search { display: none; }
  .mobile-only { display: inline-flex; }
  .hero-card { min-height: auto; flex-direction: column; }
  .hero-bg-media { position: relative; height: 240px; width: 100%; }
  .hero-scrim { background: linear-gradient(180deg, rgba(255,255,255,0.05) 0%, rgba(255,255,255,0.85) 100%); }
  .hero-content { padding: 28px 24px 32px; max-width: 100%; }
  .products-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .trust-grid, .testimonials-grid { grid-template-columns: 1fr; }
  .qv-body { grid-template-columns: 1fr; }
}
@media (max-width: 560px) {
  .container { padding: 0 14px; }
  .announcement-bar { font-size: 12px; }
  .announcement-inner { padding: 7px 38px 7px 14px; }
  .announcement-dot, .promo-chip { display: none; }
  .header-inner { height: 62px; gap: 6px; }
  .brand-logo { gap: 7px; }
  .brand-mark svg { width: 24px; height: 24px; }
  .brand-name { font-size: 16.5px; }
  .header-actions { gap: 2px; }
  .icon-btn { width: 34px; height: 34px; }
  .cart-label { display: none; }
  .cart-btn { height: 36px; padding: 0 8px; gap: 5px; }
  .badge-pill { min-width: 19px; height: 19px; line-height: 19px; font-size: 11px; padding: 0 5px; }
  .categories-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 10px; }
  .products-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
  .product-body { padding: 12px; }
  .product-title { font-size: 13.5px; }
  .product-footer { flex-direction: column; align-items: stretch; }
  .add-cart-btn { justify-content: center; }
  .hero-cta-group .btn { width: 100%; }
  .metric-divider { display: none; }
  .footer-grid { grid-template-columns: 1fr; gap: 28px; }
}
