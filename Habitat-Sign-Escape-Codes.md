#Habitat Sign Escape Codes

These are the character escape codes that you may use in an ASCII byte array to represent non-printing characters and Habitat sign formatting symbols:

| Character | Description | ASCII code (decimal) |
|-----------|-------------|----------------------|
| \n | newline |
| \t | horizontal tab | 9 (Untested - may be incorrect) |
| \b | backspace | 8 (Untested - may be incorrect) |
| \r | carriage return | 13 (Untested - may be incorrect) |
| \f | form feed | 12 (Untested - may be incorrect) |
| \e | escape | 27 (Untested - may be incorrect) |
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
| \R | sign carriage return | 134 (Untested - may be incorrect) |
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

As an example, lets say your original text is represented as this in your griddle file where you'll encounter these escape characters:
`text: "\hOrder\h of the \hHoly\h \hWalnut           "`

Using the table above, we know "\h" is represented in ASCII as 133 so you simply replace each instance of "\h" with that like so:
`text: "133Order133 of the 133Holy133 133Walnut           "`

Or in an actual ASCII byte array it'll look like so:
`			"ascii": [
			133,
            79,
			114,
			100,
			101,
			114,
			133,
			32,
			111,
			102,
			32,
			116,
			104,
			101,
			32,
			133,
			72,
			111,
			108,
			121,
			133,
			32,
			133,
			87,
			97,
			108,
			110,
			117,
			116
			]`

[ASCII to Hex](http://www.asciitohex.com/) - A useful website for converting your plaintext into ASCII (decimal)