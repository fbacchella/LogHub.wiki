Loghub uses extended pattern. They use the same format than standard printf pattern, but used in a slightly different way.

A pattern is usually writter in the format ${variable%format:locale}. `variable` is a variable. Depending on the use case, it can by a field in an event or any other variable, it should be detailed in the documentation. `format` is an printf format, it not given, it default to %s and will apply the .toString() to any object given ; the date format (%t or %T) can take a time zone in a pair of <...>. An optional locale can also be given, and apply to every locale dependant variation of the result.

Some example formatting :

    ${var%t<Europe/Paris>H}
    ${var%s:fr}

It can also format list of arguments, then `variable` will be a position in the list:

    ${#1%s}

If the field indicator (being a variable or a index) is missing or is the symbol '`.`', it formats the whole arguments, what ever it's type is:

    ${.%s}
    ${%s}

They are compiled, so they are much faster than usual printf formatting and can be used in tight loop very efficiently.

The implementation don't use other components of LogHub so it can be used alone. It can be find at https://github.com/fbacchella/LogHub/blob/master/src/main/java/loghub/VarFormatter.java.