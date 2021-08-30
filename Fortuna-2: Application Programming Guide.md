# Application Development for FortunaOS

- Applications should start at `0x300`.
- This is the memory map for FortunaOS:

![Memory map](https://raw.githubusercontent.com/andrenho/fortuna/master/fortuna-2/photos/memorymap.png)

- System calls can be called by a `call` request. This is the list of systems calls:

Address | System call | Description | Inputs | Outputs
--------|-------------|-------------|--------|---------
`0x200` | **exit**    | Close program and returns to OS | A - return code (`0` for success) | None
