# Currency Converter

A real-time currency converter built with Python that fetches current exchange rates using the Free Currency API.

## Overview

This project demonstrates how to automate getting real-time data by using APIs. The program connects to a free currency API with the help of the `requests` Python module to fetch current exchange rates.

## Features

- 🌐 **Real-time Exchange Rates**: Fetches current exchange rates from Free Currency API
- 🔄 **Multiple Currencies**: Supports USD, CAD, EUR, AUD, and CNY
- 📊 **Easy to Use**: Simple command-line interface
- 🔁 **Interactive Mode**: Continuous conversion until you quit
- ⚡ **Fast & Reliable**: Uses RESTful API for quick data retrieval

## Requirements

- Python 3.x
- `requests` library

## Installation

1. Clone this repository:
```bash
git clone https://github.com/AyushDas4890/currency-convertor.git
cd currency-convertor
```

2. Install the required dependencies:
```bash
pip install requests
```

## Usage

Run the program:
```bash
python currency.py
```

### How to Use

1. Enter a base currency code when prompted (e.g., `USD`, `EUR`, `INR`, `GBP`, `JPY`)
2. The program will display conversion rates to: USD, CAD, EUR, AUD, CNY
3. Enter `q` to quit the program

### Example Session

```
Enter the base currency (q for quit): USD
CAD: 1.4037601479
EUR: 0.8599001263
AUD: 1.5319001987
CNY: 7.0951008179
Enter the base currency (q for quit): EUR
USD: 1.1629257508
CAD: 1.632468824
AUD: 1.7814861887
CNY: 8.2510754457
Enter the base currency (q for quit): INR
USD: 0.012
CAD: 0.017
EUR: 0.010
AUD: 0.018
CNY: 0.085
Enter the base currency (q for quit): q
```

## Supported Currencies

The converter supports the following currencies as target currencies:
- **USD** - US Dollar
- **CAD** - Canadian Dollar
- **EUR** - Euro
- **AUD** - Australian Dollar
- **CNY** - Chinese Yuan

**Note**: You can use any valid currency code as the base currency. The API supports all major world currencies.

## How It Works

1. **API Request**: The program sends a GET request to the Free Currency API with:
   - Your API key
   - The base currency you want to convert from
   - The list of target currencies

2. **Data Retrieval**: The API returns a JSON response containing current exchange rates

3. **Data Processing**: The program parses the JSON response and extracts the exchange rates

4. **Display**: The conversion rates are formatted and displayed to the user

5. **Loop**: The program continues to prompt for new conversions until the user enters 'q'

## API Information

This project uses the [Free Currency API](https://freecurrencyapi.com/) to fetch real-time exchange rates. The API provides:
- Up-to-date currency conversion data
- Support for 170+ currencies
- Reliable and fast response times

### API Key

The project includes a free API key. For production use, consider:
- Storing the API key in an environment variable
- Using a `.env` file (not committed to git)
- Implementing rate limiting for API calls

## Code Structure

```python
# Main components:
- convert_currency(base): Function that fetches exchange rates for a base currency
- Main loop: Interactive interface for continuous currency conversion
- Error handling: Handles invalid currencies and API errors gracefully
```

## File Structure

```
currency-convertor/
├── currency.py          # Main application code
└── README.md           # This file
```

## Error Handling

The program includes error handling for:
- Invalid currency codes
- API connection issues
- Network errors
- Invalid API responses

If an error occurs, the program will display "Invalid Currency" and continue to the next iteration.

## Future Enhancements

Potential improvements for this project:
- [ ] Add support for converting specific amounts (e.g., "100 USD to EUR")
- [ ] Add historical exchange rate data
- [ ] Implement a GUI using tkinter or PyQt
- [ ] Add support for cryptocurrency conversion
- [ ] Create a web interface using Flask or Django
- [ ] Add currency symbols and formatting
- [ ] Implement caching to reduce API calls
- [ ] Add support for more target currencies

## License

This project is open source and available for personal use.

## Contributing

Feel free to submit issues, fork the repository, and create pull requests for any improvements.

## Author

**Ayush Das**

- GitHub: [@AyushDas4890](https://github.com/AyushDas4890)

---

## Acknowledgments

- [Free Currency API](https://freecurrencyapi.com/) for providing the exchange rate data
- Python `requests` library for HTTP requests

