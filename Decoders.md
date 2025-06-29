## loghub.decoders.Csv
## loghub.decoders.JournaldExport
## loghub.decoders.Json
## loghub.decoders.Msgpack
## loghub.decoders.Netflow

A decoder that take a Netflow/IPFIX paquet. Only versions 5,9 and 10 (IPFIX) are supported.

It will extract all the separate flow data as individual events. Event that were received as a single packet are
correlated using a unique `msgUUID` meta attribute.

## loghub.decoders.Properties
## loghub.decoders.SerializedObject
## loghub.decoders.Sflow

A decoder that take an sFlow packet and extract it’s content. It’s provided by the module `loghub-sflow`

It will extract all the separate samples as individual events. Event that were received as a single packet are 
correlated using a unique `msgUUID` meta attribute.

attributes:
 * `xdrPaths`, a list of xdr files that loosely follows the [RFC 4506, XDR: External Data Representation Standard](https://datatracker.ietf.org/doc/html/rfc4506),
   that allows decoding of custom sFlow data. 

## loghub.decoders.StringCodec

## loghub.decoders.XmlDom

A decoder that take an XML document and will parse it to generate a DOM object.

attributes:
 * `nameSpaceAware` set to `true` to keep the name space during the parsing.

## loghub.decoders.XmlXslt

A decoder that take an XML document and will transform it using a given XSLT. The default, found in the class path using
the name `xml2json.xsl`, is taken from [Convert XML to JSON using XSLT](https://www.bjelic.net/2012/08/01/coding/convert-xml-to-json-using-xslt/)

attributes:
 * `xslt` the path or the URL to an XSLT document that will be used to transform the XML 
 * `nameSpaceAware` does the parsing keeps the name space
