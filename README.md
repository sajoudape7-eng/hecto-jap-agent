# HECTO JAP — UCP agent profile

Public agent profile (Universal Commerce Protocol, version 2026-08-25) used by the HECTO JAP agent when it reads a
merchant's public catalog through the merchant's official UCP endpoint.

- Read-only catalog capabilities only (`dev.ucp.shopping.catalog.search`, `dev.ucp.shopping.catalog.lookup`,
  `dev.shopify.catalog`). No cart, checkout, order or payment capability; `payment_handlers` is empty.
- Contains no personal data, no secret and no key.
