# Fortune Heights

## Live application

[Open the hosted application](https://fortune-heights.freehosting.dev)

## Project report

[Download the complete project report](docs/Fortune-Heights-Project-Report.docx)

## Local setup

1. Set up PHP and MySQL, for example with XAMPP, and create a database named `fortune_heights`.
2. Import `database/schema.sql`. It contains table definitions only; the original local data dump is not included.
3. Copy `config/database.example.php` to `config/database.php` and enter your local database credentials.
4. Open the project through its `public` directory. Adjust `BASE_URL` in `config/constants.php` if your local URL differs.

Local database credentials and uploaded avatars/documents are excluded from Git.
