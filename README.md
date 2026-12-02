# Ticket Finder

An event search app built with React and the Ticketmaster Discovery API. Search by artist, city or date, filter results by price, and open an event to see its details and buy tickets on Ticketmaster.

**Live demo:** https://ticket-finder-one.vercel.app

![Screenshot of Ticket Finder](./screenshot.png)

## Features

- Keyword search across artists, venues, cities and dates
- Price filter slider that keeps events whose price range includes the selected value
- Skeleton placeholders while results load
- Event details view with date, venue, images and a link to buy tickets on Ticketmaster
- The last search is saved in `localStorage`
- Responsive layout

## Tech stack

React 18, React Router 6, Create React App (`react-scripts` 5), Font Awesome, plain CSS, [Ticketmaster Discovery API v2](https://developer.ticketmaster.com/products-and-docs/apis/discovery-api/v2/).

## Getting started

Requires Node.js 18+ and a free Ticketmaster API key from the [developer portal](https://developer-acct.ticketmaster.com/user/register).

```bash
git clone https://github.com/findmakram/ticket-finder.git
cd ticket-finder
npm install
cp .env.example .env   # then set REACT_APP_TICKETMASTER_API_KEY
npm start              # http://localhost:3000
```

### Environment variables

| Variable | Description |
| --- | --- |
| `REACT_APP_TICKETMASTER_API_KEY` | Ticketmaster Discovery API consumer key |

Create React App embeds `REACT_APP_*` values in the browser bundle, so this keeps the key out of git but does not hide it from visitors. Set it in your hosting provider's environment settings (for example, Vercel → Settings → Environment Variables). To keep it fully private, call the API through a serverless function.

## Scripts

| Script | Description |
| --- | --- |
| `npm start` | Start the dev server |
| `npm test` | Run tests in watch mode |
| `npm run build` | Production build in `build/` |

## Project structure

```
src/pages/Home.jsx      Landing page and search box
src/pages/Search.jsx    API calls, results, price filter
src/ui/EventDetails.jsx Event detail view
src/components/         Nav, Header, Landing, Event, RangeSlider, PostSkeleton
```

## Author

Makram Ibrahim: [findmak.com](https://www.findmak.com) · [GitHub](https://github.com/findmakram) · [LinkedIn](https://www.linkedin.com/in/mak-ibrahim/)
