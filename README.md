# Sign Request Generator

A web application for processing digital signature verification requests. Upload files, generate modified requests, and verify signatures using CryptoPro DSS API.

## Features

- Parse and process JSON requests with document information
- Auto-detect and match binary files with their signature (.sig) files
- Generate modified requests with base64-encoded content
- Verify digital signatures via CryptoPro DSS API
- Display detailed verification results

## Tech Stack

- Vue 3
- Vite
- Vanilla CSS

## Getting Started

### Installation

```bash
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

```bash
npm run preview
```

## Deployment

This application is configured for Netlify deployment. Simply:

1. Connect your repository to Netlify
2. Netlify will automatically use the settings from `netlify.toml`
3. Build command: `npm run build`
4. Publish directory: `dist`

Or deploy manually:

```bash
npm run build
netlify deploy --prod --dir=dist
```

## Usage

1. **Paste Request JSON**: Copy your request JSON into the left textarea
2. **Upload Files**: Drag and drop or select files. The app will auto-match .sig files to their corresponding binary files by name
3. **Generate**: Click "Generate" to create the modified request with base64-encoded files
4. **Check**: Click "Check" to verify signatures via the CryptoPro DSS API
5. **View Results**: Detailed verification results will appear below

## File Matching

The app automatically matches signature files to binary files by name:
- `document.pdf` + `document.pdf.sig` → matched pair
- Files are grouped by base name for automatic pairing

## API Integration

Verification requests are sent to:
```
POST https://dss.cryptopro.ru/verify/rest/api/signatures
```

Request format:
```json
{
  "Source": "base64_content_of_binary_file",
  "Content": "base64_content_of_signature_file",
  "SignatureType": "CMS"
}
```

## License

MIT
