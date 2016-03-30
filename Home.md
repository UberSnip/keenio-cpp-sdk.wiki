## Getting Started

> _Please take a look at [KEENIO_CLIENT](https://github.com/UberSnip/keenio-cpp-sdk/wiki/class::KEENIO_CLIENT) and [KEENIO_HTTP](https://github.com/UberSnip/keenio-cpp-sdk/wiki/class::KEENIO_HTTP) classes_

#### How does this SDK communicate with KeenIO?

In a nutshell:

> We connect to KeenIO over WinSock

> Headers, Map, and URL info are converted to a request URL.

>> Headers are delimited by `\r\n`

>> Params are added to url via `&param=param_value`

> Data is sent/received to/from KeenIO.

---

##### First things first! Let's setup our keys.

Located in class `KEENIO_CLIENT`, you have three variables

	string masterKey;

	string writeKey;

	string readKey;

Keys should be set respectively .

