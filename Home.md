# The PERSEUS-ipedia

We can use this as a public space for tracking implementation notes that are too specific for the README.

## Designing Alert Rules

## Using 3rd Party Tools

### Indexers

#### Splunk

- [Download]()
- [[Setup notes|splunk_setup]]

#### Elastic/Logstash/Kibana

- [Download]()
- [[Setup notes|elk_setup]]

### Patient Vitals Monitors

PERSEUS was designed to be used with patient vital sign monitoring systems, but can be used for other purposes as well.

#### CWRU Philips Decoder

- [Download]()
- [[Setup notes|crwu_setup]]

#### NeuroLogic Philips Decoder

PERSEUS Listener is a fork of this.  The original version can also be modified to work as an input to PERSEUS.

- [Download]()
- [[Setup notes|neurologic_setup]]

### Messaging Bridges

PERSEUS Dispatch can work with a number of different messaging bridges.

#### Email SMS

#### Twilio SMS

#### Slack Messaging


## Hardware and System Config

PERSEUS Listener and Dispatch are pure Python 2.7 and can run on Windows, OS X, and Linux.

Listener hardware can be as low-end as a Raspberry Pi.



[[Link to home|home]]