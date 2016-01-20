# Processors

Processors are the main worker of loghub. They takes events and transform them.

Many of them act on a given fields. For those kind of field processors, there is a few shortcuts that allow easier management.

The first use case is simply the declaration:

    | loghub.processors.Someone {
        field: "message",
        ...
    }

But also, many fields can be given using an array. It this case, glob are used. For more details, see [Pattern Matching Notation](http://pubs.opengroup.org/onlinepubs/009695399/utilities/xcu_chap02.html#tag_02_13_01).

For example:

    | loghub.processors.Someone {
        fields: ["message", "sub*"],
        ...
    }

This transformer will work on the field `message`, `subMessage`, but not `other`.

Events can be structured and contains map of key. It's not always convenient to repeat or define the full path. So a processor can use a path prefix. All the other fields will be relatives to this path and path component are separated using a dot. If a field name starts with a `.`, it refers to the root.

For example:

    | loghub.processors.Someone {
        path: "query",
        fields: [".message", "param"],
        ...
    }

This processor will works on the fields `message` and `query.param`.

The result will be stored in the same field by default. It someone want a copy instead it can use the bean destination. A pattern can be used that will be have access to the `field` variable.

## Special bean.

Some special processor parameters (called bean) are used, they are common to all processor.

The bean `if` can be used to control execution of a processor. It's a groovy expression. If it return false, this processor step will not be executed.

