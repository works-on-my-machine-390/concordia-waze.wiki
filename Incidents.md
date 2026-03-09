> What? Incidents? In a school project?

Yes, because almost inevitably, we wrote bad code that screwed us over *a bit too hard*.

# Google API Overuse - February 24th

## Summary

The combination of two faulty code changes made a basic frontend flow (opening the search) cause a high number of requests to the Google Places API - more precisely, the Place Details Enterprise SKU. This resulted in > 185 CAD worth of our free trial credits being used needlessly on Details calls.

## How the issue was discovered and investigated
- On February 24th, @catalexandre posted the Free trial credit usage on our team Discord server.
<img width="507" height="272" alt="image" src="https://github.com/user-attachments/assets/b038dda7-ce8d-47fd-a704-23c0efc53ca1" />

- 3 members, @eplxy, @VictorBruson, @catalexandre began investigating at 3:13 pm, and found the root cause by 4:22pm.
- The issue was investigated by using Google Cloud Console's billing and usage dashboards to find the culprit SKU, then checking what parts of our source code triggered them. Tests were checked in the process (as it was thought that the high volume of requests was due to automated tests, however no evidence was found that the tests were making real Google API calls).

## What led to the incident
1. The frontend change: https://github.com/works-on-my-machine-390/concordia-waze/pull/183. The search was implemented by querying `/buildings/:code` to get sufficient info on all search buildings to list them as results. This made it so that essentially, each time you opened the search page by clicking on the search bar, you would make ~69 calls (one per Concordia building) to the backend.
2. The backend change: https://github.com/works-on-my-machine-390/concordia-waze/pull/161. The opening hours were added to the same endpoint `/buildings/:code`. The way this was implemented was by making a call to the Google Places API for the opening hours field, which fell under the "Places API Place Details Enterprise" SKU, as listed in the [Google Places API documentation](https://developers.google.com/maps/documentation/places/web-service/place-details#fieldmask).

Combining 69+ requests per search bar click to the backend, that handled them by making 1 call per request to the Google Places API costing ~27 CAD per 1000 credits was what caused this vulnerability.

## The aftermath
12800 + calls to the Places Details API were made in the span of 6 days.

More than 239 CAD worth of free trial credits were used between February 18th and 24th
<img width="561" height="158" alt="image" src="https://github.com/user-attachments/assets/fe097836-f597-4d1c-8bdc-d7a851a29d6e" />

The spike occurred on the 19th, which was when the frontend change was merged to dev.

<img width="1181" height="870" alt="image" src="https://github.com/user-attachments/assets/eb8f0703-801e-4f27-86fc-df4ab8e60570" />

## Action items
Two bug fixes to be made immediately (one was already being taken care of, coincidentally)
- [ ] Frontend: https://github.com/works-on-my-machine-390/concordia-waze/issues/218
- [ ] Backend: https://github.com/works-on-my-machine-390/concordia-waze/issues/219

### Additional mitigation (Rate limiting)

As an additional safeguard, a backend rate limiter was implemented to prevent excessive calls to endpoints that trigger external APIs (such as Google Places).

PR: https://github.com/works-on-my-machine-390/concordia-waze/pull/232  
Issue: https://github.com/works-on-my-machine-390/concordia-waze/issues/220

The rate limiter is implemented as middleware and applies an IP-based limit to requests hitting these endpoints. When the limit is exceeded, the API returns `429 Too Many Requests`.

This was added so that similar regressions would be less likely to cause large spikes in external API usage again.