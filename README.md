# SEC Company Shares Outstanding Viewer

This is a single-page responsive web application built with HTML, Tailwind CSS, and vanilla JavaScript. It fetches and displays the maximum and minimum common stock shares outstanding for a given company (identified by its CIK - Central Index Key) from the SEC EDGAR API.

## Features

-   **Dynamic Data Display**: Shows shares outstanding data (max and min values with corresponding fiscal years) for Broadridge Financial Solutions (initial view).
-   **CIK-driven Lookup**: Supports dynamic fetching and updating of data for any 10-digit CIK provided in the URL query parameter (e.g., `index.html?CIK=0001018724`).
-   **Responsive Design**: Utilizes Tailwind CSS for a clean, mobile-first, and responsive user interface.
-   **SEC Data Source**: Data is directly sourced from the SEC EDGAR API, filtered for fiscal years greater than 2020.

## Getting Started

### Prerequisites

You need a web browser to view this application. No backend server or complex setup is required.

### Installation

1.  Save the `index.html` file to your local machine.
2.  Open `index.html` in your preferred web browser.

### Usage

**Default View (Broadridge Financial Solutions):**

Simply open `index.html` in your browser. It will display the shares outstanding data for Broadridge Financial Solutions, Inc.

**Viewing Data for a Different Company:**

To view data for a different company, append a `CIK` query parameter to the URL with the 10-digit CIK of the company.

Example:
`index.html?CIK=0001018724` (for Apple Inc.)

The application will automatically fetch and display the relevant data without requiring a page reload.

## Data Source

The application retrieves financial data from the [SEC EDGAR API](https://www.sec.gov/edgar/sec-api-documentation).
**Note on User-Agent**: When fetching data from the SEC API, it is recommended to include a descriptive `User-Agent` header. In this client-side application, a public proxy (`allorigins.win`) is used to bypass Cross-Origin Resource Sharing (CORS) restrictions. The `User-Agent` header for the request to the SEC API is therefore set by the proxy server, not directly by the client's browser.

## Technologies Used

-   HTML5
-   Tailwind CSS (via CDN)
-   Vanilla JavaScript
-   SEC EDGAR API
-   AllOrigins (CORS proxy)

## License

This project is licensed under the MIT License - see the [LICENSE](#license) file for details.