# ValleyHelp

**Community resources, emergency contacts and local events in one place.**

ValleyHelp is a mobile-friendly web app designed to make community resources easier to find across California's Central Valley. It brings important contacts, nearby resource listings and community events together in one simple interface.

**Live Website:** https://nayanikav-spec.github.io/valley.help/

## Features

### 1. Contacts
- Quick access to emergency services such as (911).
- Important hotlines, including 988, Poison Control and the National Domestic Violence Hotline.
- Heat and air-quality alerts based on live weather and air-quality data from the Open-Meteo API.
- Direct calling links for supported phone numbers.

### 2. Places
- Browse hospital and cooling/clean-air resource listings.
- Filter listings by town.
- View addresses, phone numbers and listed hours.
- Open directions through Google Maps.

### 3. Community Events
- Browse community event listings.
- Submit new events with a title, date, location, description and optional photo.
- Confirm events through community submissions.

## Technology

ValleyHelp was built using:
- **HTML** for the app structure.
- **CSS** for styling and responsive layouts.
- **JavaScript** for app functionality and interactions.
- **Open-Meteo API** for weather and air-quality information.
- **GitHub Pages** for public deployment.

The app is designed as a Progressive Web App (PWA), with a web manifest and app icons for supported home-screen installations.

## Running Locally

You can run ValleyHelp on your computer without installing additional packages.

1. Clone the repository:

   ```bash
   git clone https://github.com/nayanikav-spec/valley.help.git
   ```

2. Open the project folder:

   ```bash
   cd valley.help
   ```

3. Start a local server:

   ```bash
   python3 -m http.server 8000
   ```

4. Open this address in your browser:

   `http://localhost:8000`

To preview the heat alert, add `?demo=heat` to the address. To preview the air-quality alert, use `?demo=smoke`.

## Project Structure

- `index.html` — Main app layout and navigation.
- `style.css` — App styling and responsive design.
- `app.js` — App interactions, event handling and alert functionality.
- `data.js` — Resource listings, sample events and town coordinates.
- `manifest.webmanifest` — Progressive Web App configuration.

## Current Limitations

ValleyHelp is an evolving community-resource project.

- Event submissions and confirmations currently exist only in the browser session and are not stored in a shared database.
- Sample event listings are demonstrations, not confirmed upcoming events.
- Resource information and operating hours should be independently verified before visiting.
- Weather and air-quality alerts are informational and are not official emergency notifications.

## Contributing

Contributions and suggestions are welcome. You can open an issue or submit a pull request through this repository.

## Disclaimer

ValleyHelp is an informational community resource. It is not a replacement for official emergency notifications, professional medical advice or direct confirmation from listed facilities.

Call 911 for immediate emergencies.

---

**Repository:** https://github.com/nayanikav-spec/valley.help
