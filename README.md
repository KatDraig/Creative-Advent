# 25 Days of Merry Making

A mobile-friendly digital advent calendar with 25 creative prompts, 25 distinct kawaii Christmas reward illustrations and 25 cracker jokes.

## Files

- `index.html` – the complete calendar
- `assets/` – one reward image for each day

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload `index.html` and the entire `assets` folder, keeping the folder structure unchanged.
3. Open the repository's **Settings**.
4. Choose **Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and `/ (root)`, then save.
7. GitHub will show the public site URL when publication is ready.

## Progress saving

Completed days are stored in the visitor's browser using `localStorage` under the key `merry-making-advent-v1`. Progress remains after closing and reopening the browser, but it does not sync between devices or different browsers. The **Reset my calendar** button removes the saved progress.

## Local preview

For the most accurate preview, serve the folder with a small local web server rather than opening the file directly. For example, from this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.
