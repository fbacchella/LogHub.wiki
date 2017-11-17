* -XX:+UseStringDeduplication, useful for Grok, other event might not live long enough to be usefull. Check with -XX:+PrintStringDeduplicationStatistics, needs -XX:+UseG1GC.
* -XX:+UseTransparentHugePages
* -XX:+PrintStringTableStatistics to ensure that String.intern is not creating collisions.
* -Xloggc:.../gc.log -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:+PrintGCDateStamps, for gc debuging.
* java.lang.Integer.IntegerCache.high may help the parsing of many String to integer, and is use by snmpcodec.