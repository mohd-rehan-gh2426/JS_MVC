# JsMvc

JsMvc is a lightweight JavaScript MVC (Model-View-Controller) framework designed to simplify client-side web application development. It provides routing, templating, and controller functionality to build single-page applications (SPAs) with ease.

## Features

- **Routing**: Hash-based routing for navigation between different views.
- **Templating**: Simple template engine using `{{variable}}` syntax for data binding.
- **Controllers**: JavaScript functions that handle view logic and model data.
- **Views**: HTML templates loaded dynamically via AJAX.
- **Browser Compatibility**: Supports modern browsers and includes IE8 compatibility.
- **Asynchronous Rendering**: Supports async operations in controllers (e.g., for API calls).

## Project Structure

The project includes multiple versions:

- **Basic Version**: A standalone HTML/JavaScript implementation for quick demos and simple applications.
- **Source**: A Visual Studio web application project for more structured development.

### Files Overview

- `jsMvc.js`: Main MVC framework library.
- `jsMvc-ie8.js`: IE8-compatible version with polyfills.
- `index.html`: Main application entry point with navigation and view container.
- `Views/`: Directory containing HTML view templates.
  - `home.html`: Simple home page template.
  - `contact.html`: Contact information template.
  - `admin.html`: Admin login form template.
  - `weather.html`: Weather information display template.
  - `person.html`: Person details template (in Source version).
- `Scripts/`: Directory for JavaScript files (in Source version).
- `JsMvc.csproj`: Visual Studio project file.
- `Web.config`: ASP.NET configuration files.

## Installation

### Basic Version
1. Clone or download the repository.
2. Open `Basic Version/index.html` in a web browser.
3. No server required for basic functionality.

### Source Version
1. Open `Source/JsMvc.sln` in Visual Studio.
2. Build and run the project.
3. The application will run on the configured IIS Express port (default: http://localhost:52888/).

## Usage

### Setting Up Routes
```javascript
jsMvc.AddRoute(ControllerFunction, 'routeName', 'path/to/template.html');
jsMvc.Initialize();
```

### Controller Example
```javascript
function HomeController(view, model) {
    model.Message = 'Hello World';
}
```

### View Template Example
```html
{{Message}}
```

### Routing with Parameters
```javascript
jsMvc.AddRoute(PersonController, 'person/{{personType}}/{{personId}}', '/Views/person.html');
```

### Asynchronous Controllers
```javascript
function WeatherController(view, model, params) {
    view.isAsync = true;
    // Perform async operation
    $.getJSON(url, function(data) {
        // Update model
        view.render();
    });
}
```

## Examples

The project includes several example pages:

- **Home**: Displays a simple message.
- **Contact**: Shows contact information.
- **Admin**: Login form (demo only).
- **Weather**: Fetches and displays weather data from Yahoo API.
- **Person**: Displays person details with parameters.

## Dependencies

- jQuery (for AJAX and DOM manipulation in examples).

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge).
- Internet Explorer 8+ (using jsMvc-ie8.js).

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test in multiple browsers.
5. Submit a pull request.

## License

This project is open-source. Please refer to the license file if included.

## Author

Mohammad Rehan
