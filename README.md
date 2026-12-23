# Namaste React

A minimal React project that demonstrates how React elements can be created with `React.createElement`.
It renders a nested set of headings into the browser using React 18 loaded from a CDN.

## Key Features

- Builds a nested UI with `React.createElement`
- Renders the React element tree into the page with `ReactDOM.createRoot`
- Includes a small CSS example for styling
- Runs as a static site without a build step

## Tech Stack

- HTML5
- CSS3
- JavaScript
- React 18 and ReactDOM 18 (UMD builds loaded from [unpkg](https://unpkg.com/))

## Project Structure

```text
namaste-react/
├── App.js       # Creates and renders the React element tree
├── index.html   # Page entry point and React CDN scripts
├── style.css    # Styles for the page
└── README.md
```

## Run Locally

1. Clone the repository and move into the project directory:

   ```bash
   git clone https://github.com/LogicLover123/namaste-react.git
   cd namaste-react
   ```

2. No package installation is needed. React and ReactDOM are loaded from unpkg in `index.html`; an internet connection is required.

3. Start a local static server. With Python 3:

   ```bash
   python3 -m http.server 8000
   ```

4. Open [http://localhost:8000](http://localhost:8000) in your browser. Stop the server with `Ctrl+C`.

## Screenshots & Demo

- **Screenshot:** _Add a screenshot here._
- **Live demo:** _Add a deployed project URL here._
