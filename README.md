# BitForge Wallet 🪙

A multi-chain cryptocurrency wallet supporting **Ethereum** and **Solana** with a browser extension UI and web-based interface.

## Features

✨ **Multi-Chain Support**
- Ethereum wallet creation and management
- Solana wallet creation and management
- Support for both mainnet and custom RPC endpoints

🔐 **Security**
- Private key management
- Secure wallet import/export
- Browser extension for safe interaction

🌐 **User Interfaces**
- React-based web interface with Vite
- Chrome/Firefox browser extension
- Express.js backend API

## Project Structure

```
BitForge-Wallet/
├── server.js                          # Express backend server
├── wallet.js                          # Core wallet logic
├── react-wallet-connector/            # Web UI (React + Vite)
│   ├── src/
│   │   ├── App.jsx                   # Main React component
│   │   ├── App.css                   # Styling
│   │   ├── main.jsx                  # React entry point
│   │   └── assets/                   # Static assets
│   ├── index.html                    # HTML template
│   ├── vite.config.js                # Vite configuration
│   ├── eslint.config.js              # ESLint configuration
│   └── package.json
├── wallet-extension/                  # Browser extension
│   ├── manifest.json                 # Extension metadata
│   ├── popup.html                    # Extension popup UI
│   ├── popup.js                      # Popup logic
│   ├── background.js                 # Service worker
│   ├── myWallet.js                   # Extension wallet logic
│   ├── icons/                        # Extension icons
│   ├── js/                           # JavaScript modules
│   └── libs/                         # External libraries
├── package.json                      # Root dependencies
└── .env.example                      # Environment variables template
```

## Prerequisites

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **Web3 Provider**:
  - Ethereum: Infura, Alchemy, or custom RPC endpoint
  - Solana: QuickNode, Helius, or custom RPC endpoint

## Installation

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/bitforge-wallet.git
cd bitforge-wallet
```

### 2. Install root dependencies
```bash
npm install
```

### 3. Install React wallet connector dependencies
```bash
cd react-wallet-connector
npm install
cd ..
```

### 4. Setup environment variables
Create a `.env` file in the root directory:
```env
ETHEREUM_RPC=https://mainnet.infura.io/v3/YOUR_INFURA_KEY
SOLANA_RPC=https://api.mainnet-beta.solana.com
PORT=5000
```

⚠️ **Never commit `.env` files with real keys to GitHub!**

## Running the Application

### Backend Server
```bash
node server.js
```
The API will be available at `http://localhost:5000`

### React Web Interface
```bash
cd react-wallet-connector
npm run dev
```
Visit `http://localhost:5173` in your browser

### Browser Extension
1. Open Chrome and navigate to `chrome://extensions/`
2. Enable **Developer mode** (toggle in top right)
3. Click **Load unpacked**
4. Select the `wallet-extension` folder
5. The extension will appear in your toolbar

## API Endpoints

### Wallet Management
- `POST /create-wallet` - Create a new wallet
- `POST /connect-wallet` - Connect an existing wallet
- `GET /wallet-balance` - Get wallet balance
- `POST /send-transaction` - Send a transaction

### Blockchain Utilities
- `POST /get-eth-balance` - Get Ethereum balance
- `POST /get-sol-balance` - Get Solana balance
- `POST /validate-address` - Validate wallet address

## Usage Examples

### Create a New Wallet
```javascript
const response = await fetch('http://localhost:5000/create-wallet', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ blockchain: 'ethereum' })
});
const wallet = await response.json();
console.log(wallet.address);
```

### Connect Existing Wallet
```javascript
const response = await fetch('http://localhost:5000/connect-wallet', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    blockchain: 'solana',
    privateKey: 'your_private_key_here'
  })
});
```

## Technologies Used

### Frontend
- **React** 18.2.0 - UI library
- **Vite** 4.3.9 - Build tool
- **Sweet Alert 2** - User notifications

### Backend
- **Express.js** 4.21.2 - Web framework
- **Web3.js** 4.16.0 - Ethereum interactions
- **@solana/web3.js** 1.98.0 - Solana interactions
- **CORS** - Cross-origin requests
- **dotenv** - Environment management

### Extension
- **Chrome Extension API** (Manifest V3)
- **Web3.js** and **Solana Web3.js** libraries

## Security Considerations

⚠️ **Important Security Notes:**

1. **Never commit private keys or secrets** - Use `.env` files (add to `.gitignore`)
2. **Validate all user inputs** - Especially private keys and addresses
3. **Use HTTPS in production** - Never transmit sensitive data over HTTP
4. **Limit RPC endpoint access** - Use whitelisted domains
5. **Regular security audits** - Have your smart contract interactions reviewed
6. **Keep dependencies updated** - Regularly run `npm audit`

## Development

### Code Style
```bash
# Check ESLint configuration
cd react-wallet-connector
npm run lint
```

### Building for Production
```bash
# Build React app
cd react-wallet-connector
npm run build

# Node server
npm run build
```

## Common Issues

### "ETHEREUM_RPC is not set"
- Ensure `.env` file exists in root directory
- Verify `ETHEREUM_RPC` environment variable is set

### "Invalid Ethereum Private Key"
- Check private key format (should be 0x prefixed)
- Ensure key is valid hexadecimal

### Extension Not Loading
- Verify `manifest.json` is valid
- Check browser console for errors
- Clear extension cache and reload

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## Disclaimer

⚠️ **This is a hackathon project!** Use at your own risk:
- Not audited for production use
- Handle private keys carefully
- Test on testnets before mainnet
- Not responsible for lost funds

## Support

For issues and questions:
- 📧 Email: your.email@example.com
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/bitforge-wallet/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/yourusername/bitforge-wallet/discussions)

## Roadmap

- [ ] Multi-signature wallet support
- [ ] Hardware wallet integration (Ledger, Trezor)
- [ ] Token swaps
- [ ] NFT management
- [ ] Mobile app version
- [ ] Advanced security features (2FA, biometric)

---

**Built with ❤️ for Hack-NU-Thon**
