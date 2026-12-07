This page collects available pretalx plugins. If you've written one, please add it here!

## Recordings

- [pretalx-media-ccc-de](https://github.com/pretalx/pretalx-media-ccc-de) embeds videos from media.ccc.de in talk pages. Uses the media.ccc.de API for a smooth workflow.
- [pretalx-vimeo](https://github.com/pretalx/pretalx-vimeo) embeds videos from vimeo.
- [pretalx-youtube](https://github.com/pretalx/pretalx-youtube) embeds videos from youtube.
- [pretalx-matomotocamp](https://github.com/MatomoCamp/pretalx-matomocamp/) adds custom videos for MatoMotoCamp, and also tracking.
- [pretalx-peertube](https://github.com/jmlich/pretalx-peertube) embeds videos from peertube.

## Notifications

- [pretalx-activitylog-webhook](https://github.com/adamskrz/pretalx-activitylog-webhook) sends webhooks on ActivityLog updates.
- [pretalx-slack](https://github.com/rixx/pretalx-slack) sends notification on submission changes to slack
- [pretalx-rocket](https://github.com/badbadc0ffee/pretalx-rocket) sends notifications on submission changes to RocketChat.
- [pretalx-mattermost](https://github.com/toshywoshy/pretalx-mattermost) sends notification on submission changes to mattermost
- [pretalx-webhook-plugin](https://github.com/efdevcon/pretalx-webhook-plugin) doesn't quite add notifications – instead it sends webhooks.

## Schedule and proposals

- [pretalx-broadcast-tools](https://github.com/Kunsi/pretalx-plugin-broadcast-tools): adds a configurable widget that shows the currently running talks
- [pretalx-downstream](https://github.com/pretalx/pretalx-downstream) allows you to periodically re-import another event's `schedule.xml` to see what the event (and its history/changelog) would look like in pretalx.
- [pretalx-halfnarp](https://github.com/seibert-media/pretalx-halfnarp) adds attendee voting to pretalx, in order to let you schedule talks by popularity.
- [pretalx-llm](https://github.com/why2025-datenzone/pretalx-llm) uses semantic analysis to find similar submissions.
- [pretalx-public-voting](https://github.com/pretalx/pretalx-public-voting) adds open voting on submitted sessions.
- [pretalx-view-as-raw-table](https://github.com/s-light/pretalx-view_as_raw_table) adds a very plain proposal table to pretalx, for easier exporting/copy-and-paste.

## Speakers and speaker management

- [pretalx-checklister](https://github.com/jaschaurbach/pretalx-checklister) introduces a feature similar to pretalx's Speaker Information notes, only with an option for speakers to acknowledge they have seen the information.
- [pretalx-hitlax](https://github.com/l0rn/pretalx-hitlax/) adds speaker travel and expense management to pretalx.
- [pretalx-iff-dif](https://github.com/orlando/pretalx-iff-dif) adds custom support for funding data from the Diversity and Inclusion Fund.
- [pretalx-speaker-checklist](https://github.com/badbadc0ffee/pretalx-speaker-checklist) provides checklists to speakers.
- [samaware](https://github.com/F30/samaware) provides an interface for on-site speaker management and care (e.g. for a speakers desk or green room).



## Exporters and integrations

- [pretalx-badge](https://github.com/SqyD/pretalx-badge) exports the schedule in a specific JSON format targeted at display on electronic badges.
- [pretalx-frab-migration](https://github.com/badbadc0ffee/pretalx-frab-migration) migrates data from frab to pretalx.
- [pretalx-gitlab-trigger](https://github.com/jmlich/pretalx-gitlab-trigger) triggers a GitLab pipeline when a schedule is released or changed, e.g. to build a new static website.
- [pretalx-rt](https://github.com/badbadc0ffee/pretalx-rt) uses the RT issue tracker for speaker communications, by replacing standard email sending for speaker emails and notifications via RT, reusing existing tickets to keep context intact.
- [pretalx-salesforce](https://github.com/pretalx/pretalx-salesforce) offers SalesForce integration of speaker and session data.
- [pretalx-static-schedule](https://github.com/badbadc0ffee/pretalx-static-schedule) allows you to export your schedule as static HTML with much more granular themeing control.
- [pretalx-swarm](https://github.com/cmdctrlesc/swarm-pretalx-plugin) exports and pushes schedule data to a custom GitHub repository.
- [pretalx-webdav-sync](https://github.com/badbadc0ffee/pretalx-webdav-sync) mirrors file uploads to pretalx to any WebDAV service, like for example NextCloud.
- [pretalx-zammad](https://github.com/badbadc0ffee/pretalx-zammad) links pretalx and the Zammad ticket system. You can add links to sessions or speakers manually, but the plugin will also match speaker email addresses to requestors and the speaker/session codes to subject lines.
- [programme-sync](https://codeberg.org/plainschwarz/programmme-sync) is a **WordPress** (not: pretalx) plugin to integrate pretalx data with a WordPress site, syncing data and providing highly customisable templates and shortcodes.
- [pretalx-webhooks](https://github.com/badbadc0ffee/pretalx-webhooks) allows you to create and use webhooks based on the pretalx audit log action types.

## Others

- [devroom-settings](https://github.com/FOSDEM/pretalx-integration/tree/master/devroom-settings) are a custom plugin for FOSDEM that adds extra per-track and per-room settings, as well as a custom feedback module.
- [pretalx-acl](https://github.com/badbadc0ffee/pretalx-acl) improves pretalx access control and permissions.
- [pretalx-auditlog](https://github.com/FOSDEM/pretalx-integration/tree/master/pretalx_auditlog) logs changes to the database (PostgreSQL only) using triggers.
- [pretalx-extratags](https://github.com/badbadc0ffee/pretalx-extratags)
- [prtx-faq](https://github.com/pretalx/prtx-faq) allows you to write and publish searchable and categorised FAQ for your event. Also usable with pretix.
- [pretalx-friendly-captcha](https://github.com/pretalx/pretalx-friendly-captcha) integrates with FriendlyCaptcha (a privacy-friendly, subscription based captcha solution) to prevent spam submissions to your CfP.
- [pretalx-oicd-auth](https://github.com/snakedev24/pretalx-oidc-plugin) adds OICD authentication to pretalx.
- [pretalx-oicd-plugin](https://github.com/HarryKodden/pretalx-oidc-deployment) also adds OICD authentication to pretalx.
- [pretalx-openmetrics](https://github.com/why2025-datenzone/pretalx-openmetrics) provides a Prometheus-compatible metrics exporter, both per-instance and per-event.
- [pretalx-pages](https://github.com/pretalx/pretalx-pages) adds static pages to your pretalx event.
- [pretalx-plausible](https://github.com/JRingelstein/pretalx-plausible/) adds Plausible analytics to your event.
- [pretalx-proposal-redirects](https://github.com/rixx/pretalx-proposal-redirects) adds redirects from `/shortcode` to the matching proposal page.
- [pretalx-social-auth](https://github.com/adamskrz/pretalx-social-auth) allows administrators to add third-party authentication providers (OAuth)