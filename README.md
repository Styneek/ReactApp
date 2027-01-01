# WorldWise

A React app for saving the cities you have visited. You click a place on the map, add a date and notes, and it appears in your list of cities and countries.

I built it while following Jonas Schmedtmann's React course, to practise routing, state management and working with an API.

**Stack:** React 18, React Router, Context API with `useReducer`, Leaflet, CSS Modules, Vite

![WorldWise home page](docs/home.jpg)

## Features

- Interactive map: click to add a city, or use your current location
- City and country name filled in from the coordinates (BigDataCloud API)
- Add, view and delete cities through a REST API (`json-server`)
- Login page and protected routes (demo only, with a hard-coded user)
- Pages loaded on demand with `React.lazy`

## Run it

```bash
git clone https://github.com/Styneek/ReactApp.git
cd ReactApp/worldwiseapp
npm install
npm run server   # API on port 9000
npm run dev      # app, in a second terminal
```

The demo login is already filled in on the login page.
