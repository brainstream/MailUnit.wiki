Message Query Protocol (or MQP) allows to query received by SMTP server messages using simple query language.

After you have connected to the MQP server you can send three kinds of request:
* `get <conditions>;`
* `drop <conditions>;`
* `quite;`

**Important**: connection will not be closed until you send the `quite` message!

Every request must be terminated with `;`.<br>
The `<conditions>` is an optional sequence of the several conditions which can be joined using `or` or `and` operators. Also conditions can be grouped using parentheses. Conditions are useful to filter a working message set by following fields:
* `from`
* `to`
* `cc`
* `bcc`
* `subject`

Inside condition you can use either the `=` or the `<>` (currently not working) operator. For string values only single quotes are allowed.

Examples:<br>
`get;`<br>
`get to = 'jake@example.com';`<br>
`get to <> 'jake@example.com';`<br>
`get bcc = 'jake@example.com' and to <> 'jake@example.com';`<br>
`drop bcc = ('jake@example.com' and to <> 'jake@example.com') or subject = 'Hello, World';`<br>

### The get query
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

### The drop query
The drop query deletes messages from database and returns a message in the following format:

    REMOVED: 42

`42` is a count of removed messages.

### The quite message
The quite message closes connection. This command has reduced form: `q;`.