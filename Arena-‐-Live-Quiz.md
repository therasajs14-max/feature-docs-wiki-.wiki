Arena is a host-driven live quiz where Candidates join using a room code, answer questions one by one, and see a leaderboard between questions. It is the only part of the platform that uses WebSockets.

Arena is controlled by the `arena_live` feature flag and is off by default. When the flag is off, every Arena API route returns `404` instead of returning a disabled state. This prevents the API from exposing that the module exists.

## The Pieces

| **Component** | **Purpose** |
|---|---|
| `Canvas` | The authored quiz containing questions, options, points, and settings. |
| `ArenaSession` | Represents one live run of a Canvas and is attached to an Event. |
| `ArenaParticipant` | Represents one person in the room using an alias. |
| `ArenaSubmission` | Records one answer to one question. |
| `ArenaIntegritySignal` | Records a focus-loss or exit action during the quiz. |

`CanvasMode` determines whether the quiz is scored:

- **Anonymous** — The run is not scored.
- **Points** — The run is scored and can produce a leaderboard.

## Running a Session

The host controls the live Arena session through the session control area.

The session moves through the following states:

| **Current State** | **Action** | **Next State** |
|---|---|---|
| **Draft** | `liveOn` | **Lobby** |
| **Lobby** | `start` | **Countdown** |
| **Countdown** | — | **Question Active** |
| **Question Active** | `closeQuestion` | **Question Closed / Leaderboard** |
| **Question Closed / Leaderboard** | `next` | **Next Question** |
| **Next Question** | — | **Question Active** |
| **Question Closed / Leaderboard** | `next` on last question | **Ended** |