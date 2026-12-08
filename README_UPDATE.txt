TANA CARGO — COMPLETE BOT.PY UPDATE
Date: 2026-12-08

FILES
- bot.py: updated complete bot source.
- bot_before_full_update.py: exact rollback copy of the base bot.py used for this update.

BASE / VERSION NOTE
This update is based on the latest TANA_CARGO_INDEPENDENT_COLLECTOR_UPDATE(1).zip available in the user's ChatGPT Library on 2026-12-08. The live GitHub main-branch file was not directly fetched or verified during this update. Compare against GitHub before replacing it if newer changes were committed after that package was created.

INTEGRATED CHANGES
1. TANA's independent website/RSS/Atom/sitemap/HTML and public Telegram source collector; Facebook collection remains disabled.
2. E.B.HUB references/import routes are absent from bot.py. Existing unrelated database tables are not dropped.
3. Canonical duplicate source cleanup and announcement deduplication from the base package are retained.
4. Business-opportunity filtering rejects general inauguration/completion news and job/property noise; targets procurement/tenders, construction opportunities, vehicle/machinery sales or rentals, grain purchase/sales, and cargo/transport opportunities.
5. One notice with multiple clear purchase/supply opportunities is split into separate records. The sample Hibir Construction Corporation notice is split into two items and classified as tender and construction.
6. Issuing institution is separated from the source publisher. Location and phone are extracted only when present; missing details are explicitly marked unavailable.
7. Amharic translation uses GOOGLE_TRANSLATE_API_KEY if configured; otherwise it attempts the limited free MyMemory endpoint. Translation may remain unavailable if the external free service is rate-limited or unreachable.
8. Admin/Super Admin collector lists show category cards with Details and Copy buttons. Details show the full available record and original source link. Copy sends copy-ready text in Telegram messages so an admin can long-press and copy; the legacy callback is not a direct device-clipboard API.
9. Admin/Super Admin approval/rejection remains required before collected opportunities are prepared for sharing. Approval does not automatically broadcast to subscribers.
10. Tender notices with an explicit ISO/Gregorian deadline are hidden/archived 24 hours after the deadline; already expired notices are skipped. Unclear/Ethiopian-calendar dates are not guessed and require admin verification.
11. New vehicle and machinery listings require Admin/Super Admin approval before public search; existing records default to approved to preserve current visibility. Vehicle/machinery listings expire after seven days and are retained in the database as inactive/expired.
12. Existing property approval, cargo/truck expiry, GPS/tracking, user menus, roles, and other existing flows are retained. Existing schema changes are additive; no existing tables are dropped.
13. Existing 04:00 and midnight Ethiopia-clock Admin digests, Super Admin default ID 8968678767, and the HTTP HEAD health-check handler are retained.

VALIDATION PERFORMED
- Python syntax compilation passed.
- Opportunity filter tests passed for the Hibir sample, generic procurement, vehicle/transport, grain, and rejection of bridge inauguration news, job vacancy noise, and ordinary property rental.
- Multi-opportunity split, issuer extraction, and category classification passed.
- Confirmed no E.B.HUB text references remain in bot.py.
- Confirmed detail/copy handlers, vehicle/machinery approval handler, expiry job, and do_HEAD handler are present.

NOT LIVE-TESTED
No live Neon database connection, Telegram API test, Render deployment, or external website collection test was run. Website availability can still depend on DNS, TLS, HTTP 403/503, timeouts, and source-side changes. Private Telegram channels still require authorized access.

DEPLOYMENT
1. Download and keep a backup of the currently deployed GitHub bot.py.
2. Compare the included bot.py with the current GitHub main-branch version; this package's base version is identified above.
3. Replace bot.py in tanacarg/tana-cargo-bot, commit to main, and deploy the existing Render service.
4. Confirm DATABASE_URL and BOT_TOKEN remain set. SUPER_ADMIN_USER_ID defaults to 8968678767 if not explicitly set. GOOGLE_TRANSLATE_API_KEY is optional because the code attempts the free fallback.
5. Check Render logs for database migrations, source-monitor startup, and scheduled jobs. Then run a manual source check from the TANA Admin menu and verify pending opportunities.
6. Test Admin approval, Details, Copy, vehicle/machinery approval, and expiry behavior before relying on public distribution.
