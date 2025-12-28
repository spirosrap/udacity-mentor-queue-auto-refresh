# Udacity Mentor Dashboard — Auto Refresh Queues (Tampermonkey)

A Tampermonkey userscript that auto-refreshes the **Reviews** and **Questions** queues on Udacity’s Mentor Dashboard every **5 minutes**, and **stops automatically** when a review is assigned (i.e., the **Reviews “Refresh”** button is no longer available/usable).

## What it does

- **Refreshes**: Clicks **Refresh** for **Reviews** and **Questions** every 5 minutes.
- **Stops automatically**: When the **Reviews Refresh** button is missing/disabled consistently (typical when you’re assigned a review and taken out of the queue).
- **Status badge**: Shows a bottom-right badge with RUNNING/STOPPED + last/next refresh.
- **Survives reloads**: Persists the next scheduled refresh time in `localStorage`, so refreshing the page doesn’t reset the countdown.

## Install (Tampermonkey)

1. Install **Tampermonkey** from the browser extension store.
2. Open **Tampermonkey Dashboard** → **Create a new script**.
3. Copy/paste the contents of `udacity-mentor-auto-refresh.user.js` into the editor.
4. **Save**.
5. Visit: `https://mentor-dashboard.udacity.com/queue/overview`

## Brave setup (important)

In **Brave**, userscripts won’t inject unless you enable user scripts:

1. Open `brave://extensions`
2. Turn **Developer mode** **ON**
3. Open **Tampermonkey → Details**
4. Turn **Allow user scripts** **ON**
5. (Recommended) Set **Site access** to allow `mentor-dashboard.udacity.com`

## How to confirm it’s working

- **Badge**: Look for the bottom-right badge:
  - `Auto Refresh: RUNNING`
  - `Last: ...`
  - `Next in: ...`

- **Console** (DevTools → Console, on the Udacity page):

```js
window.__UDACITY_AUTO_REFRESH__?.getState?.()
```

You should see fields like `lastRunAtMs` and `nextRunAtMs`.

## Customize

Open `udacity-mentor-auto-refresh.user.js` in Tampermonkey and adjust:

- **Refresh interval**: change `REFRESH_EVERY_MS` (default is 5 minutes).
- **Badge visibility**: set `SHOW_BADGE = false` to hide the on-page badge.

## Troubleshooting

- **No badge + console state is `undefined`**:
  - The script is not injecting. In Brave, ensure **Allow user scripts** is ON (see above).
  - Make sure you’re checking DevTools **on the Udacity tab**, not on a `chrome-extension://` page.

- **Stops even though you’re still in queue**:
  - The script uses a conservative “missing/disabled streak” for the Reviews refresh button to avoid false stops. If Udacity changes the UI, the button detection may need adjustment.

## Files

- `udacity-mentor-auto-refresh.user.js`: the userscript
- `README.md`: this documentation


