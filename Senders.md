## loghub.senders.ElasticSearch

 * timeout
 * workers
 * batchSize
 * flushInterval
 * destinations
 * indexX
 * indexformat
 * type, the name of the field that provides the `_type`
 * typeX, an expression for the `_type` value
 * templatePath
 * templateName
 * withTemplate, `false` disable any template handling from LogHub.
 * login
 * password
 * typeHandling, can take the values USING, MIGRATING, DEPRECATED
    * USING means the old `_type` field is still used.
    * MIGRATING means the old `_type` is still used, but the parameter `include_type_name=true` is added when needed.
    * DEPRECATED means that no `_type` is used, in template handling or bulk send. So both `type` and `typeX` settings will be ignored.

It neither `type` or `typeX` is defined, the type of document default to `_doc`, unless of course if `typeHandling` is defined to `DEPRECATED`, in which case it's ignored.

## loghub.senders.File

## loghub.senders.Nsca

## loghub.senders.Stdout

## loghub.senders.Udp

## loghub.senders.ZMQ

