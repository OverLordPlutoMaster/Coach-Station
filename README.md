# Coach Station

Pages for the Drona Aviation Tech Fest activity stations: Pluto Hoop, Code, Build Sprint and Drone Simulator.

| Page | For | What it does |
|---|---|---|
| [`index.html`](index.html) | Coaches | Pick your station, call the next pilot, mark a no-show, record results |
| [`find.html`](find.html) | Visitors | Enter your phone number or email to see your Pilot ID and your place in each queue |
| [`board.html`](board.html) | Big screen | Top 10 at every station, refreshed every 15 seconds. No PIN; shows first names only |

## For coaches

1. Open the coach page and enter the event PIN. Each device asks once.
2. Pick your station. The device remembers it until you tap **Switch**.
3. **Now up** shows the next pilot's name and 4-digit Pilot ID.
   - When their round ends, enter the result and tap **Submit result**.
   - If they aren't there, tap **Not here → priority**. The next pilot plays now, and the missed pilot is called right after.
   - To pick someone else, tap **Call now** next to them in **On deck**. They play now; the pilot who was up keeps their place and goes next.
   - Use **Find ID or name** above On deck to find a pilot in a long line.
4. Made a mistake? Tap **Edit** next to the result in **Completed**.
5. **Leaderboard** shows the top 10 at your station, and under it the leader at every station.

### Pluto Hoop timer

1. Under **Now up**, pick **2 min** or **3 min**, or adjust with **−30s** and **+30s**. The device remembers the time you set.
2. Tap **Start timer** when the pilot takes off. **Pause** and **Reset timer** are there if you need them.
3. When time runs out, the device beeps and says "Rohan, your time is up. Please land the drone."
   Then enter the score as usual. The timer resets for the next pilot.

Keep the volume up and the page open on screen. The timer shows only on the device that started it.

### Build Sprint batches

Any number of pilots build at the same time against one clock. The fastest finisher wins the batch.

1. Pick the batch size: 1 to 5, or **5+** to choose any number up to everyone waiting. Then tap **Set up batch**. It takes the next pilots in line.
   To hand-pick instead, tap **+ Batch** next to anyone in On deck.
2. While the pilots get ready, **Remove** puts a pilot back in their place in line.
   **Not here** sends them to the front for the next batch.
3. Tap **Start the clock**. Tap **STOP** next to each pilot when they finish, or type the time.
   Mark **DNF** for anyone who doesn't finish.
4. Tap **Save batch results**. Each pilot gets their place, such as `48.2s · Won batch of 4` or `55.0s · 2nd of 4`.
   Editing a time later re-ranks the batch.

The leaderboard ranks Build Sprint by fastest time across all batches. DNF and results saved before batches existed as "No Win" don't place.

The screen refreshes every few seconds. New registrations appear on their own.

## For visitors

After registering, open the find page and enter the phone number or email you registered with.
It shows your Pilot ID and how many people are ahead of you at each station you signed up for.
Everyone registered with the same number shows up, for example two kids registered on a parent's phone.

## Updating the Apps Script

After changing [`apps-script/Code.gs`](apps-script/Code.gs), paste it into the Apps Script editor, then **Deploy → Manage deployments → Edit → Version: New version → Deploy**.
That keeps the same `/exec` URL, so the pages need no change.

## Preview

Set `API_URL` to `''` in either page and open it in a browser to try it with demo data.
