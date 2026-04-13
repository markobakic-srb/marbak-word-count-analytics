# Marbak Word Count Analytics

Analyze word counts across post types and taxonomy terms in WordPress.

## Description

Marbak Word Count Analytics provides a clear overview of content volume across your WordPress website.

It helps developers, SEO specialists, agencies, and content teams understand how much content exists, where it is distributed, and how it evolves over time.

The plugin focuses on simplicity, accuracy, and useful reporting rather than unnecessary complexity.

## Features

- Overview with total words, posts counted, average words per item, and top content groups
- Report by post type, including custom post types
- Report by taxonomy term, including categories, tags, and custom taxonomies
- Quick date range filters:
  - Last 7 Days
  - Last 30 Days
  - Last 12 Months
- Custom date range filtering
- CSV export for post type and taxonomy reports
- Exclude specific post types from analysis
- Optional inclusion of post excerpts
- Optional shortcode stripping before counting
- Clean and lightweight admin interface
- Reports are generated only after clicking **Apply Filters**, which improves the first-load experience on larger sites

## Use Cases

Marbak Word Count Analytics is useful for:

- SEO content audits to identify thin content or underdeveloped sections
- Migration planning to estimate total content volume
- Agency reporting to track content production over time
- Editorial planning to analyze content distribution across categories
- Content strategy to balance topics and taxonomy coverage

## Installation

1. Upload the plugin files to `/wp-content/plugins/marbak-word-count-analytics`
2. Activate the plugin through the **Plugins** screen in WordPress
3. Navigate to **Marbak Word Count Analytics** in the WordPress admin

## Frequently Asked Questions

### What content is counted?

Version 1.0.1 counts words from the main WordPress post content. Optionally, post excerpts can be included.

### Are custom post types supported?

Yes. All public post types are included by default unless excluded in the plugin settings.

### Are custom taxonomies supported?

Yes. All public taxonomies assigned to included post types are analyzed.

### Does it count ACF or custom fields?

No. Version 1.0.1 focuses on native WordPress content fields only.

### Why does one post appear in multiple taxonomy totals?

If a post belongs to multiple taxonomy terms, its word count is included in each relevant term. This reflects real content distribution across topics.

## Screenshots

1. Overview screen with site-wide summary
2. Post Types report table
3. Taxonomies report table
4. Settings screen

## Changelog

### 1.0.1
- Improved first-load experience by generating reports only after clicking **Apply Filters**
- Renamed **Dashboard** tab to **Overview**
- Added clearer first-run guidance and explanatory text for report tabs
- Improved admin UI clarity and report navigation
- Minor cleanup and compatibility improvements

### 1.0.0
- Initial release
- Dashboard overview
- Post type reporting
- Taxonomy term reporting
- Date range filters (quick + custom)
- CSV export
- Post type exclusions
- Optional excerpt inclusion
- Optional shortcode stripping

## License

GPLv2 or later