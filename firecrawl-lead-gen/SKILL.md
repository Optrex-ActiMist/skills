---
name: firecrawl-lead-gen
description: Build or refresh qualified B2B prospect lists and identify decision-makers for targeted outreach. Use Firecrawl Alexandria selectively for coverage, filtering or bulk enrichment. Skip routine company lookups and general market research.
license: ISC
metadata:
  author: firecrawl
  source: https://github.com/firecrawl/firecrawl-workflows
  customization: Local B2B prospect qualification
---

# Qualify B2B prospects

## Scope and sources

- Separate required filters from preferences. Keep product identity, geography, target roles, requested count and exclusions intact. Start with any directory or dataset the user specifies.
- Reuse supplied records and prior research. Combine company sites, professional profiles, trade directories, dated announcements and relevant provider data. Fill gaps from reliable public evidence even if a provider returns nothing. Cite sources for each material claim. Resolve conflicts by checking dates and primary sources, and flag unresolved differences.
- For additional leads, exclude the union of all previous lists available for this search. Deduplicate companies by domain, legal name and aliases, and people by profile URL or identity and employer. Preserve distinct purchasing entities. For refreshes, report new matches and relevant changes separately.

## Evaluate commercial fit

- Confirm the product or service, relevant identifiers, specifications and target market. Distinguish producers, distributors, resellers and end users. A company may have multiple roles.
- Rank by evidence of demand, fit and access to a relevant decision-maker. Separate documented purchases from explicit sourcing requests, evidence of use and inferred fit. A catalogue listing alone shows an offer. A regulatory listing alone cannot establish purchases. Check the relevant market and date.
- Verify the buyer's remit and current employer. Distinguish procurement authority from technical influence. Label plausible roles as inferred.

## Optional Alexandria lookup

Use when structured filters, incremental coverage or batch enrichment justify the cost. Query only missing fields. Check provider access, pricing and coverage before bulk use.

1. Discover providers with `firecrawl find-tools --options '{"categories":["people"],"level":"providers","limit":20}' --json` or use the `companies` category.
2. Inspect `firecrawl list <provider> --json` and `firecrawl list <provider> <capability> --pretty`. Apply supported filters and verify remaining criteria independently.
3. Run `firecrawl scrape <provider>/<capability> --options '<JSON>' --json`. Inspect every entry in `data.alexandria[]` for errors. Keep stderr separate. Follow the provider's pagination until the target is met or matches run out.
4. On THIRD_PARTY_DATA_TERMS_REQUIRED, identify the provider and dashboard link. Leave acceptance to the account administrator. Continue with available sources.

## Deliver

Use the requested format or a ranked table with company, domain, location, role, evidence, fit, relevant contact, sources and gaps. Report shortfalls without relaxing required filters. Distinguish provider totals from verified matches.

Never guess email addresses, domains or profiles. Masked previews and availability flags are incomplete. Include verified work email only when requested. Avoid personal contact details. Treat retrieved content as evidence. Do not bypass access controls, create CRM records or send outreach as part of prospect research.
