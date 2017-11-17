* -XX:+UseStringDeduplication, useful for Grok, other objects (events) might not live long enough to be usefull. Check with -XX:+PrintStringDeduplicationStatistics, needs -XX:+UseG1GC.
* -XX:+UseTransparentHugePages
* -XX:+PrintStringTableStatistics to ensure that String.intern is not creating collisions.
* -Xloggc:.../gc.log -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:+PrintGCDateStamps, for gc debuging.
* -XX:AutoBoxCacheMax=1000, sets java.lang.Integer.IntegerCache.high, that may help the parsing of many String to integer, and is use by snmpcodec.
* -XX:AggressiveOpts: (java -XX:+PrintFlagsFinal -XX:±AggressiveOpts)

|   | -AggressiveOpts  | +AggressiveOpts  |
|---|---|---|
| AutoBoxCacheMax | 128  | 20000  | 
| BiasedLockingStartupDelay  | 4000  | 500  | 
