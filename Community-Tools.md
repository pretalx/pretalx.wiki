The pretalx community has been developing a lot of tools and scripts to go with pretalx that aren't exactly [Plugins](github.com/pretalx/pretalx/wiki/plugins) – this page is a place to collect ALL the cool and useful things. Feel invited to add your tools, scripts, hacks, etc!

## Schedule

### Viewers

- [ConfClerk](https://github.com/edulix/confclerk) is a Qt-based schedule viewer with support for the frab compatible xml export, targeting any system using Qt, but particularly mobile devices like Nokia N810 and N900
- [conference-portal](https://github.com/PioneersHub/conference-portal) is the Django app powering PyCon DE, a multi-event capable platform that uses pretalx data to provide many features to conference attendees.
- [Confy](https://confy.kirgroup.net/) is a modern Linux desktop schedule viewer with support for the frab compatible xml export
- [devcon-pretalx](https://github.com/patzal/devcon-pretalx) is a custom schedule renderer for pretalx (running [here](https://patzal.github.io/devcon-pretalx/))
- [fossgis-schedule-renderer](https://github.com/fossgis/pretalx-scripts/tree/master/schedule_renderer) is a good example for a custom schedule renderer.
- [hugo-pretalx](https://github.com/GodotFest/hugo-pretalx) integrates pretalx data in your Hugo site, providing talk and speaker data, layouts, shortcodes and partials to render your schedule and talk pages.
- [pretalx-workshop-printer](https://acronia.de/workshop-printer/) provides a printing interface for pretalx sessions – you can filter by day and track, and then also manually exclude proposals (for easier re-prints). Proposals will be printed in even-sized cards including proposal images.
- [pyconau](https://github.com/pyconau/2024-website/) uses the pretalx API to render their schedule.
- [roomhop](https://github.com/bnelford/roomhop) provides a live conference timeline, compatible with pretalx and sessionize.
- [skedz](https://github.com/ysorge/skedz) is an offline-first web app for displaying pretalx schedules, including auto-updates.
- [mobilizon](https://mobilizon.org/) import tool can convert the pretalx ical feed into events in the fediverse (see [demo video](https://framapiaf.org/@mobilizon/117240581491204524))

### Plugins

- [scheduled-plugin-pretalx-broadcast-tools](https://github.com/Kunsi/scheduled-plugin-pretalx-broadcast-tools) provides a display of pretalx sessions for [InfoBeamer](https://info-beamer.com).


### Scripts

- [autoschedule](https://github.com/cgiuffr/autoschedule) creates a conference schedule from pretalx data.
- [durchsage](https://github.com/chaoswest-tv/durchsage) pushes MQTT events when a talk starts, based on the pretalx API.
- [fossgis-pretalx-pc-renderer](https://github.com/fossgis/pretalx-scripts/tree/master/pretalx_pc_renderer) renders LaTeX templates for proposals, with a mode for A6 sized cards (including review comments), and full-on A4 abstracts.
- [pretalx-api-import](https://github.com/djangocon/pretalx-api-import) converts pretalx sessions to Jekyll frontmatter.
- [pretalx-wikimania-bridge](https://github.com/robertsky/pretalx-wikimania-bridge) pushes schedule updates to a wiki.
- [pretalx2HaecksenEvent](https://github.com/Kaisa-Marysia/pretalx2HaecksenEvent) uses `jq` to transform pretalx schedule data to a new format.
- [pretalxCalendarExporter](https://github.com/bot2904/pretalxCalendarExporter) pulls the favourited sessions of a logged in user into a calendar, including marking out cancelled sessions.
- [programapi](https://github.com/EuroPython/programapi) is the EuroPython script for retrieving speaker and submissions data from pretalx and saving them as local JSON.
- [PyTube](https://github.com/PioneersHub/pytube) uses pretalx data to manage your talk uploads to YouTube.
- [rigs](https://github.com/FlawCon/rigs) converts pretalx schedules to [Cooper/Ministraitor](https://twitter.com/Ministraitor)'s recording rigs compatible data.
- [seagl-sns-generator](https://github.com/SeaGL/seagl-sns-generator) builds social media posts from a pretalx schedule.
- [voctosched](https://github.com/voc/voctosched) converts various other schedule formats to pretalx-compatible XML; useful for imports.
- [Visualise](https://gist.github.com/arongergely/e039e854cd81678b9167200b0f129b70) the tracks your favourite talks belong to. Looks like [this](https://mastodon.social/@arongergely/114415312038220228)


## Speakers
- [fossgis-pretalx-json-to-csv](https://github.com/fossgis/pretalx-scripts/tree/master/pretalx_json_to_csv) converts pretalx schedule JSON exports to a CSV suitable for mass-emails to speakers (from when pretalx didn't have a CSV export)
- [fossgis-pretalx-pretix-comparison](https://github.com/fossgis/pretalx-scripts/tree/master/pretalx_pretix_comparison) compares tickets sold with speakers, to figure out if all speakers have a ticket.


## Proposals and reviews

- [fossgis-review-analysis](https://github.com/fossgis/pretalx-scripts/tree/master/review_analysis) analysis reviews and plots lots of diagrams.
- [pretalx-notifier](https://github.com/alexrashed/pretalx-notifier) sends notifications to PushOver when it finds new proposals.
- [toldwords](https://github.com/toomore/toldwords) uses ChatGPT to add keywords/tags to pretalx proposals.

## API clients

- [pytanis](https://github.com/FlorianWilhelm/pytanis) is a Python API client for the pretalx REST API, including Google Sheets integration (we all know how conferences are run …), HelpDesk integration, reviewer assignments, and talk selection and scheduling helpers.
- [pretalx-helper](https://github.com/Akulatraxas/pretalx-helper) is another Python API client.
- [Pretalx.jl](https://github.com/oxinabox/Pretalx.jl) is a Julia API client for the pretalx REST API.
- [pypretalx](https://github.com/CIRCL/pypretalx) is another Python API client.
- [pyPretalxAPI](https://github.com/Mezgrman/pyPretalxAPI) is another Python API client.
- [pretalx-wrapper-api](https://github.com/MridulS/pretalx-wrapper-api) is another Python API client.


## Videos

- [PyTube](https://pioneershub.github.io/pytube/) is a tool to manage an event's recordings using pretalx data. It releases the recordings on YouTube, creates descriptions and social media posts using pretalx data and NLP, and can also integrate with Google Sheets for exports and Helpdesk for emails. 
- [down-frab-videos](https://github.com/mfherbst/down-frab-videos) is a pretalx-compatible script to download session recordings.

## Apps

These apps are compatible with pretalx's schedule export format, so they can display any schedule that pretalx builds:

- [EventFahrplan](https://eventfahrplan.eu/), an open source Android app for event schedules. Offline first, landscape grid support, favourites and alarms, automatic updates, voting/commenting, and integrations with other sites like media.ccc.de. The developer [offers](https://eventfahrplan.eu/contact/) customized event apps, in case you want a separate PlayStore app with your event design or special features!
- [Giggity](https://play.google.com/store/apps/details?id=net.gaast.giggity&hl=en), an open source Android app for event schedules, supporting lots of formats (not just pretalx's frab compatible export). Add your event to the sidebar via a simple PR (though users can always import a schedule URL regardless). Offline first, different display modes, reminders (including overlap warnings), powerful filter modes, and share your selected talks with friends.

## Deployment

- [ansible-pretalx](https://github.com/pretalx/ansible-pretalx) is an ansible playbook for Arch Linux and Debian.
- [events-pretalx-build](https://github.com/eurofurence/events-pretalx-build) is a fork of the main Docker repository focused on podman and quadlet instead of docker-compose.
- [nixcon-vps](https://github.com/nixcon/nixcon-vps) is the Nix configuration for pretalx for NixCon.
- [pretalx-chart](https://github.com/hanthor/pretalx-chart) is a Helm chart for the pretalx Docker image.
- [pretalx-deploy-kcd-sfbayarea](https://github.com/reylejano/pretalx-deploy-kcd-sfbayarea) contains a K8s manifest and a Helm chart for deploying and managing pretalx.
- [pretalx-docker](https://github.com/pretalx/pretalx-docker) is a community-maintained Docker (and docker-compose) setup. You can find other Docker setups [here](https://github.com/td00/pretalx-docker), [here](https://github.com/dockhippie/pretalx) and [here](https://github.com/owncloud-ops/pretalx).
- [pretalx NixOS module](https://search.nixos.org/options?query=services.pretalx)
- [pretalx-openshift](https://github.com/mscherer/pretalx-openshift) provides pretalx configuration for deployment with OpenShift.
- [pretalx-ynh](https://github.com/Azzaare/pretalx_ynh) is a pretalx template for YunoHost.

## Other

- These [Python scripts by FOSDEM](https://github.com/FOSDEM/pretalx-integration/tree/master/scripts) are a good entry-point if you want to learn how to use pretalx's Python shell.
- [Here](https://github.com/s-light/pretalx_hacks/tree/master) is a collection of Greasemonkey scripts to make adjustments (mostly stylesheet changes) to the pretalx schedule editor.