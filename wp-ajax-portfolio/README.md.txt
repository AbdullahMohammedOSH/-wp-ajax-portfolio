Smart AJAX Portfolio Grid (WordPress Plugin)

A lightweight, secure, and highly optimized custom WordPress plugin written in Object-Oriented PHP (OOP) to showcase dynamic project portfolios.

It implements a modern, responsive design powered by Tailwind CSS and features an asynchronous, fast-loading portfolio filter utilizing native WordPress AJAX endpoints.

🚀 Key Features

Custom Post Type (CPT): Registers a clean portfolio_project post type with tailored Dashicons and Gutenberg editor support.

Custom Taxonomy: Registers a hierarchal custom classification system project_category to categorize portfolio items dynamically.

Secure Meta Boxes: Seamlessly inserts native admin panel custom meta fields (Client name, Live URL) to bypass heavy bloated extensions (like ACF).

High-Speed AJAX Filters: Filters projects dynamically without full page reloads, providing exceptional UX speeds.

Pixel-Perfect Responsive Grid: Implements a modern CSS Grid layout (via Tailwind CDN) displaying fallback designs when thumbnails are empty.

Production-Grade Security: Fully hardens back-end interfaces with Nonce token validation, capability authorizations (current_user_can), and thorough sanitization / escaping mechanisms (sanitize_text_field(), esc_url_raw(), esc_html()).

🛠️ Technology Stack Used

PHP 7.4+ / 8.x (Object-Oriented Programming, WordPress Hooks, Query Engine)

JavaScript / jQuery (Asynchronous AJAX Request Handler Engine)

HTML5 & CSS3 (Tailwind Utility Styles integration)

MySQL (Relational WordPress Metadata queries)

📦 Installation & Usage

Download / Clone: Download this repository as a .zip file or clone it directly inside your local environment:

cd /wp-content/plugins/
git clone [https://github.com/yourusername/wp-ajax-portfolio.git](https://github.com/yourusername/wp-ajax-portfolio.git)


Activate: Go to the WordPress Admin Dashboard -> Plugins and click Activate on Smart AJAX Portfolio Grid.

Add Projects: Navigate to the newly generated Portfolio sidebar tab in your WP Admin Dashboard and create a couple of mock projects with titles, categories, images, and live links.

Display: Simply paste the shortcode below onto any Elementor text block or Gutenberg shortcode block:

[smart_ajax_portfolio limit="6"]


🛡️ Best Security Practices Followed

To align with official WordPress theme and plugin development standards, the plugin uses:

wp_verify_nonce() for confirming form submits.

current_user_can() checking to secure actions from unauthorized requests.

Escaping variables (esc_html, esc_url, esc_attr) on rendering outputs to shield against Cross-Site Scripting (XSS).

Sanitizing variables (sanitize_text_field, esc_url_raw) prior to saving queries to database.