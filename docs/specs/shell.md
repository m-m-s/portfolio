# Spec: Site shell (DRAFT)

The shell is everything that wraps every page: the weather/clock line, the footer, door links, page transitions, and the stub pages for each route.

## Weather/clock line

Sits at the top of every page. Typeface: Space Grotesk regular. It has a soft page-colored rim (`halo` in globals.css) so the icon and text stay legible where clouds pass behind them.

**Layout, left to right:** weather icon · condition · temperature · time

Example: `[sun icon] Sunny 58°    06:10:37 PM ET`

**Weather**
- Condition uses the five sky names: Sunny, Partly cloudy, Cloudy, Rainy, Snowy (ids `sunny`, `partly-cloudy`, `cloudy`, `rainy`, `snowy`).
- Temperature in Fahrenheit, shown with the degree sign only (`58°`).
- Icons: one per sky. The set is still to be chosen, so use a simple placeholder icon until then.
- **Night:** while the sun is down over Manhattan (below −0.833°, the published sunrise and sunset), the sun in the Sunny and Partly cloudy icons becomes the moon in tonight's real phase, and Sunny reads **Clear**. The moon is drawn like the sun: only the lit part, outlined, so a full moon is the sun's disc without its rays and a new moon a thin sliver, and the lit side follows the moon (right while waxing, left while waning, as seen from New York). Look outside's live line says "clear" too; the skies it steps through keep their names. Night is worked out in the browser from the sun's position (`isNight` and `nextSunChange` in `features/weather/sun-and-moon.ts`, `useMoon` in `features/weather/use-moon.ts`): one timer is set for the next sunrise or sunset, rechecked when a tab comes back, so it switches to the minute regardless of the weather cache. The house shadow switches to moonlight by the same rule. The server can't know, so it renders day; the line is still hidden until it fades in with the sky, by which time the browser has set it.

**Time**
- New York time, 12-hour with seconds, leading zero on the hour, followed by `ET` (`06:10:37 PM ET`).
- Computed in the browser with `Intl` and the `America/New_York` time zone, ticking every second. On page load the whole line and the footer fade in with the sky (see sky.md).
- The clock renders in the browser only, so the server's time never flashes on screen. Reserve its width on first render so the line doesn't shift when it appears.

**Weather data**
- A cached server function (`getWeather()` in `features/weather/`) fetches current weather for Manhattan (latitude 40.7831, longitude -73.9712) from Open-Meteo (`temperature_unit=fahrenheit`, current `temperature_2m` and `weather_code`). The weather is rendered into the page, so it's there on load.
- Caching: fresh for 15 minutes, refreshed in the background after that, discarded after 1 hour (the next visitor waits briefly for live weather). Nothing is fetched without visitors.
- A tab left open for an hour refreshes its data in place, only while the tab is visible.
- The same data feeds both this line and the homepage sky, from one fetch.
- If the fetch fails, the line and the sky both show Sunny (without a temperature). A failure is cached for only 5 minutes, so the next visit retries soon.

**Weather code → sky**

| Open-Meteo codes | Sky |
|---|---|
| 0, 1 (clear, mainly clear) | Sunny |
| 2 (partly cloudy) | Partly cloudy |
| 3 (overcast), 45, 48 (fog) | Cloudy |
| 51–57 (drizzle), 61–67 (rain, freezing rain), 80–82 (showers), 95–99 (thunderstorms) | Rainy |
| 71–77 (snow), 85–86 (snow showers) | Snowy |

**To revisit when the weather is finalized**
- Mainly clear (code 1) is grouped with Sunny for now. Maggie may try a version with a few wisps.
- Fog (45, 48) shows Cloudy for now. Maggie is deciding whether fog gets its own sky.

## Shell margins
The house logo and the weather/clock line sit in the top corners, and the footer in the bottom right, at the same distance from the edges: 1rem on a phone, 2rem from 640px, 3rem from 1024px and 4rem from 1536px (with matching room above the header and below the footer), so they don't crowd the edges of a wide screen. The weather/clock line and footer text is 14px, and 16px from 1536px; the house logo is 20px tall, and 24px from 1536px.

