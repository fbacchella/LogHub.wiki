## loghub.decoders.Csv
## loghub.decoders.JournaldExport
## loghub.decoders.Json
## loghub.decoders.Msgpack
## loghub.decoders.Properties
## loghub.decoders.SerializedObject
## loghub.decoders.StringCodec

## loghub.decoders.XmlDom

A decoder that take an XML document and will parse it to generate a DOM object.

attributes:
* `nameSpaceAware` does the parsing keeps the name space

## loghub.decoders.XmlXslt

A decoder that take an XML document and will transform it using a given XSLT. The default, found in the class path using
the name `xml2json.xsl`, is take from [Convert XML to JSON using XSLT](https://www.bjelic.net/2012/08/01/coding/convert-xml-to-json-using-xslt/)

attributes:
 * `xslt` the path or the URL to an XSLT document that will be used to transform the XML 
 * `nameSpaceAware` does the parsing keeps the name space
