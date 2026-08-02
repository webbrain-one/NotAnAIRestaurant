

# NotAnAIRestaurant 🍽️

A static, responsive frontend project showcasing a restaurant-themed web application. Originally developed as a course assignment, this repository demonstrates core web development concepts including DOM manipulation, JSON data handling, responsive CSS architecture, and modular JavaScript patterns.

## 🌟 Features
- **Responsive Restaurant UI:** Custom dark/gold themed layout optimized for mobile, tablet, and desktop viewports.
- **Data-Driven Content:** Structured menu/specials data in `data/specials.json` containing descriptions, categories, ingredients, and calorie information.
- **Interactive DOM Manipulation:** Event-driven inputs and buttons that dynamically update designated content areas.
- **Modern CSS Foundation:** Leverages Bootstrap 5.3.8 (Reboot) for consistent baseline styling, extended with custom responsive utilities and hover effects.
- **Modular JavaScript:** Clean IIFE-based module structure (`SpeakHello.js`, `SpeakGoodBye.js`) promoting reusable, namespaced code patterns.

## 🛠️ Tech Stack
- **HTML5** & **CSS3** (Custom + Bootstrap 5.3.8)
- **JavaScript** (Vanilla)
- **JSON** for structured data

## 📦 Installation & Setup
This is a client-side static project. No build tools, package managers, or backend servers are required.

1. Clone the repository:
   ```bash
   git clone https://github.com/AdityaAmanAir/NotAnAIRestaurant.git
   cd NotAnAIRestaurant
   ```
2. Open `coursera.html` in your preferred web browser.
3. *(Recommended)* Run a local development server to properly handle relative asset paths and avoid potential CORS restrictions when fetching JSON data:
   ```bash
   # Python 3
   python -m http.server 8000
   # or Node.js
   npx serve .
   ```
   Visit `http://localhost:8000/coursera.html` to view the project.

## 💻 Usage
- **Browse the UI:** Navigate through the responsive header, feature tiles, and content sections.
- **Interact with Controls:** Use the text input fields and buttons to trigger dynamic content updates in the `#contentArea`, `#contentContainer`, and related divs.
- **View Specials:** The application is structured to load and display food items from `data/specials.json` (Sushi, Noodles, Paneer, Chicken, Burger, Pizza).
- **Debug/Inspect:** Check the browser developer console for application logs and module outputs.

## 📁 Project Structure
```
NotAnAIRestaurant/
├── coursera.html        # Main entry point & UI structure
├── css/                 # Stylesheets (Bootstrap Reboot + Custom styles)
├── js/                  # Client-side logic & reusable modules
├── data/                # JSON datasets (specials.json)
└── images/              # Static assets (referenced in CSS/JSON)
```

## 📝 Notes
- This project was initially developed as part of a web development learning course.
- `js/script.js` (referenced in the HTML) contains the core application logic for DOM updates and data handling.
- All third-party assets (Bootstrap) are included locally under the MIT License.

---
*Built & maintained by [Aditya Aman](https://github.com/AdityaAmanAir)*
