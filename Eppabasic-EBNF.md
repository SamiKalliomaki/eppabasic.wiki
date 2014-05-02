```
digit        = (* All digits *)
alphabetic character = (* All letters *)
identifier   = alphabetic character, {alphabetic character | digit}

expression   = 

if statement = "if ", expression, " then", newline,
                   block, newline,
                {"elseif ", expression, " then", newline,
                   block, newline],
                ["else", newline,
                   block, newline]
                "end if"

for statement = "for ", identifier, " = ", expression, " TO ", expression, [" STEP ", expression], newline,
                  block, newline
                "next ", identifier

do statement  = do, newline,
                  block, newline,
                ("loop" | "until ", expression | "while ", expression)

statement     = if statement | for statement | do statement


```