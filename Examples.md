# Processing syslog

```
input {
     loghub.receivers.Udp { port: 514, decoder: loghub.decoders.StringCodec}
} | $syslog

pipeline[syslog] {
      [type] = "syslog"
    | loghub.processors.Grok {
        pattern: "%{SYSLOG_LINE}",
        field: "message",
    }
    | loghub.processors.SyslogPriority {
        field: "syslog_pri",
    }
    | loghub.processors.DateParser {
        field: "timestamp",
        destination: "@timestamp",
        timezone: "CET",
        success: [timestamp]-
    }
    | loghub.processors.DateParser {
        fields: ["nexustimestamp", "utctimestamp"],
        patterns: ["MMM dd HH:mm:ss", "MMM dd yyyy HH:mm:ss"],
        destination: "@timestamp",
        timezone: "UTC",
        success: ( [nexustimestamp]- | [utctimestamp]- )
    }
    | loghub.processors.DateParser {
        field: "timestamp8601",
        patterns: ["ISO_INSTANT", "yyyy-MM-dd'T'HH:m:ss.SSSSSSXXX"],
        destination: "@timestamp",
        success: [timestamp8601]-
    }
    | (java.lang.Integer) [syslog5424_ver]
    # a set of subpipeline that can process further message according to the program
    | [program] == "centreon-engine" ? $nagios
    | [program] == "proftpd" ? $proftpd
    | [program] == "sendmail" ? $sendmail
    | [program] == "imap" || [program] == "imaps" ? $imap
} | $main
```

# Processing  sendmail's syslog

Sendmail generate many lines of line for each message like:

    Jan 26 16:25:01 mailer sendmail[12097]: v0QFP1F2012097: from=<nagios@monitoring.example.com>, size=991, class=0, nrcpts=1, msgid=<201701261525.v0QFP1Oa038905@monitoring.example.com>, proto=ESMTP, daemon=MTA, relay=monitoring.example.com [10.0.0.1]
    Jan 26 16:25:01 mailer sendmail[12099]: v0QFP1F2012097: to=<equipe@exalead.com>, delay=00:00:00, xdelay=00:00:00, mailer=esmtp, pri=120991, relay= mailhostext.example.com. [10.0.0.2], dsn=2.0.0, stat=Sent (<201701261525.v0QFP1Oa038905@monitoring.example.com> [InternalId=179728146] Queued mail for delivery)
 
So following a mail can be hard. Loghub can identify correlated events using an index and merge them. An example configuration for that would be

    pipeline[syslog] {
    ...
        | [program] == "sendmail" ? $sendmail
    ...
    }
    pipeline[sendmail] {
        loghub.processors.Grok {
            pattern: "^(?:(?<sendmailmsgid>[0-9A-Za-z]+): )?%{GREEDYDATA:message}",
            field: "message",
        }
        | loghub.processors.Grok {
            pattern: " ?Milter add: header: %{GREEDYDATA:milterheader}",
            field: "message",
            success: { [message]- }
        }
        | loghub.processors.VarExtractor { 
            parser: "(?<name>\\p{Alnum}+)=(?<value>.+?)(?:(?:, )|$)",
            path: "sendmailvars",
            field: ".message",
        }
        | merge {
            index: "${sendmailmsgid%s}",
            seeds: {
                "sendmailvars": {},
                 "message": [],
                 "milterheader": [],
                 "pid": [],
            },
            forward: false,
            timeout: 10,
            default: '<',
            inPipeline: "main"
        }
    }