## Footer

Text links, written out: `Email   LinkedIn   GitHub`, 1.8em apart on a phone and 3.6em from 640px. Typeface: Space Grotesk regular.

- Email → `mailto:maggiemshen@gmail.com`
- LinkedIn → https://www.linkedin.com/in/shenmaggie/
- GitHub → https://github.com/m-m-s
- Appears bottom right on every page. On the three project pages it sits at the very end of the page.
- One footer component, placed the same way on every page that has it.

## Door links

A reusable `DoorLink` component for every big bold link (Switzer bold), on any page. Small links inside running text (like the About paragraphs) are not doors: they underline on hover, and switch pages without the camera walk, even into a room.

- **Click:** the link text swings open like a door, hinged on its left edge, outward toward the viewer. Only the text swings. The swing is smooth, not floppy (0.45s to start). The camera starts moving the instant the link is clicked, and the door swings open while the camera pushes in (full overlap, no pause). The door is a slab in the page color with the word on it, with some room around the letters (invisible at rest). It's cut from the page: behind it is the paper underneath, a shade darker and recessed with a soft shadow along the cut. The door casts a soft shadow.
- **Coming back:** the page you return to loads normally, with every door closed. No reverse swing.
- **Look:** styled the same as the text around it. On hover the word swings slightly ajar instead of underlining.
- **Idle swing (homepage):** the links take turns doing a small swing to invite a click, starting with Product Engineer (the projects), then Photographer and Maggie Shen, looping. Each idle swing opens slowly (about 2s), lingers open for half a second, then drifts shut (about 2.5s). Its shadow and the doorway fade out over the last part of the close and are gone just before it shuts, so the slab settles flat into the page. On a fresh load the first swing comes 0.3s after the house has settled from its walk-up, whatever the visitor is doing, so it shows early that the words are links. Arriving from another page, the first swing comes after 5 seconds idle, and each later one 5 seconds after the last one shuts; any activity (mouse, scroll, keys) between swings restarts that wait. The cycle pauses while the visitor hovers a link or the tab is hidden.
- **Reduced motion:** the swing becomes a fade.

**Page titles**
- Each page has its own title, so tabs, history and bookmarks tell the rooms apart and screen readers announce the room on arrival: `About · Maggie Shen`, `Projects · Maggie Shen`, `Photography · Maggie Shen`, and each project page under its name from `content/projects.ts` (`Film Jousting · Maggie Shen`). The homepage is just `Maggie Shen`. The ` · Maggie Shen` ending is a template in `app/layout.tsx`.

