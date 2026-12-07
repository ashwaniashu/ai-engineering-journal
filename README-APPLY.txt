AI Engineering Journal — learning hub release

Deployment: https://ashwaniashu.github.io/ai-engineering-journal/

INSTALL
1. Back up your existing repository or commit any local changes first.
2. Extract the ZIP CONTENTS into your existing ai-engineering-journal directory.
   Do not replace or remove the .git directory. The cumulative patch includes the earlier article upgrade.
3. From PowerShell in the existing repository, run:
   git status
   git diff --stat
   node --test tests/security-static.test.mjs tests/learning-labs.test.cjs
   git add .
   git commit -m "Add practical AI engineering learning hub and search metadata"
   git push origin main
   Use the configured deployment branch if it is not main.
4. Check GitHub Pages deployment and open /labs.html, /learn.html and /author.html.

WHAT IS INCLUDED
- 8 public guides (5 previous guides and 3 new guides), plus the original premium article.
- 10 deterministic offline labs, 6-stage roadmap, 5 downloadable diagrams, 6 project blueprints,
  a tested Python starter, 12 practice questions, and 7 rotating daily challenges.
- Author profile, share image, XML sitemap (16 public URLs), RSS and page-specific metadata.
- Original style.css and article.css unchanged; learning.css styles only new components.
- Existing account/premium/auth logic retained; no new backend or credentials required.
- The author label is AI Engineer to match the supplied professional background.

GOOGLE SEARCH LAUNCH
Open https://search.google.com/search-console/ using your Google account.
Select the URL-prefix property https://ashwaniashu.github.io/ai-engineering-journal/.
The existing homepage verification meta tag has been preserved. If the property is not verified,
use the verification method provided by Search Console.
Submit sitemap.xml under Sitemaps; use URL Inspection on the homepage, labs.html, author.html,
learn.html and the guides. Request indexing when needed. Test with PageSpeed Insights and the
Rich Results Test. Track impressions/clicks by page over time; don't infer rankings from metadata alone.
Google's official references:
https://developers.google.com/search/docs/fundamentals/seo-starter-guide
https://developers.google.com/search/docs/fundamentals/creating-helpful-content
https://developers.google.com/search/docs/appearance/structured-data/article
https://developers.google.com/search/docs/appearance/structured-data/profile-page

ONGOING CONTENT AND DISTRIBUTION
Weekly: publish one tested implementation or technical note, share an original diagram with
an explanation on LinkedIn, and link to the relevant guide instead of the homepage alone.
Use real feedback, maintain references, and update sitemap.xml/feed.xml when pages are published.
Review Search Console queries after data accumulates and improve pages with actual reader needs.
Use RSS for subscriptions; no newsletter email delivery, comment backend or account progress sync is configured.
Do not invent results or publish confidential client data. Review the author bio and article text before publishing.

VALIDATION
19 Node tests (9 existing static checks, updated for the new homepage; 10 new lab tests),
5 Python starter tests, local HTML link/fragment checks and XML/JSON-LD parsing passed.
Desktop (1366 px) and mobile (390 px) Chromium checks used inline local assets because direct
navigation is blocked in the test environment. These checks do not verify live GitHub Pages,
CDN scripts, Search Console or Supabase integration. Auth/database policy integration tests
require your own configured environment. See SUPABASE-SETUP.md.
