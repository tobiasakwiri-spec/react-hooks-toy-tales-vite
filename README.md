## Toy Tales

A React single-page application that allows users to browse Pixar toys, add new toys, like existing toys, and donate (delete) toys with full CRUD persistence via a `json-server` backend.

## Features

- **View All Toys (`GET`):** Fetches and renders all toys from the backend on initial page load.
- **Add a New Toy (`POST`):** Toggles a controlled form to create a new toy (`likes: 0`)  and adds it to the list immediately.
- **Like a Toy (`PATCH`):** Increments a toy's like count on the backend and updates the UI in place while preserving list order.
- **Donate a Toy (`DELETE`):** Deletes a toy from the backend and removes its card from the page.

## Screenshots
![Toy Tales Home](./screenshots/Homepage.png)
![Add a Toy Form](./screenshots/Add-toy.png)

## Setup & Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/tobiasakwiri-spec/react-hooks-toy-tales-vite.git
   cd react-hooks-toy-tales-vite

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the JSON server backend
   ```bash
   npm run server
   ```

4. Start the React development server (in a separate terminal):
   ```bash
   npm run dev
   ```

   
