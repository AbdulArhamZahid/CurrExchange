# CurrExchange

CurrExchange is a browser-based currency converter built with HTML, CSS, and JavaScript. It lets users enter an amount, choose the currencies they want to convert between, and view the converted value using exchange-rate data retrieved from an external API.

The interface features a centered converter card with an ivory background, a warm dark-salmon page background, currency dropdowns, country flags, and a conversion button.

## Features

- Convert an entered amount between supported currencies.
- Choose source and target currencies from dropdown menus.
- Display country flags for the selected currencies.
- Fetch exchange-rate data from an external currency API.
- Calculate and display the converted amount.
- Load an initial conversion automatically when the page opens.
- Use USD and PKR as the default currencies.

## Technologies Used

- **HTML5** – Page structure and form elements.
- **CSS3** – Layout, styling, spacing, and visual design.
- **JavaScript** – Dropdown generation, flag updates, API requests, and conversion calculations.
- **Fawaz Ahmed Currency API** – Exchange-rate data.
- **FlagsAPI** – Country flag images.
- **Font Awesome** – Interface icons.

## API

The project uses the [Fawaz Ahmed Currency API](https://github.com/fawazahmed0/exchange-api).

API base URL:

```text
https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies
```

The application requests the exchange-rate data for the selected source currency and uses the selected target currency's rate to calculate the converted amount.

Exchange rates are supplied by the external API and may not represent a live bank or transaction rate.

## Project Structure

```text
CurrExchange/
├── index.html
├── style.css
├── codes.js
├── app.js
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser.
- Visual Studio Code (recommended).
- The Live Server extension for VS Code (recommended).

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/AbdulArhamZahid/CurrExchange.git
   ```

2. Open the project folder:

   ```bash
   cd CurrExchange
   ```

3. Open the folder in Visual Studio Code.

4. Run `index.html` using the Live Server extension, or open the file directly in your browser.

## How to Use

1. Enter the amount you want to convert.
2. Choose the currency to convert from.
3. Choose the currency to convert to.
4. Click **Get Exchange Rate**.
5. View the converted amount in the result area.

The country flag images update when a different currency is selected.

## Interface

The application uses a simple centered layout:

- Dark-salmon page background.
- Ivory converter card with rounded corners.
- Currency selectors with country flags.
- A currency-swap icon between the selectors.
- A button to request and display the conversion.

## Author

**Abdul Arham Zahid**

GitHub: [AbdulArhamZahid](https://github.com/AbdulArhamZahid)

Repository: [CurrExchange](https://github.com/AbdulArhamZahid/CurrExchange)
