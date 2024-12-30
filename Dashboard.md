# Dashboard

LogHub provides a simple dashboard. The home page provides a few simple metrics that shows the current traffic. It’s
activated when the property `http.port` is set.

## Jolokia

If the jar `loghub-jolokia.jar` from the module loghub-jolokia is installed and the property `http.withJolokia` is set to
`true`, LogHub will export internal JMX metrics using [Jolokia](https://jolokia.org/). The usual Jolokia URL are mapped under `jolokia`.

It’s configured with the following properties.

 * `http.withJolokia`
 * `http.jolokiaPolicyLocation`

