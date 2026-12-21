# IIMT Tech Hub

**[Live Demo](https://iimt-tech-hub.vercel.app/)** · [Search Events](https://iimt-tech-hub.vercel.app/#explore) · [Event Archive](https://iimt-tech-hub.vercel.app/#past)

IIMT Tech Hub helps students at IIMT University in Meerut find tech events, check participation rules, and follow registration links. It brings workshops, hackathons, AI sessions, and project festivals together in a single page built with HTML, CSS, and vanilla JavaScript.

## Try it out

Open [Search & Filter](https://iimt-tech-hub.vercel.app/#explore), type **Git Together**, and select **View Details** to see the workshop topics and venue. For a larger event, the [Bharat Uday 3.0 guide](https://iimt-tech-hub.vercel.app/#details) lists project themes, team rules, fees, and judging criteria.

## Features

- **Upcoming and past events** — See what’s coming up or browse the archive, sorted from newest to oldest.
- **Search and filters** — Search by title and narrow results by category or event status.
- **Live countdowns** — See how long remains until a confirmed event starts. Events with unverified dates show a warning.
- **Event details** — Select **View Details** on an event card to check the schedule, venue, organiser, eligibility, and prizes.
- **Registration links** — Follow the organiser’s link when available. Once an event ends, the site marks registration as closed.

## Run locally

Clone the repository and open the project folder.

```bash
git clone https://github.com/jnvi143/IIMT-tech-hub.git
cd IIMT-tech-hub
```

Open `index.html` in a browser. The site runs without a build step, package installation, or backend server.

## Project structure

| File | Purpose |
| --- | --- |
| [index.html](./index.html) | Page layout, navigation, and event sections |
| [styles.css](./styles.css) | Typography, layout, and visual styles |
| [events.js](./events.js) | Event listings and Bharat Uday guide content |
| [app.js](./app.js) | Event cards, search, filters, countdowns, and detail dialogs |
| `*.jpg` | Event posters stored in the project root |

## Add an event

1. In [events.js](./events.js), copy a non-featured entry in the `EVENTS` array and give it a unique `id`.
2. Update the title, venue, organiser, and description. Choose categories from `workshop`, `hackathon`, `ai`, `community`, and `fest`.
3. Set `start` and `end` using ISO 8601 timestamps with the IST offset, such as `2027-01-15T10:00:00+05:30`. Update the display fields `date` and `time` to match.
4. Set `poster` to the image filename and `registration` to the organiser’s URL. Use `null` for either value if unavailable.
5. Reload the page and search for the new event by title. Check its details and confirm it appears in the correct section.

## Roadmap

- Student accounts and in-site registration
- Event reminders and notifications
- An admin dashboard for managing listings

## Author

**[Janvi Verma](https://github.com/jnvi143)** · BCA, IIMT University
