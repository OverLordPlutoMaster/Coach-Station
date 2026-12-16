# Coach Station

Pages for the Drona Aviation Tech Fest activity stations: Pluto Hoop, Code, Build Sprint and Drone Simulator.

| Page | For | What it does |
|---|---|---|
| [`index.html`](index.html) | Coaches | Pick your station, call the next pilot, mark a no-show, record results |
| [`find.html`](find.html) | Visitors | Enter your phone number or email to see your Pilot ID and your place in each queue |

## For coaches

1. Open the coach page and enter the event PIN. Each device asks once.
2. Pick your station. The device remembers it until you tap **Switch**.
3. **Now up** shows the next pilot's name and 4-digit Pilot ID.
   - When their round ends, enter the result and tap **Submit result**.
   - If they aren't there, tap **Not here → priority**. The next pilot plays now, and the missed pilot is called right after.
4. Made a mistake? Tap **Edit** next to the result in **Completed**.

The screen refreshes every few seconds. New registrations appear on their own.

## For visitors

After registering, open the find page and enter the phone number or email you registered with.
It shows your Pilot ID and how many people are ahead of you at each station you signed up for.
Everyone registered with the same number shows up, for example two kids registered on a parent's phone.

## Preview

Set `API_URL` to `''` in either page and open it in a browser to try it with demo data.
