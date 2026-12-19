# Transfer File

A Laravel-based file transfer web application for uploading files/folders, generating shareable download links, and downloading shared content as individual files or ZIP archives.

## Overview

This project provides a simple file-sharing workflow built with Laravel. Users can upload files (and ZIP folders), receive a temporary signed link for a transfer, and share that link for download. The codebase also includes authenticated user features such as transfer history views/data endpoints, contact storage, password reset/social login controllers, and file filtering endpoints.

## Features

- **File uploads**
  - Upload one or more files.
  - Upload folder archives (`.zip`) which are extracted into the transfer storage.
  - Store transfer metadata (title, message, identifier, optional user association/email fields).

- **Shareable download links**
  - Generates a temporary signed route for viewing a transfer (`/files/{identifier}`).
  - Link expiration is set to 7 days (based on controller/model implementation).

- **Download options**
  - Download an entire transfer as a generated ZIP archive.
  - Download a specific file/folder path from a transfer.
  - Dispatches a `DownloadFile` event when a full transfer is downloaded.

- **User-related functionality (implemented in code)**
  - User/file relationship (`User` has many `File` records).
  - Authenticated file history grouping by month on the home page.
  - File filtering endpoint (`/filter`) for the authenticated user's transfers.
  - "Received" filter support in `FilesController` (based on file email field).

- **Contacts (basic)**
  - List contacts grouped by first letter of email.
  - Create a contact record (name/email/company).

- **Authentication & integrations present in codebase**
  - Laravel Fortify package included.
  - Social login routes/controller using Laravel Socialite (`/auth/{provider}/redirect` and callback).
  - Custom password reset route/controller exists.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP ^8.1, Laravel ^10 |
| Auth / Packages | Laravel Fortify, Laravel Sanctum, Laravel Socialite |
| Frontend Tooling | Vite, Laravel Vite Plugin, Axios |
| Storage | Laravel filesystem (custom `uploads` disk configured to `storage/app/upload`) |
| Database | MySQL (default `.env.example`) |
| Testing / Dev | PHPUnit, Laravel Pint, Sail, Collision, Spatie Ignition |

## Project Structure

```text
transfer-file/
├── app/
│   ├── Events/                 # DownloadFile event
│   ├── Http/
│   │   ├── Controllers/        # Upload/download, contacts, social auth, filtering
│   │   └── Requests/           # File upload validation (FileRequest)
│   └── Models/                 # File, User, Contact
├── config/
│   └── filesystems.php         # Includes custom "uploads" disk
├── database/
│   └── migrations/             # Users, files, contacts, download_files, social login columns, etc.
├── resources/
│   └── views/                  # Blade views (index, download, auth, partials, components)
├── routes/
│   └── web.php                 # Upload/share/download/contact/social routes
├── storage/                    # Uploaded files and generated ZIPs
├── composer.json
├── package.json
└── vite.config.js
```

## Database / Domain Notes

Migrations indicate the following main tables/entities:
- `users` (including social provider fields added by migration)
- `files` (transfer metadata: title/message/identifier/user linkage/total fields)
- `download_files`
- `contacts`
- standard Laravel tables (password resets, failed jobs, personal access tokens)

The `File` model also computes:
- total transfer size
- number of files
- generated signed file link (`file_link` accessor)

## Requirements

- PHP >= 8.1
- Composer
- Node.js and npm
- MySQL (or another Laravel-supported database)

## Installation & Setup

1. **Clone and enter the project**

   ```bash
   git clone <repository-url>
   cd transfer-file
   ```

2. **Install PHP dependencies**

   ```bash
   composer install
   ```

3. **Install frontend dependencies**

   ```bash
   npm install
   ```

4. **Create environment file and app key**

   ```bash
   copy .env.example .env
   php artisan key:generate
   ```

   On macOS/Linux:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Configure `.env`**

   Set your database credentials (defaults from `.env.example`):

   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=transfer_file
   DB_USERNAME=root
   DB_PASSWORD=
   ```

   Configure mail/social provider settings only if you plan to use those features.

6. **Run migrations**

   ```bash
   php artisan migrate
   ```

## Running the Project

Start the Laravel backend:

```bash
php artisan serve
```

Start the Vite dev server in another terminal:

```bash
npm run dev
```

Default local URL is usually `http://localhost:8000`.

### Build frontend assets

```bash
npm run build
```

## Usage

1. Open the home page (`/`).
2. Upload one or more files and/or `.zip` folder archives.
3. Submit the form to create a transfer.
4. Use the generated signed link to open the transfer page (`/files/{identifier}`).
5. Download all files as a ZIP or download individual items (depending on the UI/route used).

### Additional Routes (from `routes/web.php`)

- `GET /` — upload/home page
- `POST /uploads` — store uploaded files/folders
- `GET /files/{file:identifier}` — signed transfer view
- `GET /download/{file:identifier}` — download full transfer ZIP
- `GET /download/file?path=...` — download a specific path/file
- `GET /filter` — filter authenticated user files (JSON)
- `GET|POST /my-contact` — list/create contacts (JSON)
- `GET /auth/{provider}/redirect` and callback — social login flow

## Validation / Upload Notes

`FileRequest` currently validates:
- `title` (required)
- `message` (optional)
- `file.*` (optional file)
- `folder.*` (optional `.zip` file)
- `email_to` / `your_email` (optional email fields; `your_email` must exist in `users` when provided)

## Testing

Run tests with:

```bash
php artisan test
```

or

```bash
./vendor/bin/phpunit
```

## Notes / Limitations

- The repository is a Laravel application prototype; some controllers/routes contain scaffolded or partially implemented methods.
- The `uploads` filesystem disk stores files under `storage/app/upload`.
- Generated ZIP files for downloads are created in storage and deleted after send (for download responses implemented in the controller).
- Configure and verify mail/social-auth settings before relying on those flows in a real environment.

## Contributing

Contributions are welcome. Please open an issue or pull request with a clear description of the change.

## License

This project includes Laravel's MIT license metadata (`composer.json`). No separate custom LICENSE file was found in the repository root.
