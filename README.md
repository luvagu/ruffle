# Raffle draw · Sorteo

A live raffle draw that runs in the browser, in Spanish (default) or English. The whole app is one HTML file with vanilla JavaScript: no build step, no dependencies to install and no server.

**Live demo: <https://luvagu.github.io/ruffle/>**

## Features

- **Tickets and winners:** 100 tickets and 5 winners by default; configurable from 2 to 1,000 tickets and 1 to 25 winners. No ticket can win twice.
- **Ticket sales:** click tickets to mark them sold or unsold, or enter buyer names, one line per buyer with one or more numbers (`12 Ana Pérez`, `1,4,7 Luis`). Saving the names marks those tickets sold, and invalid or repeated numbers are rejected. A ticket with a name can't be marked unsold until you remove it from the list. For a name that starts with a number or symbol, add a colon (`12: 2nd B`).
- **Close sales:** after you confirm in a popup that explains the effect, hide the sales tools and lock the board while you run the draw. Neither the draw nor the auto draw can start until sales are closed, and sales can be reopened until the first draw.
- **Locked sales:** once the draw starts, sales can't be reopened. Pressing **Reopen sales** opens a popup that explains why and offers a reset, and unsold tickets are striped with a tooltip. Buyer names of sold tickets stay editable, except on winning and voided tickets, whose names can't be added, changed or removed.
- **The draw:** spinning reel with sound and confetti, a spin time of 3 to 20 seconds, and 1st prize first or grand prize last.
- **Auto draw:** draws the next winner after a pause of 3 to 300 seconds, with a cancel button.
- **Absent winners:** void the last winner and draw that prize again. The voided ticket stays on record.
- **Prizes and results:** name each prize, then copy the results or download them as CSV.
- **Backup and transfer:** export all data as TXT or JSON (copy it or download it) and import it again.
- **Presentation:** editable event title, full screen, light and dark themes, reduced-motion support.

## Running a raffle

1. Open the [live demo](https://luvagu.github.io/ruffle/), or download `raffle-draw.html` and open it in your browser.
2. In **Ajustes** (Settings), choose the language, the number of tickets and winners, and any other options.
3. Mark the sold tickets by clicking them, or enter them with their buyers in **Nombres de compradores** (Buyer names). All tickets start as unsold, and the draw stays disabled until at least as many tickets as winners are sold.
4. Press **Cerrar venta** (Close sales) and confirm. Drawing stays disabled until you do.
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
- Data does not sync between browsers or devices. The downloaded file and the live demo each keep their own. To move a raffle, export it and import it on the other side.
- Use one tab at a time: two open tabs overwrite each other's data.
- **Reiniciar sorteo** (Reset raffle) keeps ticket sales and buyer names unless you choose otherwise. Marking all tickets unsold also clears the names.
- Clearing the browser's site data erases the raffle, so export it when you finish.

## Export and import

The **Datos** (Data) button copies or downloads the whole raffle as TXT or JSON: settings, prize names, sold tickets, buyers, winners and voided tickets. The sound setting is not included.

To import, choose a file or paste the text. The app checks all of it, shows how it differs from the current raffle and asks before replacing anything. Nothing is merged. A file with any problem is rejected as a whole.

The TXT format is plain text in sections, with English section names in both languages:

```
# raffle-draw v1

[raffle]
title = Sorteo
language = es
tickets = 100
winners = 5
order = first
spin seconds = 8
auto draw = no
auto seconds = 10
sales closed = no

[prizes]
1 = TV

[buyers]
1,4,7 Luis
2 Jorge

[sold without name]
5,9

[winners]
prize 1 = ticket 4 | 2026-11-28 18:30:00

[voided]
```

Every ticket listed under `[buyers]` counts as sold.

## Fairness

Winners are picked with the browser's cryptographic random number generator (`crypto.getRandomValues`), using rejection sampling to avoid bias. The reel animation only reveals a ticket that has already been picked and saved.

The app runs entirely on the organiser's device, so it does not provide an independent audit trail. An import sets the results exactly as the file states them, including a file that was edited by hand.

## Offline use

The app loads its two fonts from Google Fonts. Without a connection it still works, using fallback fonts.

## Files

| File | Purpose |
|---|---|
| `raffle-draw.html` | The app |
| `index.html` | Redirects the site's root address to the app |
