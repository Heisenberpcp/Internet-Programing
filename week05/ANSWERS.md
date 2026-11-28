# Explain it

1. In development, the Vite dev server serves the app shell for `/events/2`; Vue Router then renders that route in the browser and the app fetches the event data from the API. In production, the web server must be configured to serve `index.html` as a fallback for SPA routes that are not actual files.

2. Yes. A student can bypass the UI guard and send a direct `POST` request to the event-creation API. The server must authenticate and authorize the request, allowing only organisers to create events.

3. Vue Router can reuse the same `EventDetailPage` instance when navigating from one event ID to another. `onMounted` alone runs only for the initial mount, so the page would continue showing the previous event instead of loading the new ID.

4. `storeToRefs(store)` preserves reactivity when store state or getters are destructured into local variables. Directly destructuring `events` from the Pinia store would lose that reactive connection.

5. If the booking POST succeeds but the seat-count PATCH fails, a booking exists while the event still reports the old availability. The server can prevent this inconsistency by performing both database updates in a single transaction.
