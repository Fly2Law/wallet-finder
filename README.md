# Wallet Finder
<img width="500" height="750" alt="image" src="https://github.com/user-attachments/assets/f143a446-1cba-459c-b40c-dd8b5a89a889" />

## A Python tool that generates random 12-word BIP39 mnemonics and checks balances on Ethereum, BNB Smart Chain, and Bitcoin through public blockchain APIs.

## Instructions:
1. Download the script, run it on VS Studio or Windows terminal
**The script runs an infinite loop that:**
2. Change **MNEMONIC_LENGTH** to 24/18/12/8-word mnemonic from the BIP-39 wordlist (2048 words)
3. Converts the mnemonic into a private key (hex) via `cryptofuzz`.
4. Derives addresses:
   - **Ethereum** — `eth.hex_addr(convert_hex)`
   - **BNB Smart Chain** — same EVM address (BSC is Ethereum-compatible)
   - **Bitcoin** — `util.hex_to_addr(convert_hex, True)` (compressed format)
5. Queries balances through public APIs:
   - ETH / BNB — Atomic Wallet / Guarda (`ethbook.guarda.co`, `bsc-nn.atomicwallet.io`)
   - BTC — Blockstream Esplora (`blockstream.info`)

## Requirements:
- Python 3.8+
- VS Studio(option)

## Windows (Install Dependencies with PIP)
```sh
pip install cryptofuzz
pip install colorthon
pip install requests
pip install requests-random-user-agent
```

### On first run, the script automatically downloads bip39.txt (the 2048-word BIP-39 wordlist) from GitHub if the file is not already in the directory.

## Address Derivation
| Asset|           Method                  |        Notes          |
| ---- |      -----------------            |      ---------        |
| ETH  |     eth.hex_addr(convert_hex)     |    EVM address 0x...  |
| BNB  |        same eth_addr              | BSC is EVM-compatible |
| BTC  |util.hex_to_addr(convert_hex, True)| compressed P2PKH 1... |

## Saving Findings
When any asset has a non-zero balance, an entry is appended to found.txt:
```text
[2011-12-02]
Mnemonic: word1 word2 ... word12
Private Key: 0xabc123...
ETH: 0x... | Balance: 0.0123
BNB: 0x... | Balance: 0.5
BTC: 1... | Balance: 0.00045
```

## Project Structure

```text
.
├── wallet-cracker.py   # Main script
├── bip39.txt           # BIP-39 wordlist (auto-downloaded)
├── found.txt           # Findings log (created on first hit)
└── requirements.txt    # Dependencies
```

## Limitations & Warnings
- Public APIs — blockstream.info, ethbook.guarda.co, bsc-nn.atomicwallet.io have rate limits and may be unavailable.Add time.sleep() and exception handling for high-frequency requests.

- No try/except around requests.get in the original version - the script crashes on network errors. Wrap all requests defensively.

- Confirmed balance only — mempool_stats (unconfirmed transactions) is not included.

## Make a donation 

- BTC: `bc1qdcttch9mr27vas2r4d6gvdkfmuk69wwjzxtckk`
- ETH: `0xf5496AAB708c4049D93184befDD15f678892a2bC`
- SOL: `A54o7LysingByhVPdhLXGLxZtBxavDVfr8p2mW4YFX21`

**Good luck!**

# Disclaimer
**This project is for educational purposes — to study BIP-39, BIP-32, address derivation, and blockchain API usage. Using it to access walletswithout the owner's permission is illegal.**
