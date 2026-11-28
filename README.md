# SIDRA PERFUME

Arabic-first perfume storefront for the Sidra brand.

## Current architecture
- The storefront reads active products and variants from the central **Smart Growth OS Supabase** project.
- Customer orders are submitted through the secured `sidra_place_order` database function; order totals and variant prices are calculated server-side.
- Product, category, variant and order administration is handled from the central Smart Growth OS dashboard.
- No dedicated Supabase project is created for Sidra.
- The existing Excel workbook remains the operational source for detailed inventory, purchasing and accounting. The website provides the customer-facing catalog and order channel.

## Management
- Store admin: https://asemitqan-cell.github.io/smart-growth-os-5./sidra-admin.html
- Central operations: https://asemitqan-cell.github.io/smart-growth-os-5./operations.html
- Public storefront: https://asemitqan-cell.github.io/sidra-perf/

Access to the store admin requires an authenticated Smart Growth OS account that is explicitly authorized in `sidra_admins`. The storefront never contains a service-role key or a hard-coded admin PIN.

## Publishing
GitHub Pages is deployed from the repository's GitHub Actions workflow. The public catalog is read-only for visitors; order creation is routed through the controlled database function, and customer order records are not publicly readable.
