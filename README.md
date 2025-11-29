# Image Steganography Tool

A client-side web application for hiding and extracting secret messages in images using LSB (Least Significant Bit) steganography.

## Features

- **Encode Mode**: Hide secret text messages inside images
- **Decode Mode**: Extract hidden messages from steganographic images
- **100% Client-Side**: All processing happens in your browser using HTML5 Canvas API
- **Hacker Aesthetic**: Minimalist dark UI with terminal-style design
- **Drag & Drop**: Easy image upload with drag-and-drop support

## How It Works

The tool uses LSB (Least Significant Bit) steganography to hide messages:
- Messages are converted to binary
- Each bit is stored in the least significant bit of RGB pixel values
- The changes are imperceptible to the human eye
- A delimiter marks the end of the hidden message

## Installation

1. Install dependencies:
```bash
npm install
```

2. Run development server:
```bash
npm run dev
```

3. Build for production:
```bash
npm run build
```

## Usage

### Encoding a Message
1. Select "ENCODE" mode
2. Upload or drag-and-drop an image
3. Type your secret message
4. Click "ENCODE_MESSAGE"
5. Download the steganographic image

### Decoding a Message
1. Select "DECODE" mode
2. Upload the steganographic image
3. Click "DECODE_MESSAGE"
4. View the extracted secret message

## Tech Stack

- React 18
- TypeScript
- Tailwind CSS
- Vite
- HTML5 Canvas API

## Security Notes

- Messages are NOT encrypted, only hidden
- For sensitive data, encrypt before encoding
- PNG format recommended for lossless encoding
- JPEG compression may corrupt hidden messages

## License

MIT
