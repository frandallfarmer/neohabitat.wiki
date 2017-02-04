#Habitat Sign Escape Codes

These are the character escape codes that you may use in an ascii byte array to represent non-printing characters and Habitat sign formatting symbols:

| character | description | ASCII code (decimal) |
|-----------|-------------|----------------------|
| \n | newline |
| \t | horizontal tab |
| \b | backspace |
| \r | carriage return |
| \f | form feed |
| \e | escape |
| \\\ | backslash |
| \' | apostrophe |
| \" | quote |
| \ | (backslash-space) half space |
| \# | double space |
| \+ | increment text width |
| \- | decrement text width |
| \( | increment text height | 131 |
| \) | decrement text height |
| \h | half size characters | 133 |
| \R | sign carriage return |
| \d | move half character space down |
| \i | shift to inverse video |
| \> | cursor right |
| \< | cursor left |
| \^ | cursor up |
| \v | cursor down |
| \^\fIc\fR ** The original formatting needs stripping** | CONTROL-\fIc\fR (where \fIc\fR is any character) |
| \\fIddd\fR ** The original formatting needs stripping** | arbitrary byte (where \fIddd\fR is one, two or three octal digits) |
| \x\fIhh\fR ** The original formatting needs stripping** | arbitrary byte (where \fIhh\fR is one or two hexadecimal digits) |