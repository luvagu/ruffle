# Raffle draw · Sorteo

A live raffle draw that runs in the browser, in Spanish (default) or English. The whole app is one HTML file with vanilla JavaScript: no build step, no dependencies to install and no server.

**Live demo: <https://luvagu.github.io/ruffle/>**

## Features

- **Tickets and winners:** 100 tickets and 5 winners by default; configurable from 2 to 1,000 tickets and 1 to 25 winners. No ticket can win twice.
- **Ticket sales:** mark tickets sold or unsold one by one, all at once or by range (`1-40, 55`). Add buyer names, one `12 Ana Pérez` per line.
- **Close sales:** hide the sales tools and lock the board while you run the draw.
- **The draw:** spinning reel with sound and confetti, a spin time of 3 to 20 seconds, and 1st prize first or grand prize last.
- **Auto draw:** draws the next winner after a pause of 3 to 300 seconds, with a cancel button.
- **Absent winners:** void the last winner and draw that prize again. The voided ticket stays on record.
- **Prizes and results:** name each prize, then copy the results or download them as CSV.
- **Presentation:** editable event title, full screen, light and dark themes, reduced-motion support.

## Running a raffle

1. Open the [live demo](https://luvagu.github.io/ruffle/), or download `raffle-draw.html` and open it in your browser.
2. In **Ajustes** (Settings), choose the language, the number of tickets and winners, and any other options.
3. Mark the sold tickets, one by one, by range or all at once. All tickets start as unsold, and the draw stays disabled until at least as many tickets as winners are sold.
4. Press **Cerrar venta** (Close sales).
5. Press **Sortear** (Draw), or start the auto draw if you enabled it.
6. Copy or download the results.

| Key | Action |
|---|---|
| <kbd>Space</kbd> | Draw the next winner |
| <kbd>M</kbd> | Turn sound on or off |
| <kbd>F</kbd> | Enter or leave full screen |

## Saved data

Settings, ticket status, buyer names and results are saved in your browser's local storage. The app does not upload them anywhere.

- A refresh keeps your progress, including a winner picked while the reel was still spinning.
- Data does not move between browsers or devices. The downloaded file and the live demo each keep their own.
- Use one tab at a time: two open tabs overwrite each other's data.
- **Reiniciar sorteo** (Reset raffle) marks every ticket unsold unless you choose to keep the sales or mark them all sold.
- Clearing the browser's site data erases the raffle, so export the results when you finish.

## Fairness

Winners are picked with the browser's cryptographic random number generator (`crypto.getRandomValues`), using rejection sampling to avoid bias. The reel animation only reveals a ticket that has already been picked and saved.

The app runs entirely on the organiser's device, so it does not provide an independent audit trail.

## Offline use

The app loads its two fonts from Google Fonts. Without a connection it still works, using fallback fonts.

## Files

| File | Purpose |
|---|---|
| `raffle-draw.html` | The app |
| `index.html` | Redirects the site's root address to the app |