The field `index` define how to identify correlated index. It a string formatted using [Extended pattern](https://github.com/fbacchella/LogHub/wiki/Extended-pattern). The field `timeout` define the windows of time for merging events, in seconds. The field `forward` define if events that matches the index are also forwarded. The pipeline `inPipeline` define to what pipeline the new merged event will be send. The fields `seeds` and `default` defines how fields are merged ; `seeds` contains a set of attribute for the event and define how each of them will be merged and `default` defines the merge comportement for not given attributes.

The examples lines will generate the following event:

    {
        "date": "2017-01-26 16:25:01",
        "@timestamp": "2017-01-26T16:25:01.361+0100",
        "sendmailmsgid": "v0QFP1F2012097",
        "host": "mail400",
        "pid": "12097",
        "program": "sendmail",
        "logsource": "mailer",
        "syslog_pri": {
            "severity": "informational",
            "facility": "mail"
        },
        "sendmailvars": {
            "stat": "Sent (<201701261525.v0QFP1Oa038905@monitoring.example.com> [InternalId=179728146] Queued mail for delivery)",
            "pri": "120991",
            "relay": [
                "monitoring.example.com [10.0.0.1]",
                "mailhostext.example.com. [10.0.0.2]"
            ],
            "msgid": "<201701261525.v0QFP1Oa038905@monitoring.example.com>",
            "mailer": "esmtp",
            "daemon": "MTA",
            "delay": "00:00:00",
            "size": "991",
            "proto": "ESMTP",
            "from": "<nagios@monitoring.example.com>",
            "nrcpts": "1",
            "to": "<equipe@exalead.com>",
            "class": "0",
            "xdelay": "00:00:00",
            "dsn": "2.0.0"
        }
    }

# Processing Apache logs

This pattern uses a binary logger for apache, [mod_log_net](https://github.com/fbacchella/mod_log_net) than encode request informations in a msgpack’ed UDP message.

It can be configured with
```
<IfModule !log_net_module>
  LoadModule log_net_module   /usr/lib64/httpd/modules/mod_log_net.so
</IfModule>

#SetEnvIf needed, setenv is evaluated too late
SetEnvIf Request_URI . instance=webfront

LognetHost loghost
LognetPort 1516
LognetEntries virtual_host remote_address request_duration_microseconds bytes_sent request_query request_method
LognetEntry header_in Host name=host_header
LognetEntry header_in User-agent name=user-agent
LognetEntry header_in Referer name=referrer
LognetEntry hostname name=servername
LognetEntry env instance name=instance
LognetEntry status request=final
LognetEntry request_uri request=original
```

And to use log messages, the loghub configuration is: 
 
```
geoip2data: "/var/lib/loghub/GeoIP2-Country.mmdb"

input {
    loghub.receivers.Udp {
        port: 1516, 
        decoder: loghub.decoders.Msgpack,
    }
} | $http

pipeline[http] {
    [type] = "http"
    | loghub.processors.Geoip2 {
        types: ["country","city", "location"],
        field: "remote_address",
        destination: "location",
    }
    | loghub.processors.VarExtractor { 
        parser: "(?<name>\\p{Alnum}+)=(?<value>[^&]+)&?",
        path: "query",
        field: ".request_query",
    }
    | loghub.processors.DecodeUrl { 
        path: "query",
        fields: [ "*" ],
    }
    | loghub.processors.UserAgent { 
        field: "user-agent",
        destination: "user-agent-content",
    }
} | $main
```

It will ouput events likes:

```
{
    "date": "2016-08-12 21:16:09",
    "instance": "webfront",
    "query": {
      "q1": "someargs",
      "q2": "another"
    },
    "remote_address": "8.8.8.8",
    "request_method": "GET",
    "request_duration_microseconds": 2068691,
    "bytes_sent": 11884,
    "request_uri": "/process/",
    "host_header": "www.loghub.com",
    "referrer": "https://github.com/fbacchella/LogHub",
    "@timestamp": "2016-08-12T21:16:09.677+0200",
    "host": "sourcehost",
    "servername": "sourcehost",
    "location": {
      "continent": "Europe",
      "country": {
        "name": "Greece",
        "code": "GR"
      }
    },
    "virtual_host": "www.loghub.com",
    "user-agent": "Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0"
    "user-agent-content": {
      "os": {
        "family": "Windows 8.1"
      },
      "device": "Other",
      "userAgent": {
        "family": "Firefox",
        "major": "39",
        "minor": "0"
      }
    },
    "status": 200
  },
```

From the request
```
[2016-08-12 21:16:09] 8.8.8.8 "www.loghub.com" "GET /process/?q1=someargs&q2=another HTTP/1.1" 2068691 200 - 11884 "https://github.com/fbacchella/LogHub" "Mozilla/5.0 (Windows NT 6.3; WOW64; rv:39.0) Gecko/20100101 Firefox/39.0"
```