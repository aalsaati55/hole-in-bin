# Hole-In-Bin Progress Notes

## Foundational Knowledge
- Stack layout: buffer → saved RBP → return address
- Return address hijacking: overwrite return address to redirect execution
- Offset calculation: use unique patterns to find exact RIP overwrite position
- Understanding of how `call` pushes return address and `ret` pops it into RIP

## Challenges Completed
(Will be updated as we progress)

## Current Challenge
(Waiting to explore VM and identify challenges)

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
