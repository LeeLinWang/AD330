# ROAM — Travel by Feeling

A four-minute classroom presentation beside a fully interactive mobile travel-social prototype.

## Present

Open `index.html` in a browser, or serve this folder with:

```sh
python -m http.server 8765
```

Then visit `http://localhost:8765/`. No build step, login or API key is required.

Click **Next** at the bottom right. Eleven questions receive one direct answer and three short points each. Suggested timings total **240 seconds**. The mockup changes with the question. Clicking inside the phone pauses the current automatic demonstration so you can explore; the next question resumes the guided flow. Arrow keys also navigate the questions.

**Chapters** jumps to any question. **Explore freely** opens the app without the explanation panel; **Resume walkthrough** returns to the presentation. The demo user is **John Doe**. The titles follow the eleven questions discussed for this project; they are not an independently verified lecturer rubric.

## Presentation timing

| Question | Seconds |
|---|---:|
| What is ROAM, and what problem does it solve? | 20 |
| Who is it designed for? | 20 |
| What makes it innovative and enjoyable? | 25 |
| How does personalization work? | 25 |
| Why is it a social media platform? | 20 |
| How is it inclusive and accessible? | 20 |
| How does it protect users? | 25 |
| How does it protect privacy and wellbeing? | 25 |
| How is it socially responsible? | 20 |
| How will it earn money ethically? | 20 |
| Does the prototype demonstrate the idea successfully? | 20 |

## Working prototype features

- Optional simulated account consent, editable onboarding and Travel DNA.
- JavaScript recommendation scoring; access and dietary constraints filter before ranking.
- Clickable map markers over a locally saved Shanghai map screenshot, mood changes and simulated time-dependent crowd overlays.
- Local postcards, photo upload, replies, letters, saves, private reactions and itinerary additions.
- Multi-day planning, activity changes, rain replanning and simulated group Blend.
- Report, hide, block and mute controls; simulated safety interventions and appeals.
- Privacy controls, local-data export, text size, contrast, reduced motion and wellbeing settings.
- Simulated Plus trial without payment, subscription or renewal.

Normal app data uses `localStorage` under `roam-demo`. Guided presentation data uses `roam-presentation-demo`, so the classroom walkthrough does not replace existing app data. **Profile → Settings → Reset Demo** resets the active demonstration.

## Simulations and production requirements

No real accounts are connected, no post is sent to another person, and no moderator receives reports. Friends, inferred interests, venue hours, access information, costs, journey times and crowds are illustrative. The map screenshot is static: custom ROAM markers work, but panning and live navigation are not provided by the screenshot.

A production service would need secure identity and server-side permissions; approved platform integrations; verified places, access and dietary information; licensed maps, directions, weather and aggregate crowd data; operational moderation and appeals; actual privacy and deletion enforcement; and research with travellers and affected communities. Profile privacy and delayed sharing are demonstration controls, not a deployed server-side access system. Simple text checks are not production-grade moderation. Travel DNA is not a validated psychological assessment. No formal accessibility-conformance audit is claimed.

## Sources and asset credits

The presentation describes a proposed product; it makes no empirical claim that the design improves mental health or solves overtourism.

- [W3C WAI — Accessibility Principles](https://www.w3.org/WAI/fundamentals/accessibility-principles/): design reference for readable, operable and adaptable interfaces. Linked on question 6.
- [Google Maps — Shanghai view](https://www.google.com/maps/@31.229,121.465,13z?hl=en): locally captured map image for this educational demonstration. Original Google Maps and **Map data ©2026 Global** attribution remains visible. ROAM markers and crowd colours are separate simulated layers.
- [Google Geo Guidelines](https://about.google/brand-resource-center/products-and-services/geo-guidelines/): map use and attribution guidance. This screenshot does not grant a licence to launch a commercial mapping service.
- [Shanghai Municipal Government — M50 Creative Park](https://english.shanghai.gov.cn/en-DiveintoShanghai/20261211/396d41f146014753bcdfe121ea128f12.html): place-name and location context. Coordinates remain approximate; entrances and operating details need verification.
- Editorial imagery: [city](https://images.unsplash.com/photo-1548919973-5cef591cdbc9), [street](https://images.unsplash.com/photo-1537531383496-f4749b8032cf), [café](https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb), [art](https://images.unsplash.com/photo-1561214115-f2f134cc4912), [nature](https://images.unsplash.com/photo-1441974231531-c6227db76b6e), [food](https://images.unsplash.com/photo-1563245372-f21724e3856d). Photos illustrate categories and are not verified photographs of every named venue.
- Bundled map libraries: [Leaflet 1.9.4](https://leafletjs.com/) and [Leaflet.heat](https://github.com/Leaflet/Leaflet.heat). Original source headers and licence files are retained. The presentation uses the screenshot layer rather than requesting live map tiles.
- Fonts: optional Google Fonts (DM Sans and Manrope), with system-font fallback. Icons are inline SVG.

## Deployment

Static files are hosted from the root of the repository's `main` branch using GitHub Pages. `.nojekyll` disables Jekyll processing. Keep all files and the `assets/` directory together. No secret or environment configuration is required.
