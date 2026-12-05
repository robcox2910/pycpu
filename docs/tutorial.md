---
title: "Build your own CPU in Python, step by step"
description: "A hands-on tutorial: build a tiny 16-bit CPU in about 115 lines of plain Python, with registers, a program counter, fetch, decode and execute, an assembler and a countdown that prints."
---

# Build your own CPU in Python, step by step

In this tutorial you'll write a tiny CPU from nothing, in about 115 lines
of plain Python. There are no libraries and nothing to install. You need
Python 3.10 or newer and a text editor.

Think of the cook from [What Is a CPU?](concepts/what-is-a-cpu.md), with a
stack of numbered recipe cards on the wall. The cook puts a finger on a
card, reads it, does what it says, and moves the finger on to the next
card. Your CPU will do the same. The cards are numbers in a list, the
finger is the program counter, and the bowls on the counter are eight
registers that each hold one number.

PyCPU builds its CPU out of thousands of NAND gates. Yours skips the
gates and uses ordinary Python sums, like PyCPU's own fast engine
(`FastMachine`), which follows the same rules. Your CPU speaks a small
slice of PyCPU's real instruction set: the same 16-bit words and the same
opcode numbers, with the fields in the same places. So a program
assembled by your assembler gives exactly the same numbers as PyCPU's.

Make a new file called `tiny_cpu.py` and build it up as you go.

## Step 1: Instructions Are Numbers

Memory only holds numbers, so an instruction has to be a number too.
Every instruction is one 16-bit word: a whole number from 0 to 65535.
The word is cut into boxes called fields, like a form with a box for each
answer.

- The top 4 bits are the opcode, which says what to do. `li` (load
  immediate, "put this number in a register") is 2, and `halt` is 15.
- The next 3 bits are `rd`, the register the answer goes in. Three bits
  can count from 0 to 7, which is why there are eight registers, `r0` to
  `r7`.
- Below that come `ra` and `rb`, the two registers to read, and `fn`,
  which picks add or subtract.
- Some instructions need a number of their own, such as the 5 in "put 5
  in `r1`". That number is called the immediate, and it sits in the low
  bits, sharing the room that `ra`, `rb` and `fn` would use.

