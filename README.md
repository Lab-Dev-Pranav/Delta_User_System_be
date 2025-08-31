# Delta System User Management

A Node.js + Express + MySQL web app for managing users in the Delta System.

## Features

- List all users
- Add new users
- Edit username (with password verification)
- EJS templating for views

## Project Structure

```
index.js
package.json
schema.sql
views/
  addform.ejs
  editform.ejs
  home.ejs
  user.ejs
```

## Setup

1. **Install dependencies:**
   ```sh
   npm install
   ```

2. **Create MySQL database:**
   - Create a database named `dalta_app`.
   - Run the SQL in [`schema.sql`](schema.sql) to create the `user` table.

3. **Configure MySQL credentials:**
   - Update host, user, password in [`index.js`](index.js) if needed.

4. **Start the server:**
   ```sh
   node index.js
   ```
   Or use nodemon for auto-reload:
   ```sh
   npx nodemon index.js
   ```

5. **Visit in browser:**
   - Go to [http://localhost:8080](http://localhost:8080)

## Usage

- **Home:** Shows total user count and link to add user.
- **/user:** Lists all users.
- **/user/new:** Form to add a new user.
- **/user/:id/edit:** Edit username (requires password).

## Dependencies

See [`package.json`](package.json) for full list:
- express
- ejs
- mysql2
- method-override
- @faker-js/faker
- uuid
- nodemon (dev)

## License
