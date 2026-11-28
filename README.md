# SIDRA PERFUME

Arabic-first perfume storefront MVP for the Sidra brand.

## Current build
- Responsive Arabic storefront, product browsing and filtering.
- Shopping cart and customer order form.
- Summary-focused dashboard and local product editor.
- Olive-green visual direction inspired by the Sidra tree identity.

## Important status
This is a **front-end MVP / preview**, not a production commerce system yet. Demo products and orders are stored in the visitor's browser using localStorage. The demo admin code is not secure and must not be used for real administration. No Supabase project is connected yet.

The admin area is intentionally summary-focused. The existing Excel workbook remains the operational system; the web app should not duplicate its accounting, stock, purchasing, or detailed ERP workflows.

## Publish
A GitHub Actions workflow is included at `.github/workflows/deploy.yml`. In repository Settings → Pages, select **GitHub Actions** as the build and deployment source if Pages is not already configured.

## Next production steps
1. Create a dedicated Supabase project for Sidra (not Horizon).
2. Add the database schema and secure RLS policies for catalog, customer orders and summary reporting.
3. Connect the app using the project's public anon/publishable key; never put a service-role key in browser code.
4. Replace sample products and prices with Sidra's real catalog and map only the required summary fields from the workbook.
5. Decide whether the workbook stays in Excel/OneDrive or is migrated. VBA macros do not run in Google Sheets; migration requires rebuilding the relevant automation in Apps Script.
