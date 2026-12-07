TANA CARGO — Independent Source Collector Update
================================================

Included files
--------------
bot.py          Updated TANA CARGO bot source
requirements.txt Python dependencies

Changes in this package
-----------------------
1. TANA source collection is independent of E.B.HUB. The E.B.HUB inbound API route
   and Admin feed menu/callback are disabled/removed.
2. Facebook collection and Facebook source registration/UI are disabled.
3. Website/RSS/Atom/Sitemap and public Telegram source monitoring remain available.
4. New organization announcements continue to enter the existing pending Admin
   review flow. The approval/rejection handlers are preserved.
5. Existing database tables and old Facebook/E.B.HUB rows are NOT deleted. Old
   Facebook source rows are excluded from active monitoring/directory views so
   existing customer and source data are not destructively changed.
6. Existing TANA bot features, including tracking and other menus, are retained.

Deployment steps
----------------
1. Back up the current GitHub bot.py and your production database before replacing.
2. Extract this ZIP.
3. Replace bot.py and requirements.txt in the TANA CARGO GitHub repository.
4. Commit/push to the existing main branch and allow Render to deploy.
5. Check Render logs and test /start, Admin source menu, source scan, pending
   announcement review, approve/reject, tracking, and the existing customer menus.

Environment variables
---------------------
Keep your existing Render environment variables unchanged. Do not paste bot tokens,
DB URLs, or API secrets into this ZIP or public GitHub files.

Important limitations
---------------------
- This package does not access private Telegram channels/groups. The public Telegram
  preview collector can only read public channels. Private sources require an
  authorized account/client setup and permissions.
- A successful Python compile is not proof that every external source website is
  reachable or that Render production delivery has been tested.
- This ZIP has not been deployed to Render. Deployment is performed by you in GitHub
  and Render after you have backed up the current version.
