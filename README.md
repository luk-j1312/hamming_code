# Hamming Code Encoder/Decoder

## Overview
This project implements **Hamming code encoding and decoding** in TOY machine language to simulate reliable communication over noisy channels.

The system encodes 4-bit messages into 7-bit codewords by adding parity bits, enabling detection and correction of any single-bit transmission error.

## Approach
The encoder computes three parity bits for each 4-bit message to produce a 7-bit Hamming codeword with **even parity constraints**.

The decoder recomputes parity checks on received codewords to detect corruption. The pattern of failed parity checks identifies the erroneous bit, allowing single-bit error correction before recovering the original message.

## Implementation Details
Two TOY assembly programs were developed:

- **Encoder**: reads 4-bit messages, computes parity bits using bitwise operations, and outputs 7-bit codewords  
- **Decoder**: reads encoded messages, performs parity verification, corrects single-bit errors, and reconstructs the original message  

The implementation emphasizes efficient low-level manipulation of binary data within a constrained machine-language environment.

## Concepts Used
- Error-correcting codes  
- Hamming codes  
- Bitwise operations  
- Parity checking  
- Fault-tolerant communication  

## Purpose
This assignment demonstrates how redundancy and low-level bit manipulation can be used to build robust communication systems capable of correcting transmission errors.