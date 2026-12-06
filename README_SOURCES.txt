TANA CARGO - Source Registry Update

This package updates the existing bot.py starter source registry with:
- Official Ethiopian procurement and contractor-register sources
- UN/World Bank procurement sources
- Amhara regional industry/investment source
- Public tender Telegram channels
- Local organization directory buckets for Bahir Dar, Gondar, Debre Markos, Dessie, Kombolcha and Debre Birhan
- Additional opportunity keywords for factories, manufacturers, subcontracting, supply/service contracts and wholesale/distribution

The existing database tables, menus, roles, GPS/tracking and approval workflow are retained.

Important:
- Existing source crawler already supports public RSS/Atom, sitemap discovery and bounded HTML page checks.
- Telegram collection uses public channel web pages. Facebook collection requires a valid authorized Meta Page access token.
- City buckets are directory placeholders, not proof that every local factory or contractor has been identified. Add each verified factory/contractor website, public Facebook Page or public Telegram source through the existing Admin source-registration menu.
- All newly collected items remain pending for Admin review. Approval currently prepares a shareable draft; it does not automatically broadcast to customers.
- The current ChatGPT endpoint accepts externally prepared opportunities; it does not itself call ChatGPT to discover or translate each source.
