# Custom Dropdown

Custom dropdown component yang dibuat dengan HTML, CSS (Tailwind CSS), dan JavaScript vanilla. Component ini menyediakan dropdown interaktif dengan fitur selection dan checkmark indicator.

## Project Page URL

[View Project Page](https://roadmap.sh/projects/custom-dropdown)

## Features

- ✅ Default state dengan placeholder "Select an Item"
- ✅ Dropdown list dengan 5 pilihan items
- ✅ Visual indicator (checkmark) untuk item yang dipilih
- ✅ Auto-close ketika klik di luar dropdown
- ✅ Arrow indicator yang berubah (▼/▲) sesuai state
- ✅ Responsive styling dengan Tailwind CSS

## Demo

Project menampilkan 4 state dropdown:

1. **Default state** - Belum ada item yang dipilih
2. **Open state (no selection)** - Dropdown terbuka tanpa selection
3. **Open state (has selection)** - Dropdown terbuka dengan item terpilih
4. **Selected item state** - Dropdown tertutup menampilkan item yang dipilih

## Installation

### Prerequisites

- Node.js (versi 14 atau lebih baru)
- pnpm (atau npm/yarn)

### Steps

1. Clone repository ini:

```bash
git clone <repository-url>
cd custom-dropdown
```

2. Install dependencies:

```bash
pnpm install
```

Atau jika menggunakan npm:

```bash
npm install
```

3. Build Tailwind CSS:

```bash
pnpm tailwindcss -i ./src/input.css -o ./src/output.css --watch
```

Atau jika menggunakan npm:

```bash
npx tailwindcss -i ./src/input.css -o ./src/output.css --watch
```

4. Buka `index.html` di browser:
   - Bisa langsung double-click file `index.html`
   - Atau gunakan Live Server di VS Code
   - Atau gunakan Python simple server:
     ```bash
     python -m http.server 8000
     ```
     Kemudian buka http://localhost:8000

## How to Run

### Quick Start (Recommended)

1. Install dependencies:

   ```bash
   pnpm install
   ```

2. Build & watch CSS changes:

   ```bash
   pnpm tailwindcss -i ./src/input.css -o ./src/output.css --watch
   ```

3. Open `index.html` in your browser

### Alternative: One-time Build

Jika tidak perlu watch mode:

```bash
pnpm install
pnpm tailwindcss -i ./src/input.css -o ./src/output.css
```

Kemudian buka `index.html` di browser.

## Project Structure

```
custom-dropdown/
├── src/
│   ├── input.css      # Tailwind CSS input file
│   └── output.css     # Compiled CSS output
├── index.html         # Main HTML file
├── package.json       # Dependencies configuration
├── .gitignore         # Git ignore rules
└── README.md          # Project documentation
```

## Usage

Component dropdown akan bekerja otomatis setelah halaman dimuat:

1. **Klik dropdown header** untuk membuka list
2. **Pilih item** dari list untuk memilihnya
3. **Item terpilih** akan mendapat checkmark (✓)
4. **Dropdown otomatis menutup** setelah item dipilih
5. **Klik di luar dropdown** untuk menutup tanpa memilih

## Technologies Used

- **HTML5** - Markup structure
- **Tailwind CSS v4** - Styling framework
- **JavaScript (Vanilla)** - Interactivity and logic

## Browser Support

Component ini kompatibel dengan semua modern browsers:

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

## License

MIT License - Feel free to use this project for learning purposes.
