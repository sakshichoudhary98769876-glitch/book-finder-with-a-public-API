# book-finder-with-a-public-API
Objective
Build a responsive web page that searches books using the free Open Library API (no API key required) and displays book covers, titles, authors, and first publication years.
Key Features
API Integration: Uses fetch() and async/await with [https://openlibrary.org/search.json](https://openlibrary.org/search.json), requesting only title,author_name,first_publish_year,cover_i (limit=24).
Card Display: Shows book covers from covers.openlibrary.org, titles, author lists, and first publication years in a responsive grid.
Search & Sort: Includes a search bar plus client-side sorting by Relevance, Title (A–Z), Newest First, and Oldest First.
Error & Fallback Handling: Manages loading/error/empty states, cancels stale requests via AbortController, and provides a placeholder when a cover image is missing or fails to load.
Tech Stack
HTML5, CSS3 (Grid, custom properties, responsive layout), and vanilla JavaScript.