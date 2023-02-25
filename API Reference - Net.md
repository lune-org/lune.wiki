<!-- @generated with lune-cli -->

# Net

Networking

---

## Functions

### decode

***WARNING:** Unstable API*

*This API is unstable and may change or be removed in the next major version of Lune.*

Decodes the given string using the given format into a lua value.

### encode

***WARNING:** Unstable API*

*This API is unstable and may change or be removed in the next major version of Lune.*

Encodes the given value using the given format.

### jsonDecode

Decodes the given JSON string into a lua value.

### jsonEncode

Encodes the given value as JSON.

### request

Sends an HTTP request using the given url and / or parameters, and returns a dictionary that describes the response received.

Only throws an error if a miscellaneous network or I/O error occurs, never for unsuccessful status codes.

### serve

Creates an HTTP server that listens on the given `port`.

This will ***not*** block and will keep listening for requests on the given `port`
until the `stop` function on the returned `NetServeHandle` has been called.

### socket

Connects to a web socket at the given URL.

Throws an error if the server at the given URL does not support
web sockets, or if a miscellaneous network or I/O error occurs.
