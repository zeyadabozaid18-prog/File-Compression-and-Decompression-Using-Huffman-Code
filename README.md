# Huffman File Compression & Decompression

## 📌 Overview
A C++ project that implements the **Huffman Coding Algorithm** to compress and decompress files efficiently.

The project uses frequency analysis and Huffman Trees to generate variable-length binary codes, assigning shorter codes to frequently occurring characters and longer codes to less frequent ones.

## 🚀 Features
- **File Compression:** Compresses files using Huffman Coding.
- **File Decompression:** Reconstructs the original file from its compressed data.
- **Frequency Analysis:** Calculates the frequency of each byte in the input file.
- **Huffman Tree Construction:** Builds a binary tree based on character frequencies.
- **Binary Encoding & Decoding:** Converts file data into Huffman codes and decodes it back.
- **Coding Information Storage:** Saves the information required for decompression.
- **Recursive Compression:** Supports multiple compression rounds, up to 5 rounds.

## 🛠️ Technologies Used
- C++
- Object-Oriented Programming (OOP)
- File Handling (Binary File I/O)
- Arrays and Pointers
- Recursion
- Huffman Coding Algorithm
- Data Structures and Algorithms

## 🏗️ Main Components

| Class | Responsibility |
|---|---|
| `FrequencyTable` | Calculates byte frequencies. |
| `HuffmanTree` | Builds the Huffman Tree. |
| `HuffmanCodes` | Generates Huffman codes. |
| `FileCompressor` | Handles file compression. |
| `FileDecompressor` | Handles file decompression. |
| `DecodingNode` | Builds the decoding tree. |
| `RecursiveCompressor` | Manages multiple compression rounds. |

## 📂 Output Files
The compression process generates:
- `.com` files containing compressed binary data.
- `.cod` files containing the coding information required for decompression.

For recursive compression, additional files are generated for each round.

## 🎯 Project Objectives
- Understand and implement the Huffman Coding Algorithm.
- Apply Object-Oriented Programming concepts.
- Practice working with binary files.
- Improve understanding of trees, recursion, and data structures.
- Explore lossless data compression techniques.

## 👨‍💻 Authors
Developed as a collaborative Computer Engineering project.

## 📜 License
This project is intended for educational purposes.
