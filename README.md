# Lightshare - Modern File Sharing Application

A secure, modern file sharing application with advanced encryption, error correction, and real-time collaboration features.

## Features

- **Advanced Encryption**: Multiple encryption methods (CRC32 for PDFs, Hamming codes for images, AES-GCM for videos)
- **Error Correction**: Automatic error detection and retransmission with integrity verification
- **Real-time Collaboration**: WebSocket-based real-time file sharing and chat
- **Workspace Management**: Create and manage secure workspaces with member permissions
- **Modern UI**: Clean, responsive design with dark and light themes
- **File Viewing**: View files directly in the chat interface (PDFs, images, videos)

## Installation

1. Clone the repository
2. Navigate to the backend directory: `cd backend`
3. Install dependencies: `npm install`
4. Initialize the database: `npm run setup`
5. Start the server: `npm start` (or `npm run dev` for development)

## Usage

1. Open your browser and navigate to `http://localhost:3000`
2. Sign up for a new account or log in with existing credentials
3. Create a new workspace or join an existing one
4. Start sharing files with advanced encryption and error correction

## Technical Details

### Crypto Fix
- Fixed deprecated `crypto.createCipher` by replacing with `crypto.createCipheriv`
- Updated PDF encryption to use AES-256-CBC with proper IV handling
- Enhanced security with proper key and IV generation

### UI Updates
- Modern dark theme landing page with gradient effects
- Clean, minimal workspace interface
- Enhanced authentication pages with consistent branding
- Responsive design for mobile and desktop

### File Encryption Methods
- **PDF Files**: CRC32 checksum with AES-256-CBC encryption
- **Image Files**: Hamming code error correction
- **Video Files**: AES-GCM encryption with authentication

### Error Handling
- Automatic retransmission after 1-minute delay on corruption detection
- Maximum 5 retransmission attempts before marking as failed
- Real-time error reporting and status updates

## Environment Variables

- `PORT`: Server port (default: 3000)

## License

MIT License - see LICENSE file for details
