1. DELETE /events/2 returns 204 and the second call returns 404. Is DELETE still idempotent? Explain what idempotent means.
> Yes. Idempotent means repeating an operation has the same overall effect on server state as doing it once; after the first request deletes event 2, another request leaves it deleted, even though it returns 404 instead of 204.

2. The Vue app on port 5173 calls the API on port 3000. Which program blocks the response when CORS is not configured, and why can curl read it anyway?
> The browser blocks the Vue app's JavaScript from reading a cross-origin response when the API does not allow the Vue origin; the API server may still send the response. `curl` can read it because it is an HTTP client, not a browser, and does not enforce the browser's CORS policy.

3. EventsController never writes new EventsService(). Who creates the service, when, and how many are created?
> NestJS's dependency-injection container creates `EventsService` while bootstrapping the application and injects it into `EventsController` (and `BookingsService`). Providers are singleton-scoped by default, so this application has one shared `EventsService` instance.

4. A client sends { "title": "Pitch Night", ..., "booked": 50 }. Which line of code refuses it, and what would happen to booked without it?
> `booked` is not a property of `CreateEventDto`, and the global `ValidationPipe` in `src/setup.ts` sets `forbidNonWhitelisted: true`, which rejects the extra property with HTTP 400. Without the validation/whitelist protection, `EventsService.create()` spreads `dto` after setting `booked: 0`, so a supplied `booked: 50` would overwrite the server's default.

5. Why is the “not enough seats” rule in BookingsService and not in BookingsController or only in the Vue form?
> `BookingsService` owns the booking operation and checks available seats before changing `event.booked`, returning a 409 conflict if there are not enough. Keeping this business rule in the service protects it for every caller, while a controller should handle HTTP mapping and a Vue-only check could be bypassed by direct API requests.