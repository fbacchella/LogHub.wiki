# Tunning the JVM

* `-XX:+UseStringDeduplication`, useful for Grok, other objects (events) might not live long enough to be usefull. Check with `-XX:+PrintStringDeduplicationStatistics`, needs `-XX:+UseG1GC` and gc logging.
* `-XX:+UseTransparentHugePages`, see [JVM Anatomy Park #2: Transparent Huge Pages](https://shipilev.net/jvm-anatomy-park/2-transparent-huge-pages/)
* `-XX:+PrintStringTableStatistics` to ensure that String.intern is not creating collisions.
* `-Xloggc:.../gc.log -XX:+PrintGCDetails -XX:+PrintGCTimeStamps -XX:+PrintGCDateStamps`, for gc debugging. And then inspects with [Universal GC Log Analyzer](http://gceasy.io/how-to-analyze-garbage-collection-log.jsp).
* `-XX:AutoBoxCacheMax=20000`, sets java.lang.Integer.IntegerCache.high, that may help the parsing of many String to integer, and is used by snmpcodec.
* `-XX:+AggressiveOpts`: check usefulness with `java -XX:+PrintFlagsFinal -XX:±AggressiveOpts`

On openjdk, version "1.8.0_151":

|   | -AggressiveOpts  | +AggressiveOpts  |
|---|---|---|
| AutoBoxCacheMax | 128  | 20000  | 
| BiasedLockingStartupDelay  | 4000  | 500  | 

# Tuning the system

Each event is processed in a single thread, and usually few IO are necessary, so memory locality is more important that disk caching. On Linux, `vm.zone_reclaim_mode` should be set to 2
