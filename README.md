# Caesar Cipher Program

A simple Python implementation of the classic **Caesar Cipher**.  
This project allows users to encrypt and decrypt messages by shifting each alphabetic character by a fixed number of positions.

## Features

- Encrypt plaintext messages.
- Decrypt ciphertext messages.
- Preserves spaces, numbers, and punctuation.
- Supports both uppercase and lowercase letters.
- Interactive command-line menu.
- Validates shift key input to ensure it is an integer.

## How It Works

The Caesar Cipher shifts every letter in the alphabet by a given key.

For example:

- `A` shifted by `2` becomes `C`
- `Z` shifted by `2` becomes `B`

Non-alphabetic characters remain unchanged.

## Files

- `caesar_cipher.ipynb` - Jupyter Notebook containing the full Caesar Cipher program.

## Requirements

- Python 3.x
- Jupyter Notebook or Google Colab

## Usage

1. Open `caesar_cipher.ipynb` in Jupyter Notebook or Google Colab.
2. Run all cells.
3. Choose one of the following options:
   - `1` to encrypt a message
   - `2` to decrypt a message
   - `3` to quit
4. Enter your message and shift key when prompted.

## Example

### Encryption
**Input:**
- Message: `I LOVE CHOCOLATE`
- Shift Key: `2`

**Output:**
- `K NQXG EJQEQNCVG`

### Decryption
**Input:**
- Message: `K NQXG EJQEQNCVG`
- Shift Key: `2`

**Output:**
- `I LOVE CHOCOLATE`

## Code Structure

The notebook includes the following functions:

- `encrypt(message, key)`  
  Encrypts a message using the Caesar Cipher.

- `decrypt(message, key)`  
  Decrypts a message by reversing the shift.

- `get_valid_key()`  
  Prompts the user until a valid integer key is entered.

- `main()`  
  Runs the interactive menu-driven program.

## Notes

- The cipher works only on alphabetic characters.
- Negative shift values are supported.
- The program is case-sensitive and keeps the original letter casing.

## Future Improvements

- Add file input/output support.
- Create a GUI version.
- Support brute-force attack demonstration.
- Add unit tests for encryption and decryption.

## License

This project is open for educational use.
