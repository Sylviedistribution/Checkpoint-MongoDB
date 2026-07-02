# MongoDB CRUD Checkpoint — Contact List

This checkpoint demonstrates basic MongoDB CRUD operations on a `contact` database
and a `contactlist` collection. The same operations are performed with **two methods**:

1. **MongoDB Compass** (graphical interface)
2. **MongoDB Shell (`mongosh`)** (command line)

Both methods target the same local server: `mongodb://localhost:27017`.

## Data model

Each document in `contactlist` has the following fields:

| Field       | Type   | Example             |
|-------------|--------|---------------------|
| `lastName`  | String | `"Ben"`             |
| `firstName` | String | `"Moris"`           |
| `email`     | String | `"ben@gmail.com"`   |
| `age`       | Number | `26`                |

The five contacts inserted are:

| lastName | firstName  | email               | age |
|----------|------------|---------------------|-----|
| Ben      | Moris      | ben@gmail.com       | 26  |
| Kefi     | Seif       | kefi@gmail.com      | 15  |
| Emilie   | brouge     | emilie.b@gmail.com  | 40  |
| Alex     | brown      | *(none)*            | 4   |
| Denzel   | Washington | *(none)*            | 3   |

---

## Method 1 — MongoDB Compass (GUI)

### 1. Create the database and collection
Click **Create Database**, then enter:
- Database Name: `contact`
- Collection Name: `contactlist`

Compass creates both at once when you confirm.

### 2. Insert the documents
Open the `contactlist` collection, click **ADD DATA → Insert Document**, switch to
JSON view, and paste the five documents as a JSON array. Click **Insert**.

### 3. Display all contacts
Leave the filter bar empty (or type `{}`) and click **Find**.

### 4. Display one contact by ID
In the filter bar, paste one real `_id` from the list:
```
{ _id: ObjectId("PASTE_A_REAL_ID_HERE") }
```
Click **Find**.

### 5. Display contacts with age > 18
```
{ age: { $gt: 18 } }
```
Returns Ben (26) and Emilie (40).

### 6. Display contacts with age > 18 AND name containing "ah"
```
{ age: { $gt: 18 }, lastName: { $regex: "ah" } }
```
Returns **no results** — no contact name contains "ah". This is expected.

### 7. Change first name "Kefi Seif" to "Kefi Anis"
Filter `{ lastName: "Kefi" }` → **Find** → hover the document → click the **pencil (Edit)**
icon → change `firstName` from `"Seif"` to `"Anis"` → click **UPDATE**.

### 8. Delete contacts aged under 5
Filter `{ age: { $lt: 5 } }` → **Find** → hover each document → click the **trash** icon →
confirm **DELETE**. This removes Alex (4) and Denzel (3).

### 9. Display all contacts again
Clear the filter and click **Find**. Three contacts remain: Ben, Kefi (now Anis), Emilie.

---

## Method 2 — MongoDB Shell (`mongosh`)

Open a terminal (or the "Open MongoDB shell" button in Compass) and run the commands below.

### 1. Select the database
```javascript
use contact
```

### 2. (Optional) Reset the collection, then insert the documents
```javascript
db.contactlist.drop()

db.contactlist.insertMany([
  { lastName: "Ben", firstName: "Moris", email: "ben@gmail.com", age: 26 },
  { lastName: "Kefi", firstName: "Seif", email: "kefi@gmail.com", age: 15 },
  { lastName: "Emilie", firstName: "brouge", email: "emilie.b@gmail.com", age: 40 },
  { lastName: "Alex", firstName: "brown", age: 4 },
  { lastName: "Denzel", firstName: "Washington", age: 3 }
])
```

### 3. Display all contacts
```javascript
db.contactlist.find()
```

### 4. Display one contact by ID
```javascript
db.contactlist.find({ _id: ObjectId("PASTE_A_REAL_ID_HERE") })
```

### 5. Display contacts with age > 18
```javascript
db.contactlist.find({ age: { $gt: 18 } })
```

### 6. Display contacts with age > 18 AND name containing "ah"
```javascript
db.contactlist.find({ age: { $gt: 18 }, lastName: { $regex: "ah" } })
```
Returns an empty result (expected — no name contains "ah").

### 7. Change first name "Kefi Seif" to "Kefi Anis"
```javascript
db.contactlist.updateOne(
  { lastName: "Kefi" },
  { $set: { firstName: "Anis" } }
)
```
Expected output: `matchedCount: 1, modifiedCount: 1`.

### 8. Delete contacts aged under 5
```javascript
db.contactlist.deleteMany({ age: { $lt: 5 } })
```
Expected output: `deletedCount: 2`.

### 9. Display all contacts again
```javascript
db.contactlist.find()
```
Three contacts remain: Ben, Kefi (now Anis), Emilie.

---

## Operator reference

| Operator   | Meaning                     |
|------------|-----------------------------|
| `$gt`      | greater than (>)            |
| `$gte`     | greater than or equal (>=)  |
| `$lt`      | less than (<)               |
| `$lte`     | less than or equal (<=)     |
| `$regex`   | matches a text pattern      |
| `$set`     | updates specific fields     |
| `$or`      | logical OR (array of terms) |

**Implicit AND:** multiple conditions in the same object are combined with AND, e.g.
`{ age: { $gt: 18 }, lastName: "Emilie" }`.

## Notes

- The query for `age > 18 and name containing "ah"` intentionally returns no documents,
  since none of the contacts' names contain "ah".
- Field names use `camelCase` (`lastName`, `firstName`) consistently across all queries.
- All work was captured as screenshots for both methods.