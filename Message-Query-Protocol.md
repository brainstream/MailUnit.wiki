[Introducing](#introducing)<br>
[The get query](#the-get-query)<br>
[The drop query](#the-drop-query)<br>
[The quite query](#the-quite-query)<br>
[Error codes](#error-codes)<br>

***

###Introducing

Message Query Protocol (or MQP) allows to query received by SMTP server messages using simple query language.

After you have connected to the MQP server you can send three kinds of request:
* `get <conditions>;`
* `drop <conditions>;`
* `quite;`

**Important**: connection will not be closed until you send the `quite` message!

Every request must be terminated with `;`.<br>
The `<conditions>` is an optional sequence of the several conditions which can be joined using `or` or `and` operators. Also conditions can be grouped using parentheses. Conditions are useful to filter a working message set by following fields:

|  Field name   | Allowed operators            |  Example                                      |
|---------------|------------------------------|-----------------------------------------------|
| `from`        | `=`  `<>`                    | `get from = 'jake@example.com';`              |
| `to`          | `=`  `<>`                    | `get to <> 'jake@example.com';`<br>           |
| `cc`          | `=`  `<>`                    | `get cc = 'jake@example.com';`<br>            |
| `bcc`         | `=`  `<>`                    | `get bcc <> 'jake@example.com';`<br>          |
| `subject`     | `=`  `<>`                    | `get subject = 'The subject text';`           |
| `time`        | `=`  `<>` `>` `<` `>=` `<=`  | `get time > 1420403844;`                      |

For string values only single quotes are allowed. The `time` condition accepts a value in UNIX time format.

More examples:<br>
`get;`<br>
`get to = 'jake@example.com';`<br>
`get to <> 'jake@example.com';`<br>
`get bcc = 'jake@example.com' and to <> 'jake@example.com';`<br>
`drop to <> 'jake@example.com' and time <= 1420403844;`<br>
`drop (bcc = 'jake@example.com' and to <> 'jake@example.com') or subject = 'Hello, World';`<br>

###The get query

The get query returns messages in following format:

    ITEM: 1/2
    SIZE: 2057
    ID: 1037
    SUBJECT: <subject>
    FROM: address@examle.com
    TO: address@examle.com
    CC: address@examle.com
    BCC: address@examle.com
    
    <message body>
    ITEM: 2/2
    SIZE: 2057
    ID: 1038
    SUBJECT: <subject>
    FROM: address@examle.com
    
    <message body>
where
* `ITEM`: 1-based index of message in the result set
* `SIZE`: size of the `<message body>`
* `ID`: id of the message
* `SUBJECT`, `FROM`, `TO`, `CC`, `BCC`: optional fields taken from the SMTP and message headers.
* `<message body>`: content of the message

All lines in the response separated by the `\r\n` sequence.

When the result set is empty following response will be sent:

    ITEM: 0/0
    SIZE: 0

###The drop query

The drop query deletes messages from database and returns a response in the following format:

    REMOVED: 42

`42` is a count of removed messages.

###The quite query

The quite message closes connection. This command has reduced form: `q;`.

###Error codes
Any request to the MQP server can returns an error message in following format:

    ERROR: <code>

Following table describes all error codes:

| Error code | Description          |
|------------|----------------------|
| 100        | Unknown error        |
| 101        | Query parsing error  |
| 102        | Server storage error |
| 103        | Timeout              |

