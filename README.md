# OpenAPI Spec Viewer

A simple, interactive OpenAPI specification viewer built with Swagger UI that allows you to view specs from URLs or edit YAML directly in the browser.

## Features

- **Load from URL**: Fetch and display OpenAPI specs from any URL
- **YAML Editor**: Write or edit OpenAPI specs directly in the browser
- **Live Preview**: Instantly visualize your changes with the "Render Spec" button
- **Latest Swagger UI**: Uses Swagger UI 5.31.0

## Usage

### Load from URL
1. Click the "Load from URL" tab
2. Enter the URL of an OpenAPI specification (YAML or JSON)
3. Click "Load Spec" or press Enter

### Edit YAML
1. Click the "Edit YAML" tab
2. Write or paste your OpenAPI YAML specification
3. Click "Render Spec" to visualize your changes
4. Use "Reset to Sample" to restore the default example

## GitHub Pages Deployment

Target URL is : https://tiry.github.io/openapi/

## Local Development

Simply open `index.html` in your browser:

```bash
open index.html
```

Or use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server
```

Then navigate to `http://localhost:8000`

## Technologies Used

- [Swagger UI](https://swagger.io/tools/swagger-ui/) 5.31.0
- [js-yaml](https://github.com/nodeca/js-yaml) 4.1.0 - YAML parser
- GitHub Actions for CI/CD

