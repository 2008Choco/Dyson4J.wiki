Dyson4J is a Java library intended to assist in connecting to [Dyson fans](https://www.dyson.com/air-treatment) via its local MQTT network protocol. A lot of Dyson4J is centered around an async-friendly API so that method calls do not block the primary thread, but without overdoing it with overly complex concepts. In order to use this library, you must own and be connected to the same network as one of the supported Dyson fans. The following fans are (currently) supported:

- [Dyson Pure Cool Link](https://www.dyson.com/air-treatment/air-purifiers/pure-cool-link)
- [Dyson Pure Hot+Cool Link](https://www.dyson.com/air-treatment/air-purifier-heaters)
- [Dyson Pure Cool Humidifier](https://www.dyson.com/air-treatment/air-purifier-humidifiers)

Support for more fans may come in the future (and if you have one of these fans and are able to test its functionality, please create a [pull request](https://github.com/2008Choco/Dyson4J/pulls)).

Use of this library is granted free of charge under the [MIT License](https://opensource.org/licenses/mit-license.php).

## Standard Disclaimer
_Dyson4J is not in any way associated with nor endorsed by Dyson™️ Ltd. or any subsidiary entities. This project is maintained separately by the community and does not bare any responsibility for damage caused to Dyson™️ devices._