# Steganography

A simple steganography tool for hiding data in images using the least‑significant bit (LSB) technique.

## Building

Compile the source with your preferred C compiler:

```bash
# Using GCC
gcc -o steganography steganography.c
```

## Usage

```bash
# Encode a message into an image
./steganography encode -i input.png -o output.png -m "secret message"

# Decode a message from an image
./steganography decode -i output.png
```

- `encode` hides the given message inside `input.png` and writes the result to `output.png`.
- `decode` extracts and prints any hidden message from `input.png`.

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
