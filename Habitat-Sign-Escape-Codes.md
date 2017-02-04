#Habitat Sign Escape Codes

These are the character escape codes that you may use in an ascii byte array to represent non-printing characters and Habitat sign formatting symbols:

| Character | Description | ASCII code (decimal) |
|-----------|-------------|----------------------|
| \n | newline |
| \t | horizontal tab |
| \b | backspace |
| \r | carriage return | 134 |
| \f | form feed |
| \e | escape |
| \\\ | backslash |
| \' | apostrophe |
| \" | quote |
| \ | (backslash-space) half space | 128 |
| \\# | double space | 143 |
| \\+ | increment text width | 129 |
| \\- | decrement text width | 130 |
| \\( | increment text height | 131 |
| \\) | decrement text height | 132 |
| \h | half size characters | 133 |
| \R | sign carriage return |
| \d | move half character space down | 139 |
| \i | shift to inverse video | 140 |
| \\> | cursor right | 135 |
| \\< | cursor left | 136 |
| \\^ | cursor up | 137 |
| \v | cursor down | 138 |
| \fC\\^\fIc\fR | CONTROL-\fIc\fR (where \fIc\fR is any character) |
| \fC\\\fIddd\fR | arbitrary byte (where \fIddd\fR is one, two or three octal digits) |
| \fC\\x\fIhh\fR | arbitrary byte (where \fIhh\fR is one or two hexadecimal digits) |

**The original formatting needs stripping from the last three entries in the table.**