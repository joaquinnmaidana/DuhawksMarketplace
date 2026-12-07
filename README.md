# Duhawks Marketplace

## Project Description and Purpose

Duhawks Marketplace is a student marketplace prototype designed for Loras College. Its purpose is to help students find affordable secondhand items, reduce waste, and make exchanging products on campus easier. The website currently uses sample listings to demonstrate the marketplace experience.

## Technologies Used

- HTML5: semantic page structure and accessible content.
- CSS3: custom Loras-inspired styling, Flexbox, and responsive media queries.
- Bootstrap 5: responsive layouts, forms, and buttons.
- Bootstrap Icons: navigation and interface icons.
- JavaScript: event-driven search, filtering, sorting, and cart and saved-item functionality.
- LocalStorage: stores cart and saved items in the current browser.
- Open-Meteo API: displays current model-based weather for Dubuque, Iowa.
- SVG: local product illustrations.
- Git, GitHub, and GitHub Pages: version control and static website hosting.

## Setup Instructions

1. Clone or download the repository from https://github.com/joaquinnmaidana/DuhawksMarketplace.
2. Extract the files if downloaded as a ZIP. Keep the `assets` folder and HTML files together.
3. Open a terminal in the project folder and run `python -m http.server 8000` (Python 3 required), or use the Live Server extension in VS Code.
4. Visit http://localhost:8000/ in a browser.

No package installation or API key is required. Internet access is needed for Bootstrap, Bootstrap Icons, and the weather API.

## Deployment Instructions

1. Upload the project files to the root of the GitHub repository.
2. Commit the changes with a descriptive message.
3. Open repository Settings > Pages.
4. Select Deploy from a branch, then select `main` and `/ (root)` and save.
5. After deployment, visit https://joaquinnmaidana.github.io/DuhawksMarketplace/ and verify that the pages and resources load.

## Features and How to Use Them

| Feature | How to use it |
| --- | --- |
| Homepage | Browse categories and featured products. |
| Search | Enter a product name or select a suggested keyword. |
| Product results | Filter by maximum price or sort by price. |
| Saved items | Select Save on a product and open Saved in the navigation. |
| Shopping cart | Select Add to Cart and open Cart to see selected items. |
| Campus pickup weather | View Dubuque weather on the homepage or select Refresh to request updated data. |
| Responsive navigation | Use the bottom navigation to move between pages on different screen sizes. |

Cart and saved items persist in the same browser. Product illustrations are representative, not seller photographs. The website is a frontend prototype; real transactions, accounts, messaging, and checkout are not implemented.

## Project Structure

```text
index.html          Homepage and weather
search.html         Search and suggested keywords
category.html       Product results, saved items, and cart
assets/css/         Custom styles
assets/js/          Marketplace logic and API integration
assets/images/      Product illustrations
README.md           Project documentation
```

## Testing

Check all navigation links, search, filters, sorting, cart, saved items, and weather refresh. Reload the page to check saved data. Use Chrome device preview at 390 x 844, 768 x 1024, and 1440 x 900. Check keyboard navigation, image alternative text, and color contrast with Lighthouse. Verify the deployed website separately.

## Potential Future Improvements

- Add Loras student accounts and email verification.
- Allow students to create, edit, and remove their own listings with real photographs.
- Connect to a database for shared listings and account data.
- Add buyer-seller messaging and campus pickup coordination.
- Add secure checkout or a way to mark items as sold.
- Expand product categories and filtering options.

## Author

Joaquin Maidana Borjas — Loras College
