<img src=".github/banner.jpg" alt="Bookshelf API: a stack of books, one for each route of a small REST API on Hapi" width="100%">

# Bookshelf API

Put a book on the shelf:

```http
POST /books

{ "name": "Buku A", "pageCount": 100, "readPage": 100, "reading": false }
```

```json
{
  "status": "success",
  "message": "Buku berhasil ditambahkan",
  "data": { "bookId": "<16 characters>" }
}
```

All 100 pages are read, so the API marks it `finished` by itself. That is the whole idea: a small REST API that knows your books and how far you are in each one. It answers in Indonesian.

| Route | What it does |
| --- | --- |
| `POST /books` | Adds a book. `name` is required, and `readPage` can't be larger than `pageCount` |
| `GET /books` | Lists id, name and publisher. Filter with `?name=`, `?reading=0` or `1`, `?finished=0` or `1` |
| `GET /books/{id}` | One book with everything in it |
| `PUT /books/{id}` | Edits it, with the same two rules |
| `DELETE /books/{id}` | Takes it off the shelf |

You send `name`, `year`, `author`, `summary`, `publisher`, `pageCount`, `readPage` and `reading`. The API adds `id`, `finished`, `insertedAt` and `updatedAt`.

**Open the shelf:** `npm install`, then `npm start`, and it listens on `http://localhost:5000`. `npm run start-dev` does the same with nodemon.

The books live in an array in memory, so every restart begins with an empty shelf. Deleting an id that doesn't exist answers 500 instead of 404. There are no tests. Built with Hapi and nanoid.
