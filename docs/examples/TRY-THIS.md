# Complete a Telegram review card

Open a sample draft for Ada & Co. Mark it done and watch the same card make room for the next action.

[Open the sample card](recipient-card.html)
[Video](card-walkthrough.mp4)

The preview runs in a browser with no account or bot token. From a checkout of this documentation branch, run python3 -m http.server 8000 --bind 127.0.0.1 in the repository root and open http://127.0.0.1:8000/docs/examples/.

## 1. Read the draft card

Open the sample card. Find the recipient name above the instructions and locate the green Done button.

**Expected result** — The title says “Draft ready for Ada & Co”. Done is the primary action. Open guide and Later share the same row.

## 2. Mark the draft done

Click Done, or tab to Done and press Enter. Compare the primary button and footer with the initial card.

**Expected result** — Open guide turns green, and Done moves into the footer. The title and draft text stay visible together.

## 3. Reload the completed card

Reload while the completed state is visible. Look below the action row for Reset preview.

**Expected result** — The completed card stays visible after reload. Open guide is still the primary button.

## 4. Reset and repeat

Click Reset preview. Locate Done again and compare the starting card with the first scene in the film.

**Expected result** — The hint and green Done button return. The completed footer disappears, and the page fits a phone screen without horizontal scrolling.

## How we checked what the recipient sees

The template already documented how to set up Postgres and Alembic. The missing example was the other end of the exchange. Once a bot sends a draft, what tells its recipient which action to take? We added Lev’s card pattern next to the setup instructions and used the same sample name in both the template and this preview. The ampersand in Ada & Co also checks that escaped message text reads naturally.

The bot example acknowledges the callback and edits the original Telegram message. A second success message would leave two places to check. The preview reproduces the two states locally. In the transport test we also checked that completion edits the message previously sent. Pressing Done in this browser example only changes the displayed state.

The first review exercised the message payloads, but Chrome had blocked the local file link. We served the committed HTML on loopback and repeated the interaction in WebKit at phone and desktop widths. The fragment in the preview address preserves the completed view across reloads. The browser example demonstrates the visual result. The template code in botspot_101.md covers the real Telegram callback.

We repeated the entire path at 390 and 1360 pixels, captured both states, and used the actual browser interaction for the film. The long holds let a reader find the green button before and after it moves. A reviewer can now repeat the same check from the documentation branch without creating a Telegram bot or sending a message.
