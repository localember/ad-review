# Local Ember Ad Review

## One permanent review link per client

Each client has one permanent path: `/<client-slug>/` (for example `/amc/` and `/anthony-medical/`).

- The permanent path always shows the client's current review round.
- A new round replaces the current section on that same page and moves the previous round into the read-only **Archive** section near the bottom of the same page.
- Never create new dated folders (such as `amc-jan-2027/`).
- Each round keeps the same `client` value in the review config, and its `launch_label` names the round (for example "January 4, 2027"). The review-config webhook stays unchanged.
- Older dated links (`/amc-jan-2027/`, `/anthony-medical-dec-2026/`) are instant redirect pages to the permanent path, so links already sent to clients keep working. Leave those redirect pages in place.
- Every page stays `noindex,nofollow`.
