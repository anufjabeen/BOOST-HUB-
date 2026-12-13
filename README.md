# BOOST-HUB-

BOOST-HUB is a Flask and Oracle-based database management system for browsing and managing gaming boost services, sellers, customers, orders, and related records.

## Features

- View records from Oracle database tables
- Insert new records
- Update existing records
- Delete records
- Dynamic table and column loading
- Database ERD documentation
- Responsive interface with custom CSS and JavaScript

## Database Tables

- **Services** - Game boosting services, pricing, account levels, and status
- **Sellers** - Service providers and seller ratings
- **Customers** - Customer accounts, balances, and payment methods
- **Orders** - Customer orders, status, delivery date, pricing, and ratings
- **CompositeKeyTable** - Links services, sellers, customers, and orders

## ER Diagram

![BOOST-HUB ER Diagram](ERD_FInal.png)

## Technology Stack

- Python
- Flask
- Oracle Database
- `python-oracledb`
- HTML
- CSS
- JavaScript

## Prerequisites

Install:

- Python 3
- Oracle Database
- Oracle SQL Developer
- Flask
- Python Oracle driver

Install Python dependencies:

```bash
pip install flask oracledb
```

## Database Setup

1. Open Oracle SQL Developer.
2. Create or select a database connection.
3. Run `DBSProjectScriptsql`.
4. Confirm that the following tables were created:
   - `Services`
   - `Sellers`
   - `Customers`
   - `Orders`
   - `CompositeKeyTable`

## Configuration

Update the database connection settings in `app.py`:

```python
dsn = oracledb.makedsn(
    'localhost',
    '1521',
    'orcl'
)

connection = oracledb.connect(
    user='YOUR_USERNAME',
    password='YOUR_PASSWORD',
    dsn=dsn
)
```

Replace the placeholder values with your Oracle hostname, port, service name, username, and password.

For security, store database credentials in environment variables instead of committing them in source code.

## Running the Application

From the project directory, run:

```bash
python app.py
```

Open the Flask URL displayed in the terminal, typically:

```text
http://127.0.0.1:5000
```

## API Routes

| Route | Method | Description |
|---|---|---|
| `/` | GET | Main database management page |
| `/alter` | GET | Alternative database page |
| `/get_table/<table_name>` | GET | Retrieve all rows from a table |
| `/get_columns/<table_name>` | GET | Retrieve a table's column names |
| `/insert` | POST | Insert a row |
| `/update` | POST | Update a row |
| `/delete` | POST | Delete a row |

## Project Structure

```text
BOOST-HUB-
├── app.py
├── script.js
├── styles.css
├── DBSProjectScriptsql
├── ERD_FInal.png
├── Background.jpg
├── Readme.txt
└── README.md
```

## Current Setup Requirement

The application references Flask templates at:

- `templates/index.html`
- `templates/alter.html`

These template files must be added to a `templates` directory for both Flask routes to render correctly.

## Security Notice

The current implementation includes raw database queries and hardcoded credentials. Before deploying publicly:

- Move credentials into environment variables
- Validate table and column names
- Add authentication and authorization
- Use parameterized queries
- Disable Flask debug mode
- Prevent unauthorized database modifications