`encode` slides each field to its place with `<<` and glues them together
with `|`. `decode` does the opposite: `>>` slides a field back down and
`& 7` keeps only its three bits. Two instructions, `br` and `addi`, can
carry a negative number. Their immediate uses the top bit for the sign
(the trick is called two's complement), so `decode` turns, say, the 8 bits
`11111111` into -1 rather than 255.

<!-- fmt:off -->
```python
WORD_MASK = 0xFFFF  # a word is 16 bits, so it holds 0 to 65535
OUTPUT_PORT = 0xFFFF  # storing a word at this address prints it as a character
OPCODES = {"add": 0, "sub": 0, "li": 2, "load": 4, "store": 5, "jmp": 6, "br": 8, "addi": 14,
           "halt": 15}
ALU_FUNCTIONS = {"add": 0, "sub": 1}
CONDITIONS = {"eq": 0, "ne": 1}
IMMEDIATE_BITS = {2: 8, 6: 12, 8: 9, 14: 8, 15: 8}  # opcode -> how many bits its number gets
SIGNED = {8, 14}  # the numbers for br and addi can be negative


def encode(opcode, rd=0, ra=0, rb=0, fn=0, imm=0):
    """Pack an instruction's fields into one 16-bit word."""
    bits = IMMEDIATE_BITS.get(opcode, 0)
    return (opcode << 12) | (rd << 9) | (ra << 6) | (rb << 3) | fn | (imm & ((1 << bits) - 1))


def decode(word):
    """Unpack a 16-bit word into its fields: (opcode, rd, ra, rb, fn, imm)."""
    opcode = word >> 12
    bits = IMMEDIATE_BITS.get(opcode, 0)
    imm = word & ((1 << bits) - 1)
    if opcode in SIGNED and imm >> (bits - 1):  # a top bit of 1 means a negative number
        imm -= 1 << bits
    return opcode, (word >> 9) & 7, (word >> 6) & 7, (word >> 3) & 7, word & 7, imm
```
<!-- fmt:on -->

Try it:

```python
print(f"{encode(OPCODES['li'], rd=1, imm=5):#06x}")
print(f"{encode(OPCODES['add'], rd=3, ra=1, rb=2):#06x}")
print(f"{encode(OPCODES['addi'], rd=1, imm=-1):#06x}")
print(decode(0xE2FF))
```

```text
0x2205
0x0650
0xe2ff
(14, 1, 3, 7, 7, -1)
```

`#06x` prints a number in hexadecimal, which packs 4 bits into each
digit, so the first digit you see is the opcode. These are the same words
PyCPU's [instruction set](reference/instruction-set.md) gives for
`li r1, 5`, `add r3, r1, r2` and `addi r1, -1`. When you decode
`0xE2FF` you get opcode 14 (`addi`), register 1 and the number -1. The 3,
7 and 7 in the middle are just the bits of the immediate seen through the
`ra`, `rb` and `fn` boxes, and `addi` never looks at them.

## Step 2: The Machine's Parts

Now the machine itself. It has eight registers, a program counter called
`pc` that holds the address of the next instruction, and a memory, which
is just a list of words. Everything starts at 0, just as PyCPU's registers
do when you switch it on.

There's one more part: the zero flag. It's a single true-or-false lamp
that remembers whether the last sum came out as 0. Your CPU will use it
to decide when a loop should stop. PyCPU has four of these flags; one is
enough for now.

A register holds 16 bits, so what happens when a sum goes past 65535?
It wraps round to 0, like a car's mileage counter. `set_zero` does that
with `& WORD_MASK`, which keeps only the bottom 16 bits, and then sets the
zero flag.

```python
class Machine:
    """A tiny 16-bit CPU: eight registers, a program counter, a zero flag and some memory."""

    def __init__(self, words=64, trace=False):
        self.registers = [0] * 8  # r0 to r7
        self.pc = 0  # the program counter: the address of the next instruction
        self.zero = False  # the zero flag: was the last answer 0?
        self.memory = [0] * words
        self.output = []
        self.halted = False
        self.steps = 0
        self.trace = trace

    def load(self, words):
        """Copy a program into memory, starting at address 0."""
        self.memory[: len(words)] = words

    def set_zero(self, answer):
        """Wrap an answer round to 16 bits, set the zero flag from it, and return it."""
        answer &= WORD_MASK
        self.zero = answer == 0
        return answer
```

Try it:

```python
machine = Machine()
print(len(machine.memory), "words of memory, and the registers are", machine.registers)
print(machine.set_zero(65535 + 1), machine.zero)
print(machine.set_zero(0 - 1), machine.zero)
```

```text
64 words of memory, and the registers are [0, 0, 0, 0, 0, 0, 0, 0]
0 True
65535 False
```

65535 + 1 wraps round to 0 and lights the zero flag. Going the other way,
0 - 1 wraps round to 65535, the biggest number a word can hold. The demo
at the end uses this to reach the output port.

## Step 3: Fetch, Decode, Execute

Every CPU, PyCPU's included, repeats the same three jobs over and over:

1. Fetch: read the word at `pc`, and add 1 to `pc` so it points at the
   next instruction.
2. Decode: cut the word into its fields.
3. Execute: do what the opcode says.

Here's what each opcode does in your CPU:

| Opcode | Written as | What it does |
|--------|------------|--------------|
| 0 | `add rd, ra, rb` or `sub rd, ra, rb` | Put `ra + rb` (or `ra - rb`) in `rd`, and set the zero flag |
| 2 | `li rd, n` | Put the number `n` (0 to 255) in `rd` |
| 4 | `load rd, [ra]` | Copy the word at the address in `ra` into `rd` |
| 5 | `store rd, [ra]` | Copy `rd` into memory at the address in `ra` |
| 6 | `jmp address` | Carry on from `address` |
| 8 | `br eq, target` or `br ne, target` | Hop to `target` if the zero flag is on (`eq`) or off (`ne`) |
| 14 | `addi rd, n` | Add `n` (-128 to 127) to `rd`, and set the zero flag |
| 15 | `halt` | Stop |

The square brackets in `[ra]` mean "the memory at the address in `ra`".
Storing to the address 65535 (`0xFFFF`) is special. It doesn't go into
memory at all. It's the output port, which works like a screen: the word
is printed as a character. PyCPU's output port sits at the same address.

`br` (branch) doesn't hold an address. It holds how far to hop, counted
from the instruction after it, because `pc` has already moved on by the
time it runs. So -2 means "go back two".

Add `step` to the `Machine` class. Python's `match` checks the opcode
against each `case` in turn. When `trace` is on, `step` prints the
address, the word and registers `r1` to `r4` after each instruction.

<!-- fmt:off -->
```python
    def step(self):
        """Fetch one instruction, decode it and execute it."""
        address = self.pc
        word = self.memory[address]  # fetch
        self.pc = (self.pc + 1) & WORD_MASK
        opcode, rd, ra, rb, fn, imm = decode(word)  # decode
        r = self.registers
        match opcode:  # execute
            case 0:  # add or sub
                r[rd] = self.set_zero(r[ra] + r[rb] if fn == 0 else r[ra] - r[rb])
            case 2:  # li
                r[rd] = imm
            case 4:  # load
                r[rd] = self.memory[r[ra]]
            case 5 if r[ra] == OUTPUT_PORT:  # store to the output port
                self.output.append(chr(r[rd]))
            case 5:  # store
                self.memory[r[ra]] = r[rd]
            case 6:  # jmp
                self.pc = imm
            case 8:  # br: hop if the condition holds
                if self.zero == (rd == CONDITIONS["eq"]):
                    self.pc = (self.pc + imm) & WORD_MASK
            case 14:  # addi
                r[rd] = self.set_zero(r[rd] + imm)
            case 15:  # halt
                self.halted = True
        self.steps += 1
        if self.trace:
            print(f"{address:2}  {word:#06x}  r1-r4 = {r[1:5]}  zero = {self.zero}")
```
<!-- fmt:on -->

Here's a countdown, written as raw numbers. It's the same four words that
PyCPU's [What Is a CPU?](concepts/what-is-a-cpu.md) page runs: put 3 in
`r1`, take 1 away, hop back two if the answer wasn't zero, then stop.

```python
machine = Machine(trace=True)
machine.load([0x2203, 0xE2FF, 0x83FE, 0xF000])
while not machine.halted:
    machine.step()
```

```text
 0  0x2203  r1-r4 = [3, 0, 0, 0]  zero = False
 1  0xe2ff  r1-r4 = [2, 0, 0, 0]  zero = False
 2  0x83fe  r1-r4 = [2, 0, 0, 0]  zero = False
 1  0xe2ff  r1-r4 = [1, 0, 0, 0]  zero = False
 2  0x83fe  r1-r4 = [1, 0, 0, 0]  zero = False
 1  0xe2ff  r1-r4 = [0, 0, 0, 0]  zero = True
 2  0x83fe  r1-r4 = [0, 0, 0, 0]  zero = True
 3  0xf000  r1-r4 = [0, 0, 0, 0]  zero = True
```

Watch the address column. It goes 0, 1, 2, then back to 1, because the
`br` at address 2 sent `pc` back. When `r1` reaches 0 the zero flag
lights up, the branch doesn't hop, and the machine falls through to
`halt`. So a loop is nothing more than an instruction that moves `pc`
backwards.

## Step 4: An Assembler

Writing `0x83FE` by hand is no fun, and if you add a line, every hop
that crosses it changes. An assembler lets you write instructions as words and
turns them into numbers for you. The short names like `li` and `addi` are
called mnemonics.

It also handles labels. A label is a name followed by a colon, such as
`again:`, and it stands for the address of the instruction after it. The
assembler can't know where every label is until it has read the whole
program, so it reads it twice:

- Pass 1 cuts off comments (anything after a `;`), and writes down the
  address of each label. Every instruction is one word, so a label's
  address is just how many instructions came before it.
- Pass 2 turns each line into a word. `OPERANDS` says which field each
  operand fills. For `br`, it turns the target label into a hop:
  the target minus the address after the `br`.

`number` reads one operand. It knows labels, the conditions `eq` and
`ne`, registers like `r3` or `[r2]`, and numbers. `int(text, 0)` reads
`-1`, `48` or `0x2A`.

<!-- fmt:off -->
```python
OPERANDS = {"add": "rd ra rb", "sub": "rd ra rb", "li": "rd imm", "load": "rd ra", "store": "rd ra",
            "jmp": "imm", "br": "rd imm", "addi": "rd imm", "halt": "imm"}


def number(text, labels):
    """Turn one operand, such as 'r3', '[r2]', 'ne', '-1', '0x2A' or a label, into a number."""
    text = text.strip().strip("[]")
    if text in labels:
        return labels[text]
    if text in CONDITIONS:
        return CONDITIONS[text]
    if text.startswith("r"):
        return int(text[1:])
    return int(text, 0)


def assemble(source):
    """Turn assembly text into a list of 16-bit words, in two passes."""
    lines, labels = [], {}
    for line in source.splitlines():  # pass 1: find the labels
        line = line.split(";")[0].strip()  # everything after a ; is a comment
        if line.endswith(":"):
            labels[line[:-1]] = len(lines)  # a label marks the address of the next instruction
        elif line:
            lines.append(line)
    words = []
    for address, line in enumerate(lines):  # pass 2: write the words
        name, _, rest = line.partition(" ")
        args = [number(arg, labels) for arg in rest.split(",") if arg.strip()]
        fields = dict(zip(OPERANDS[name].split(), args))
        if name == "br":  # a branch hops from the instruction after it
            fields["imm"] -= address + 1
        words.append(encode(OPCODES[name], fn=ALU_FUNCTIONS.get(name, 0), **fields))
    return words
```
<!-- fmt:on -->

Try it on the countdown from Step 3:

```python
words = assemble("""
    li r1, 3          ; r1 = 3
again:
    addi r1, -1       ; take one away
    br ne, again      ; not zero yet? go round again
    halt
""")
print([f"{word:#06x}" for word in words])
print(f"{assemble('sub r3, r1, r2')[0]:#06x}")
```

```text
['0x2203', '0xe2ff', '0x83fe', '0xf000']
0x0651
```

Those are the four numbers you typed by hand in Step 3, and the
assembler worked out the hop of -2 itself. `sub` is the same opcode as
`add` with `fn` set to 1, which is the 1 at the end of `0x0651`.

## Step 5: Run Until It Stops

The last piece is a loop that keeps stepping until the program halts.
A program with a mistake in it could loop forever, so `run` also gives
up after `limit` steps. It hands back everything the program printed.

<!-- fmt:off -->
```python
    def run(self, limit=1000):
        """Step until the program halts (or gives up after `limit` steps), and return its output."""
        while not self.halted and self.steps < limit:
            self.step()
        return "".join(self.output)
```
<!-- fmt:on -->

Neither your CPU nor PyCPU has a multiply instruction, but you can
multiply by adding over and over: 6 times 7 is 6 + 6 + 6 + 6 + 6 + 6 + 6.
This program reads its two numbers from memory with `load`, adds, and
saves the answer with `store`:

```python
machine = Machine()
machine.memory[60] = 6
machine.memory[61] = 7
program = assemble("""
    li r4, 60         ; r4 holds the address of the first number
    load r1, [r4]     ; r1 = 6
    addi r4, 1
    load r2, [r4]     ; r2 = 7
again:
    add r3, r3, r1    ; add another 6 to the total in r3
    addi r2, -1       ; one fewer to go
    br ne, again
    addi r4, 1
    store r3, [r4]    ; put the answer in the word after the two numbers
    halt
""")
machine.load(program)
machine.run()
print("6 x 7 =", machine.memory[62], "after", machine.steps, "instructions")
```

```text
6 x 7 = 42 after 28 instructions
```

And here's a program that never stops, to show why `limit` is there:

```python
stuck = Machine()
stuck.load(assemble("forever:\n    jmp forever"))
stuck.run(limit=50)
print("halted:", stuck.halted, "after", stuck.steps, "steps")
```

```text
halted: False after 50 steps
```

## The Whole Program

Here's everything together, with a demo at the bottom. The demo counts
down from 5 and prints each digit through the output port. To print a
digit, the program adds 48 to it, because 48 is the character code for
`0`, 49 is `1`, and so on. And to get the port's address, 65535, into
`r2`, it takes 1 away from 0 and lets the number wrap round, just as you
saw in Step 2.

Save it as `tiny_cpu.py` and run `python tiny_cpu.py`:

<!-- fmt:off -->
<!-- tutorial:program:start -->
```python
WORD_MASK = 0xFFFF  # a word is 16 bits, so it holds 0 to 65535
OUTPUT_PORT = 0xFFFF  # storing a word at this address prints it as a character
OPCODES = {"add": 0, "sub": 0, "li": 2, "load": 4, "store": 5, "jmp": 6, "br": 8, "addi": 14,
           "halt": 15}
ALU_FUNCTIONS = {"add": 0, "sub": 1}
CONDITIONS = {"eq": 0, "ne": 1}
IMMEDIATE_BITS = {2: 8, 6: 12, 8: 9, 14: 8, 15: 8}  # opcode -> how many bits its number gets
SIGNED = {8, 14}  # the numbers for br and addi can be negative


def encode(opcode, rd=0, ra=0, rb=0, fn=0, imm=0):
    """Pack an instruction's fields into one 16-bit word."""
    bits = IMMEDIATE_BITS.get(opcode, 0)
    return (opcode << 12) | (rd << 9) | (ra << 6) | (rb << 3) | fn | (imm & ((1 << bits) - 1))


def decode(word):
    """Unpack a 16-bit word into its fields: (opcode, rd, ra, rb, fn, imm)."""
    opcode = word >> 12
    bits = IMMEDIATE_BITS.get(opcode, 0)
    imm = word & ((1 << bits) - 1)
    if opcode in SIGNED and imm >> (bits - 1):  # a top bit of 1 means a negative number
        imm -= 1 << bits
    return opcode, (word >> 9) & 7, (word >> 6) & 7, (word >> 3) & 7, word & 7, imm


class Machine:
    """A tiny 16-bit CPU: eight registers, a program counter, a zero flag and some memory."""

    def __init__(self, words=64, trace=False):
        self.registers = [0] * 8  # r0 to r7
        self.pc = 0  # the program counter: the address of the next instruction
        self.zero = False  # the zero flag: was the last answer 0?
        self.memory = [0] * words
        self.output = []
        self.halted = False
        self.steps = 0
        self.trace = trace

    def load(self, words):
        """Copy a program into memory, starting at address 0."""
        self.memory[: len(words)] = words

    def set_zero(self, answer):
        """Wrap an answer round to 16 bits, set the zero flag from it, and return it."""
        answer &= WORD_MASK
        self.zero = answer == 0
        return answer

    def step(self):
        """Fetch one instruction, decode it and execute it."""
        address = self.pc
        word = self.memory[address]  # fetch
        self.pc = (self.pc + 1) & WORD_MASK
        opcode, rd, ra, rb, fn, imm = decode(word)  # decode
        r = self.registers
        match opcode:  # execute
            case 0:  # add or sub
                r[rd] = self.set_zero(r[ra] + r[rb] if fn == 0 else r[ra] - r[rb])
            case 2:  # li
                r[rd] = imm
            case 4:  # load
                r[rd] = self.memory[r[ra]]
            case 5 if r[ra] == OUTPUT_PORT:  # store to the output port
                self.output.append(chr(r[rd]))
            case 5:  # store
                self.memory[r[ra]] = r[rd]
            case 6:  # jmp
                self.pc = imm
            case 8:  # br: hop if the condition holds
                if self.zero == (rd == CONDITIONS["eq"]):
                    self.pc = (self.pc + imm) & WORD_MASK
            case 14:  # addi
                r[rd] = self.set_zero(r[rd] + imm)
            case 15:  # halt
                self.halted = True
        self.steps += 1
        if self.trace:
            print(f"{address:2}  {word:#06x}  r1-r4 = {r[1:5]}  zero = {self.zero}")

    def run(self, limit=1000):
        """Step until the program halts (or gives up after `limit` steps), and return its output."""
        while not self.halted and self.steps < limit:
            self.step()
        return "".join(self.output)


OPERANDS = {"add": "rd ra rb", "sub": "rd ra rb", "li": "rd imm", "load": "rd ra", "store": "rd ra",
            "jmp": "imm", "br": "rd imm", "addi": "rd imm", "halt": "imm"}


def number(text, labels):
    """Turn one operand, such as 'r3', '[r2]', 'ne', '-1', '0x2A' or a label, into a number."""
    text = text.strip().strip("[]")
    if text in labels:
        return labels[text]
    if text in CONDITIONS:
        return CONDITIONS[text]
    if text.startswith("r"):
        return int(text[1:])
    return int(text, 0)


def assemble(source):
    """Turn assembly text into a list of 16-bit words, in two passes."""
    lines, labels = [], {}
    for line in source.splitlines():  # pass 1: find the labels
        line = line.split(";")[0].strip()  # everything after a ; is a comment
        if line.endswith(":"):
            labels[line[:-1]] = len(lines)  # a label marks the address of the next instruction
        elif line:
            lines.append(line)
    words = []
    for address, line in enumerate(lines):  # pass 2: write the words
        name, _, rest = line.partition(" ")
        args = [number(arg, labels) for arg in rest.split(",") if arg.strip()]
        fields = dict(zip(OPERANDS[name].split(), args))
        if name == "br":  # a branch hops from the instruction after it
            fields["imm"] -= address + 1
        words.append(encode(OPCODES[name], fn=ALU_FUNCTIONS.get(name, 0), **fields))
    return words


COUNTDOWN = """
    li r1, 5          ; count down from 5
    li r4, 48         ; 48 is the character code for '0'
    addi r2, -1       ; r2 starts at 0, and 0 - 1 wraps round to 0xFFFF, the output port
loop:
    add r3, r1, r4    ; turn the number into its digit, so 5 becomes '5'
    store r3, [r2]    ; print it
    addi r1, -1       ; take one away
    br eq, done       ; reached zero? then stop counting
    jmp loop
done:
    li r3, 33         ; 33 is the character code for '!'
    store r3, [r2]
    halt
"""

if __name__ == "__main__":
    program = assemble(COUNTDOWN)
    for address, word in enumerate(program):
        print(f"{address:2}  {word:#06x}")
    machine = Machine()
    machine.load(program)
    print("output:", machine.run())
    print("instructions run:", machine.steps)
```
<!-- tutorial:program:end -->
<!-- fmt:on -->

<!-- tutorial:output:start -->
```text
 0  0x2205
 1  0x2830
 2  0xe4ff
 3  0x0660
 4  0x5680
 5  0xe2ff
 6  0x8001
 7  0x6003
 8  0x2621
 9  0x5680
10  0xf000
output: 54321!
instructions run: 30
```
<!-- tutorial:output:end -->

The first lines are the machine code: eleven words, one per instruction.
Then the program runs and prints `54321!`. It took 30 instructions: three
to set up, five for each of the first four digits, four for the last
one (once `r1` reaches 0 the `br` hops straight to `done`, so there's no
`jmp`), and three to print the `!` and stop. PyCPU's own assembler turns
the same text into the same eleven words, and its machine prints the
same `54321!`.

## Make It Better

Your CPU works, but PyCPU goes a lot further. Here are some things to
try, with the PyCPU pages that show how it does them:

- Build it from gates. Your `step` uses Python's `+` and `match`. PyCPU
  builds every part from one kind of gate, NAND, starting at
  [Switches and NAND](concepts/switches-and-nand.md). The
  [Build It Yourself](build-it-yourself.md) page gives the order to build
  the parts in, from one gate up to the CPU.
- Add a clock. In PyCPU's gate-built CPU every instruction takes
  two clock beats, one to fetch and one to execute, with an instruction
  register to hold the word in between. See
  [Fetch, Decode, Execute](concepts/fetch-decode-execute.md).
- Add the other opcodes. PyCPU has 16, including `cmp` to compare two
  registers without changing them and `lhi` to fill the top half of a
  register. Its ALU can also do `and`, `or`, `xor` and shifts, and it has
  four flags where you have one, so it can branch on "less than" and
  "greater than" too. See [Machine Code](concepts/machine-code.md) and
  the [instruction set](reference/instruction-set.md).
- Give the assembler friendlier extras: `set` to put any 16-bit number or
  label in a register, `.word` and `.string` to put data in memory, and an
  error message that names the line when you make a mistake. See
  [Assembly Language](concepts/assembly-language.md).
- Add a stack, with `push` and `pop`, then `call` and `ret` so a program
  can have functions. See [The Stack](concepts/the-stack.md) and
  [Calling and Returning](concepts/calling-and-returning.md).
- Print numbers bigger than 9, by dividing by ten again and again to get
  each digit. See [Printing a Number](concepts/printing-a-number.md), and
  [Multiply and Divide](concepts/multiply-and-divide.md) for a much
  quicker way to multiply than adding over and over.
- Stop safely when things go wrong. Ask your CPU to read address 100 and
  Python crashes with an `IndexError`. PyCPU halts with a fault code
  instead. See
  [What Happens When Things Go Wrong](concepts/what-happens-when-things-go-wrong.md).
- Run a real programming language on it. PyCPU translates programs
  written in Pebble into its own machine code. It handles part of Pebble
  so far: whole numbers, variables, `if`, `while`, `for` over a range,
  functions and `print`. See
  [From Pebble to Machine Code](concepts/from-pebble-to-machine-code.md).

Or install PyCPU and watch its machine run in the Cockpit:
`uvx --from fromscratch-pycpu pycpu`.

<!-- series:next-tutorial:start -->
## What's Next

Want to go deeper? The [PyCPU docs](index.md) explain every idea from this tutorial in more detail and show what the full project can do.

Next tutorial: [PyStack](https://robcox2910.github.io/pystack/tutorial/): you'll build a tiny stack where plugins add functions to a little language and each saves its data in its own folder.

Or pick any other tutorial from the [Build It Yourself](https://robcox2910.github.io/tutorials/) page. Each one stands on its own, so you can start wherever you like.
<!-- series:next-tutorial:end -->
