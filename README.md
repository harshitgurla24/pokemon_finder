# Pokemon Finder 🔍

A simple and interactive web application to search and discover Pokemon information using the PokéAPI.

## Features

- 🔍 **Search Pokemon** - Find Pokemon by name or ID
- 🎨 **Beautiful UI** - Modern gradient background with smooth animations
- 📊 **Pokemon Types** - Display Pokemon types with color-coded badges
- 🖼️ **High-Quality Images** - Official Pokemon artwork display
- 📱 **Responsive Design** - Works on desktop and mobile devices
- ⚡ **Fast Loading** - Initial load shows 20 popular Pokemon

## How to Use

### Local Setup

1. Clone or download the project
2. Navigate to the `pokemon_finder` folder
3. Open `index.html` in your web browser

### Searching for Pokemon

- **By Name**: Enter a Pokemon name (e.g., "pikachu", "charizard")
- **By ID**: Enter a Pokemon ID number (e.g., "25" for Pikachu)
- Press Enter or click the Search button

## Features Explained

### Initial Load
When you open the application, it automatically loads the first 20 popular Pokemon from the PokéAPI.

### Search Functionality
- Case-insensitive search
- Supports both Pokemon names and their ID numbers
- Error handling with user-friendly messages

### Pokemon Display
Each Pokemon card shows:
- Official artwork image
- Pokemon name
- Type(s) with color-coded badges

## Technologies Used

- **HTML5** - Structure
- **CSS3** - Styling with gradient backgrounds and animations
- **JavaScript** - Dynamic functionality
- **PokéAPI** - Pokemon data source

## API Source

This application uses the free [PokéAPI](https://pokeapi.co/):
- **Endpoint**: `https://pokeapi.co/api/v2/pokemon`
- **No authentication required**

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Styling Highlights

- **Gradient Background**: Purple-to-blue gradient for visual appeal
- **Type Colors**: Each Pokemon type has its own distinctive color
- **Hover Effects**: Cards lift up on hover with enhanced shadows
- **Responsive Grid**: Auto-fills layout based on screen size

## Future Enhancements

- Add detailed Pokemon stats (HP, Attack, Defense, etc.)
- Pokemon evolution chains
- Filter by type
- Pagination for browsing all Pokemon
- Favorites/bookmark feature
- Dark mode toggle

## License

This project is open source and available for personal and educational use.

## Notes

- Requires an active internet connection to fetch data from PokéAPI
- Images and data are property of The Pokemon Company
