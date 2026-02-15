# Hole-In-Bin Progress Notes

## Foundational Knowledge
- Stack layout: buffer → saved EBP → return address (32-bit)
- Return address hijacking: overwrite return address to redirect execution
- Offset calculation: use unique patterns to find exact EIP overwrite position
- Understanding of how `call` pushes return address and `ret` pops it into EIP
- 32-bit system: EIP/ESP/EBP (4 bytes each), not RIP/RSP/RBP (8 bytes)

## System Information
- Architecture: i686 (32-bit)
- ASLR: Enabled (value 2)
- Total Challenges: 11 (ex00 → ex11)

## Challenges Completed

### ex00 ✅
- **Goal**: Change the 'modified' variable
- **Type**: Variable overwrite via buffer overflow
- **Vulnerability**: `gets()` function with no bounds checking
- **Stack Layout**:
  - Buffer at ESP+0x1c (28 bytes offset)
  - Modified variable at ESP+0x5c (92 bytes offset)
  - Distance: 0x40 = 64 bytes
- **Exploit**: Send >64 bytes to overflow buffer and overwrite `modified` with non-zero value
- **Success**: "you have changed the 'modified' variable" message displayed

### ex01 ✅
- **Goal**: Set variable to exact value 0x61626364
- **Type**: Precise value overwrite via buffer overflow
- **Vulnerability**: `strcpy()` function copying argv[1] with no bounds checking
- **Stack Layout**:
  - Buffer at ESP+0x1c (28 bytes offset)
  - Target variable at ESP+0x5c (92 bytes offset)
  - Distance: 0x40 = 64 bytes
- **Target Value**: 0x61626364 (little-endian: bytes 64 63 62 61)
- **Key Learning**: Little-endian byte ordering - bytes written in reverse order in memory
- **Exploit**: `./bin AAAA...AAAdcba` (64 A's + "dcba" which becomes 0x61626364 in little-endian)
- **Success**: "you have correctly got the variable to the right value" message displayed

### ex02 ✅
- **Goal**: Set variable to exact value 0x0d0a0d0a
- **Type**: Environment variable buffer overflow
- **Vulnerability**: `strcpy()` copying from `getenv("GREENIE")` with no bounds checking
- **Stack Layout**:
  - Buffer at ESP+0x18 (24 bytes offset)
  - Target variable at ESP+0x58 (88 bytes offset)
  - Distance: 0x40 = 64 bytes
- **Target Value**: 0x0d0a0d0a (little-endian: \x0a\x0d\x0a\x0d = newline/carriage return pattern)
- **Exploit**: `export GREENIE=$(python -c 'print "A"*64 + "\x0a\x0d\x0a\x0d"')` then `./bin`
- **Success**: "you have correctly modified the variable" message displayed

### ex03 ✅
- **Goal**: Redirect code flow to win() function
- **Type**: Function pointer hijacking (indirect call control)
- **Vulnerability**: `gets()` function with no bounds checking
- **Mechanism**: Program uses `call *%eax` where EAX is loaded from stack variable at ESP+0x5c
- **Stack Layout**:
  - Buffer at ESP+0x1c (28 bytes offset)
  - Function pointer at ESP+0x5c (92 bytes offset)
  - Distance: 0x5c - 0x1c = 0x40 = 64 bytes
- **Target Function**: `win()` at address 0x08048424
- **Key Learning**: Function pointer overwrite - hijack indirect calls by controlling stack data
- **Exploit**: `python -c 'print "A"*64 + "\x24\x84\x04\x08"' | ./bin`
  - 64 bytes to fill buffer
  - 4 bytes to overwrite function pointer with win() address
  - Address in little-endian: 0x08048424 → \x24\x84\x04\x08
- **Success**: "calling function pointer, jumping to 0x08048424" then "code flow successfully changed"

### ex04 ✅
- **Goal**: Redirect code flow to win() function
- **Type**: True return address hijacking (EIP overwrite)
- **Vulnerability**: `gets()` function with no bounds checking
- **Mechanism**: Direct return address overwrite - when `ret` executes, it pops our controlled value into EIP
- **Stack Layout**:
  - Stack frame size: 0x50 (80 bytes)
  - Buffer at ESP+0x10 (16 bytes offset)
  - Saved EBP at ESP+0x50
  - Return address at ESP+0x54
  - Distance: 0x54 - 0x10 = 0x44 = 68 bytes
- **Target Function**: `win()` at address 0x080483f4
- **Key Learning**: Classic stack buffer overflow - overwrite saved return address to hijack control flow
- **Exploit**: `python -c 'print "A"*76 + "\xf4\x83\x04\x08"' | ./bin`
  - 68 bytes to fill buffer
  - 4 bytes to overwrite saved EBP
  - 4 bytes to overwrite return address with win() address
  - Address in little-endian: 0x080483f4 → \xf4\x83\x04\x08
- **Success**: "code flow successfully changed" message displayed

## Current Challenge: ex05
- **Status**: Not started

## Tools to Use
- GDB with PEDA
- Radare2
- Ghidra (Listing View only - NO decompiler)
- Python for exploit scripts

## Key Commands Reference
```bash
# Pattern generation (in GDB with PEDA)
pattern create 200

# Find offset
pattern offset <address>

# Run with input
run < input.txt
python exploit.py | ./binary
```
