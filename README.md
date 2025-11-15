> Base URL used in examples: `http://localhost:8081/api/books`

---

# Create (POST) — create a new book

**Request JSON body**

```json
{
  "title": "My Random Book",
  "author": "Ivan Petrov"
}
```

**curl**

```bash
curl -v -X POST "http://localhost:8081/api/books" \
  -H "Content-Type: application/json" \
  -d '{"title":"My Random Book","author":"Ivan Petrov"}'
```

**Raw HTTP**

```
POST /api/books HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Content-Length: 58

{"title":"My Random Book","author":"Ivan Petrov"}
```

**Expected success response**

* Status: `201 Created`
* Location header: `/api/books/{id}`
* Body (example):

```json
{
  "id": 1,
  "title": "My Random Book",
  "author": "Ivan Petrov"
}
```

---

# Get all books (GET)

**curl**

```bash
curl -v "http://localhost:8081/api/books"
```

**Raw HTTP**

```
GET /api/books HTTP/1.1
Host: localhost:8081
```

**Expected response**

* Status: `200 OK`
* Body:

```json
[
  {
    "id": 1,
    "title": "My Random Book",
    "author": "Ivan Petrov"
  },
  {
    "id": 2,
    "title": "Another Title",
    "author": "Maria Kovalenko"
  }
]
```

---

# Get book by id (GET)

**curl**

```bash
curl -v "http://localhost:8081/api/books/1"
```

**Raw HTTP**

```
GET /api/books/1 HTTP/1.1
Host: localhost:8081
```

**Possible responses**

* `200 OK` with JSON book object (if exists)
* `404 Not Found` (if no book with id)

Example `200` body:

```json
{
  "id": 1,
  "title": "My Random Book",
  "author": "Ivan Petrov"
}
```

---

# Get books by title (GET)

**Note:** title matching is exact in the sample controller. URL-encode titles with spaces.

**curl**

```bash
curl -v "http://localhost:8081/api/books/title/My%20Random%20Book"
```

**Raw HTTP**

```
GET /api/books/title/My%20Random%20Book HTTP/1.1
Host: localhost:8081
```

**Expected response**

* `200 OK`
* Body: array of matching books (could be empty `[]`)

---

# Update book (PUT)

**Request JSON body**

```json
{
  "id": 1,
  "title": "My Random Book",
  "author": "New Author"
}
```

**curl**

```bash
curl -v -X PUT "http://localhost:8081/api/books/1" \
  -H "Content-Type: application/json" \
  -d '{"id":1,"title":"My Random Book","author":"New Author"}'
```

**Raw HTTP**

```
PUT /api/books/1 HTTP/1.1
Host: localhost:8081
Content-Type: application/json
Content-Length: 73

{"id":1,"title":"My Random Book","author":"New Author"}
```

**Possible responses**

* `200 OK` with updated book
* `404 Not Found` if id doesn't exist

---

# Delete book (DELETE)

**curl**

```bash
curl -v -X DELETE "http://localhost:8081/api/books/1"
```

**Raw HTTP**

```
DELETE /api/books/1 HTTP/1.1
Host: localhost:8081
```

**Possible responses**

* `200 OK` on successful delete
* Afterwards `GET /api/books/1` should return `404 Not Found`

---

# Invalid create (missing author) — expect `400 Bad Request`

**curl**

```bash
curl -v -X POST "http://localhost:8081/api/books" \
  -H "Content-Type: application/json" \
  -d '{"title":"Bad Book","author":null}'
```

**Or**

```bash
curl -v -X POST "http://localhost:8081/api/books" \
  -H "Content-Type: application/json" \
  -d '{"title":"Bad Book"}'
```

Expect `400 Bad Request`.
