# Swagger UI Share URL

An interactive Swagger UI tool that allows you to paste OpenAPI specifications and generate shareable URLs with the specification embedded.

## Features

- **Paste & Load**: Simply paste your OpenAPI specification (YAML or JSON) and load it instantly
- **Interactive Documentation**: Full-featured Swagger UI with try-it-out functionality
- **Shareable URLs**: Generate shareable URLs that contain your entire API specification
- **Smart Compression**: Automatically compresses URLs using deflate-raw algorithm to avoid browser length limits
- **Backward Compatible**: Supports both compressed and uncompressed URL formats
- **Responsive Design**: Works perfectly on desktop and mobile devices
- **No Backend Required**: Everything runs client-side - no server needed

## Live Demo

Once deployed, your application will be available at: `https://your-username.github.io/swagger-ui-share-url/`

## GitHub Pages Deployment

This repository is set up for automatic deployment to GitHub Pages. Here's how to get it running:

### Initial Setup

1. **Push to GitHub**:

   ```bash
   git add .
   git commit -m "Initial setup for GitHub Pages deployment"
   git push origin main
   ```

2. **Enable GitHub Pages**:
   - Go to your repository settings
   - Navigate to "Pages" in the left sidebar
   - Under "Source", select "GitHub Actions"
   - The deployment will start automatically

### Automatic Deployment

The repository includes a GitHub Actions workflow that will:

- Automatically deploy to GitHub Pages on every push to the `main` branch
- Can also be triggered manually from the Actions tab
- Uses the latest GitHub Pages deployment actions for optimal performance

### Manual Deployment

You can also trigger deployment manually:

1. Go to the "Actions" tab in your GitHub repository
2. Select the "Deploy to GitHub Pages" workflow
3. Click "Run workflow" and select the main branch

## How to Use

1. **Open the Application**: Navigate to your deployed GitHub Pages URL
2. **Paste Your Specification**: Copy your OpenAPI specification (YAML or JSON format) into the text area
3. **Load the Specification**: Click "Load Specification" to render it with Swagger UI
4. **Generate Shareable URL**: Click "Generate Shareable URL" to create a link that includes your specification
5. **Share**: Copy the generated URL and share it with others

## Smart Compression Technology

This tool implements advanced URL compression using the **deflate-raw** algorithm, inspired by techniques from [leanrada.com](https://leanrada.com/notes/compressing-websites-into-urls/). The compression system:

- **Automatically compresses** large OpenAPI specifications to avoid browser URL length limits
- **Falls back gracefully** to uncompressed format when compression doesn't provide benefits
- **Uses native browser APIs** (CompressionStream/DecompressionStream) for optimal performance
- **Maintains backward compatibility** with uncompressed URLs
- **Shows compression statistics** including size reduction percentage

### Technical Details

- **Compression**: Uses `CompressionStream` with `deflate-raw` algorithm
- **Encoding**: Base64 encoding for URL safety
- **Decompression**: Client-side using `DecompressionStream` API
- **Fallback**: Automatic fallback to uncompressed format when needed
- **URL Parameters**: 
  - `?c=<compressed>` for compressed specifications
  - `?spec=<uncompressed>` for legacy uncompressed specifications

## Supported Formats

- OpenAPI 3.x (YAML or JSON)
- Swagger 2.0 (YAML or JSON)

## Local Development

To run locally:

1. Clone this repository
2. Open `index.html` in your web browser
3. Or serve it with a local web server:

   ```bash
   # Using Python 3
   python -m http.server 8000

   # Using Node.js (if you have http-server installed)
   npx http-server
   ```

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project uses Swagger UI, which is licensed under the Apache 2.0 License.
