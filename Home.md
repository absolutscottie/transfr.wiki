# Welcome to the transfr wiki!

## Remaining Items
- [x] Make a TODO list!
- [ ] Protocol Design/Documentation
- [ ] Move Protocol Docs to Separate Wiki Page
- [ ] Build Out Protocol Module
- [ ] Server Implementation
- [ ] Client Implementation
- [ ] Demo Client/Server


***


## transfr protocol
1. <b>Handshake</b>
    1. <b>Client Identification Announcement</b><br/>
    The client identification announcement is composed of two parts: the protocol version and the client identifier. Protocol version is represented by a 8 byte unsigned, big-endian integer. The client identifier is a 32 byte string of hexadecimal characters.<br/>
        > Client version is read first so that future iterations of the protocol can adjust the length of any subsequent read as-needed.
    2. <b>Server Nonce Announcement</b><br/>
    The server announcement is comprised of a single 32 byte string of hexadecimal characters.<br/>
        > The server will respond with a Nonce to every request, even those with invalid client identifiers. This is to prevent a malicious agent from attempting to find valid identifiers with a brute force attack.
    3. <b>Client Cnonce Announcement</b><br/>
    The client will use the nonce value sent by the server in step 2 to create a cnonce(hash) in the following manner:<br/>
        ```
        MD5(Client Identifer + Server Nonce + Client Secret)
        ```
        Once computed the cnonce will be sent as a 32 byte message to the server.
    4. <b>Server Acceptance Accouncement</b><br/>
    The server will compute it's own version of the cnonce based on the client identifier, nonce and pre-shared key and either close the connection if the comparison fails or send the 32 by cnonce back with the characters in reverse order.<br/><br/>
When the server acceptance has been verified the client may move into the _Transfer Setup_ phase of the transfer.<br/>
2. <B>Transfer Setup</b>
    1. Client File Information Announcement
    2. Server Transfer Configuration Announcement 
3. **Transfer **
    1. **Control (TCP)**
        1. **Client Transfer Notifications**
        2. **Server Transfer Acknowledgements**
    2. Data (UDP) 