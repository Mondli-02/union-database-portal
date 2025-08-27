# Union Database Portal

A web-based portal for managing union members and institutions, designed for union officials to view, search, and manage member and institution data. This project uses local JSON files as its data source.

## Features

* **Login System**: Secure login for union officials using credentials stored in `officials.json`.
* **Dashboard**: Access to three main tabs:

  * **Institution Summary**: View detailed information about institutions and their members.
  * **Member Lookup**: Search for members by name.
  * **Add Member**: Add new members to the system (frontend only, logs data in console).
* **Responsive Design**: Mobile-friendly layout.
* **Local JSON Data**: Uses local JSON files (`members.json`, `institutions.json`, `officials.json`) instead of a Google Sheets backend.

## File Structure

```
union-portal-project/
│
├─ web/
│   ├─ index.html           # Main HTML file
│   ├─ script.js            # Frontend JavaScript logic
│   ├─ style.css            # CSS styles
│
├─ data/
│   ├─ members.json         # Obfuscated member data
│   ├─ institutions.json    # Obfuscated institution data
│   ├─ officials.json       # Login credentials for union officials
│
└─ README.md               # Project documentation
```

## Setup Instructions

1. **Clone the repository** or download the project files.
2. Make sure your `web` folder contains:

   * `index.html`
   * `script.js`
   * `style.css`
3. Make sure your `data` folder contains:

   * `members.json`
   * `institutions.json`
   * `officials.json`
4. Open `index.html` using **Live Server** or any local web server (required to fetch local JSON files correctly).
5. Use one of the credentials in `officials.json` to log in.

## Usage

* **Login**: Enter an official ID and password.
* **Institution Summary**: Select an institution to view its details and members.
* **Member Lookup**: Search for members by typing their names.
* **Add Member**: Fill out the form to add a new member (currently logs to console; backend saving not implemented).

## Notes

* All data is currently stored in JSON files. No database or Google Sheets integration is required.
* Adding members via the form only logs the data to the console; saving to JSON or a backend can be implemented in future updates.
* Ensure your web server allows access to local JSON files (Live Server in VS Code recommended).

## Credits

* Developed by **Mondliwethu Moyo**.
* Uses **Vanilla JavaScript**, **HTML5**, and **CSS3**.
* Designed to be lightweight, responsive, and easily maintainable.

