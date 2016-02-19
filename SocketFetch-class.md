# SocketFetch

## Contents
   - [Description](#description)
   - [Usage example](#usage-example)
   - [Relevant properties](#relevant-properties)
   - [Processing socket message](#processing-socket-message)

## Description
A SocketFetch class is similar to fetch API but it uses chrome.socket as a transport.

The class is making use of [https://github.com/medialize/URI.js](https://github.com/medialize/URI.js).

## Usage example

```javascript
let request = SocketFetch('http://domain.com').fetch().then((response) => {
   if (response.ok) {
     return response.json();
   }
});
```

## Relevant properties

### readyState
A boolean property state represents the socket read status.
It can be either:
* **STATUS** (0) - expecting the message is contain a status line
* **HEADERS** (1) - expecting the message is containing headers part of the message (headers are optional)
* **BODY** (2) - expecting to read a message body
* **DONE** (3) - message has been fully read. This status can be set by `readSocketError` function when server closes the connection.

### status
A integer representing status code of the response.

### statusMessage
An optional string representing response status message

### headers
A read headers string. It may be incomplete if [readyState](#readyState) equals HEADERS or STATUS.

### body
A read response body. It may be incomplete if [readyState](#readyState) does not equals DONE.

### contentType
As a shortcut for finding content-type header in a headers list. It can be either a getter function that is looking for a Content-Type header or a value set after headers are parsed.

### contentLength
As a shortcut for finding Content-Length header in a headers list. It can be either a getter function that is looking for a Content-Length header or a value set after headers are parsed.

### chunked
A flag determining that the response is chunked Transfer-Encoding.
When Transfer-Encoding header is set to "chunked" then the response will be split in chunks. Every chunk starts with hex number of length in chunk followed by new line character (\r\n or CR or 13|10).
Because message received by the socket most probably will have different buffer the `readSocketData()` function may contain more than one part of chunk or incomplete part of chunk. That's why the [chunkSize](#chunkSize).

### chunkSize
Set only if [chunked](#chunked) is true and chunk size has been read. It is a number of bytes left to read until end of the chunk. While parser is consuming next bytes this number will decrease.

### onResponseRead() function
A function that should be called when the message has been entirely read and can produce the result to the user.

## Processing socket message
When message from the socket is received the implementation runs following steps

1. If [readyState](#readyState) equals DONE exit.
2. If [readyState](#readyState) equals STATUS consume first line (until new line character) and then:
    - parse read data with status parse function
    - set [status](#status) to parsed status code
    - if parsed status message is not empty
      - set [statusMessage](#statusMessage) to parsed status message
    - set [readyState](#readyState) to HEADERS
    - Continue to point 3
3. If [readyState](#readyState) equals HEADERS follow this steps:
    - set temporary array `data`
    - read data and copy byte by byte to the `data` array until:
      - CRCR detected (or 13|10|13|10 sequence in Uint8Array) then follow this steps
        - convert data to string
        - fill [headers](#headers) with converted data
        - use headers parse function to parse headers data
        - if Content-Type header is available set [contentType](#contentType) to the value
        - if Content-Length header is available set [contentLength](#contentLength) to the value
        - if Transfer-Encoding header is available and equals `chunked` set [chunked](#chunked) to true
        - set [readyState](#readyState) to BODY
        - consume CRCR characters and continue to step 4
      - End of stream detected
        - convert data to string
        - concatenate [headers](#headers) with converted data
        - exit
4. If [readyState](#readyState) equals BODY
    - if [chunked](#chunked) is true and [chunkSize](#chunkSize) is `undefined` or equal 0
      - read line and parse contents as a hex number
      - set result to [chunkSize](#chunkSize)
      - if [chunkSize](#chunkSize) equals 0 call `onResponseRead()` function, set [readyState](#readyState) to DONE and exit.
      - otherwise continue to the next point
    - if [chunked](#chunked) is true and [chunkSize](#chunkSize) is grater than 0 follow this steps:
      - if has no more data to read concatenate read temp data with body array and exit
      - otherwise complete this steps
        - Read next byte and copy it to the temp array
        - Decrement [chunkSize](#chunkSize) by one
        - repeat steps from point 4
    - if chunked is false copy remaining data to the [body](#body) array and:
      - if last characters was CRCR (two new line characters) call `onResponseRead()` function and set [readyState](#readyState) to DONE
      - exit
5. Otherwise throw InvalidState exception and exit.

There is a flowchart for reading data from socket:
![Reading data from socket flowchart](ReadSocketData-Body.png "Reading data from socket flowchart")
