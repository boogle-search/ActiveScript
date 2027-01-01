<img width="747" height="172" alt="flamingtext_com-15228861308" src="https://github.com/user-attachments/assets/0ad0ed8b-189d-4198-a2d7-35c72bdc73b1" />

ActiveScript

ActiveScript is a case-insensitive, BASIC-inspired scripting language written in Python using .act source files. It is built on top of myopl-plus-plus and py-myopl-code.

Features

• Case-insensitive syntax: Keywords and built-in functions work in lowercase, uppercase, or mixed case (print, PRINT, def, DEF).
• Standard programming constructs: Variables, constants (CONST), lists, dictionaries, structs, IF/ELIF/ELSE, FOR/WHILE loops, SWITCH/CASE, and TRY/CATCH.
• Built-in utilities: File I/O (OPEN, READ, WRITE, CLOSE), WAIT, IMPORT, and the modulo (%) operator.
• Python interoperability (PY): Execute inline Python code or load external Python libraries at runtime using PY("...").

Usage

1. Make sure Python 3 is installed.
2. Run the interactive shell:bash
python shell.py

3. Run an .act file inside the shell:text
RUN("example.act")

Or import a script:text
IMPORT "example.act"



# Using inline Python via PY
py("import random; print('Random roll:', random.randint(1, 20))")
Use code with caution.

Credits & License

ActiveScript is derived from myopl-plus-plus by angelcaru, which is based on py-myopl-code by David Callanan. Please retain credit to ActiveScript and upstream authors when redistributing or modifying this project.
