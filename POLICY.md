# Repository Visibility Policy

Aaruni Tech keeps source code private by default. A repository is public only by exception, and only with the founder's approval.

## Default

Every repository is **private**. New repositories are created private. Members of the organization cannot create public repositories.

## May be public

- The organization profile repository (`.github`).
- Finished SDKs and CLIs that customers install, limited to the client side and released under a license.
- Example and starter repositories.
- Learner course repositories for Pluralsight and Coursera courses. These contain no narration, scripts or production notes.

## Must stay private, no exceptions

- Product source code and the shared engines behind our products.
- Internal tools and portals: quality assurance, customer relationship management, employee, engineering documentation and financial operations.
- Anything that holds customer data, keys, tokens or `.env` history, even if the secrets were later rotated.
- Vendor-confidential material, such as author kits, rubrics and templates from course platforms.
- Model weights, prompts, routing logic, and pricing or cost internals.
- Agent instructions, contracts and internal rules.

## Packages

- Public npm or PyPI packages are only for customer-installed SDKs and CLIs.
- Internal packages are published privately, through GitHub Packages or a private registry.
- Use scoped names under `@aarunitech`.

## Before a repository goes public

1. Run a full-history secret scan with gitleaks. Rewrite history or create a fresh repository if anything is found.
2. Remove internal links, staff email addresses and vendor-confidential files.
3. Add `LICENSE`, `README.md`, `SECURITY.md` and `CODEOWNERS`.
4. Turn on branch protection, secret scanning and push protection.
5. Confirm two-factor authentication is required for the organization.
6. Get approval from the founder, Rupesh Tiwari. Nobody else can approve a change from private to public.

## Reporting a problem

If you find private material exposed, write to contact@aarunitech.com. See [SECURITY.md](SECURITY.md).