**House logo**
- The house logo goes home from every page, alongside the browser back button.
- It stays in its corner while the page scrolls (fixed at the header's inset), so the way home is always at hand on long pages; the weather/clock line scrolls away with the page. It has the page-colored rim (`halo`), so it stays legible over text and photos passing under it.
- It swings open like a door when clicked, using the same `DoorLink` motion.
- Its shape is the homepage house outline (chimney, roof slope, body), traced from the intro at desktop size and rounded. It has no slab: only the house itself swings, over a doorway cut to the logo's shape, so nothing shows around it on any wall color. The favicon (`app/icon.svg`) is the same shape, its edges on whole pixels at 16px and 32px so they stay sharp in a tab, in ink, switching to the page color when the browser is in dark mode so it shows on a dark tab bar.

## Page transitions

The camera walks up to, into and out of rooms. Built with the View Transitions API. Everything here is a starting point to test and tune in the browser.

- **Arriving at the homepage fresh** (typed URL, link from elsewhere, refresh): the intro text comes into view from far away, like walking up to a house.
- **Entering a room:** one continuous camera move from the click. The old page zooms forward gently while its door swings open, then it crossfades evenly into the new page, which keeps zooming the same way and slows into place. It should read as a single action, not one page leaving and then another arriving.
- **Going home from a room:** the same single move in reverse: the old page shrinks back slightly and crossfades into the homepage, which comes down to size the same way. This replaces the walk-up.
- **Going deeper** (Projects page → a project page): the same push forward, like stepping closer to one piece on the shelf. Coming back out pulls back the same way.
- **Duration:** about 0.8 seconds from the click, snappy rather than fadey: the door swings over 0.45s, and the pages crossfade quickly (0.15s, from 0.35s) while both keep zooming. Tuned in the browser. Nothing on the new page moves in until the old page is gone (`--arrive`, 0.5s): a project page's blocks settle in and Photography's rows slide in from then.
- **Between project pages** (the links to other projects at the end of each one): no camera move. The old page fades out over the crossfade, just as it was on screen, then the new page's title, facts and blocks settle in, one after another.
- **Direction comes from page depth** (`/` is 0, rooms 1, project pages 2): deeper pushes in, shallower pulls back, same depth pushes in, except pages side by side under the same parent (project pages), which go across. This covers the browser's back and forward buttons too.
- **Back/forward** start at the top of the page instead of restoring the scroll position (the price of animating them). A phone's swipe-back gesture keeps the browser's own animation instead.
- The weather/clock line and footer stay still while the rest of the page moves.
- **The sky** stays still too, and only fades: from the whole sky on Home to just the window in a room, in step with the rooms' crossfade (see sky.md).
- **Only walks between rooms animate:** door links and the back and forward buttons mark their navigation as a walk (inline text links don't) (`ROOM_WALK` in `features/transitions/direction.ts`), and only those play the room transition. React can start a page transition on its own (when the page first loads, and when the weather refreshes), and those show no animation, so nothing ever covers the walk-up.
- Timings are CSS variables in `app/globals.css` (`--door-swing`, `--camera`, `--walk-up`, `--door-nudge`).
- **Reduced motion:** a simple fade.

## To revisit: the doorway shows the room behind it
Shelved until the pages have real content (with stub pages, the room behind every door looks the same). The plan:
- Treat each page as a sheet lying on the next page, with the door cut out of it.
- **Hover and idle swing:** the doorway shows a screenshot of the destination page, pinned to the viewport (`background-attachment: fixed`), so the hole shows the part of the next page that sits at that spot. iPhone Safari ignores fixed backgrounds, so there it sits relative to the door instead.
- **Click:** no crossfade. The new page sits under the old one; the old page's snapshot gets a hole cut where the door was (a CSS `mask`), and it zooms toward the door until the hole fills the screen, so you walk through the doorway into the room. The new page grows slightly (0.9× to 1×) at a slower rate for depth. Going back out keeps the reverse move.
- **Screenshots:** an `npm run door-previews` script (Playwright) captures every page at desktop and phone sizes into `public/doors/`; rerun it when a page changes and commit the images.
- Watch for a small jump in the doorway at the click, where the still screenshot switches to the live page.

## Stub pages

Every route from CLAUDE.md exists from the start, with the shell around it and a placeholder heading (`[COPY: page name]`). That way the weather/clock line, footer, door links and transitions can be built and tested before any real page content exists.

## Film Jousting wake-up

- On the first page load of a visit, the browser sends one request to Film Jousting's backend to wake it from Render's sleep.
- It runs quietly in the background: the site's own loading never waits on it, and nothing shows if it fails.
- Call `GET https://filmjousting.onrender.com/api/health` (the same health route Film Jousting's own frontend calls on load). The server allows requests from any origin, so it works from maggiemshen.com as is.

## Done when
- Every route loads inside the shell, on phone and desktop.
- The clock ticks in New York time, and the weather line shows live NYC weather (or Sunny if the fetch fails).
- The footer shows on the right pages, and its links work.
- Every door link and the house logo swing open, and the homepage idle swing cycles through the three links.
- Transitions play: walk-up on a fresh homepage visit, push forward into rooms and deeper, pull back out, each as one smooth move.
- Reduced motion turns the swings and transitions into fades.
