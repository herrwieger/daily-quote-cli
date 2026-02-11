# Daily Quote CLI

A command-line interface tool that displays daily inspirational quotes to brighten your day and keep you motivated.

## Description

Daily Quote CLI is a lightweight command-line application designed to deliver inspirational quotes directly to your terminal. Whether you need a dose of motivation to start your morning, a pick-me-up during work hours, or simply enjoy collecting wisdom from great minds, this tool provides an easy way to access curated quotes.

## Features

- 🌅 **Daily Inspiration** - Get a fresh inspirational quote every day
- 🎲 **Random Quotes** - Display random quotes on demand for instant motivation
- 📚 **Quote Categories** - Browse quotes by category (motivation, wisdom, success, life, etc.)
- 👤 **Author Filter** - Search quotes by your favorite authors and thinkers
- 💾 **Favorites** - Save your favorite quotes for later viewing
- 🎨 **Customizable Output** - Display quotes with various formatting options
- ⚡ **Fast & Lightweight** - Minimal dependencies for quick startup

## Installation

### Prerequisites

- Node.js (v14 or higher recommended)
- npm (comes with Node.js)

### Install from npm

```bash
npm install -g daily-quote-cli
```

### Install from source

```bash
# Clone the repository
git clone https://github.com/herrwieger/daily-quote-cli.git

# Navigate to the project directory
cd daily-quote-cli

# Install dependencies
npm install

# Link the CLI globally (optional)
npm link
```

## Usage

### Basic Usage

Display the quote of the day:

```bash
daily-quote
```

### Get a Random Quote

```bash
daily-quote --random
# or
daily-quote -r
```

### Filter by Category

```bash
daily-quote --category motivation
daily-quote -c wisdom
```

### Search by Author

```bash
daily-quote --author "Albert Einstein"
daily-quote -a "Maya Angelou"
```

### View Saved Favorites

```bash
daily-quote --favorites
daily-quote -f
```

### Save Current Quote to Favorites

```bash
daily-quote --save
daily-quote -s
```

### Display Help

```bash
daily-quote --help
daily-quote -h
```

### Example Output

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  "The only way to do great work is to love what you do."        │
│                                                                 │
│                                        — Steve Jobs             │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Configuration

You can customize the CLI behavior by creating a configuration file at `~/.daily-quote-cli/config.json`:

```json
{
  "defaultCategory": "motivation",
  "displayFormat": "boxed",
  "colorEnabled": true
}
```

### Configuration Options

| Option | Description | Default |
|--------|-------------|---------|
| `defaultCategory` | Default category for quotes | `null` (all categories) |
| `displayFormat` | Output format (`boxed`, `simple`, `minimal`) | `boxed` |
| `colorEnabled` | Enable colored output | `true` |

## Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes** and commit them
   ```bash
   git commit -m "Add your feature description"
   ```
4. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```
5. **Open a Pull Request**

### Guidelines

- Follow existing code style and conventions
- Add tests for new features
- Update documentation as needed
- Keep commits focused and descriptive

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Thanks to all the great thinkers whose words inspire us daily
- Built with ❤️ for the command-line enthusiast community

---

**Stay inspired! 💡**
