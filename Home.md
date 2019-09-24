# Welcome to the transfr wiki!

## Remaining Items
- [x] Make a TODO list!
- [ ] Protocol Design/Documentation
- [ ] Build Out Protocol Module
- [ ] Server Implementation
- [ ] Client Implementation
- [ ] Demo Client/Server


***


## transfr protocol
1. <b>Handshake</b>
    1. <b>Client Identification Announcement</b><br/>
    The client identification announcement is composed of two parts: the protocol version and the client identifier. Protocol version is represented by a 8 byte unsigned integer. The client identifier is a 32 byte string of hexadecimal characters.
    > Client version is read first so that future iterations of the protocol can adjust the length of any subsequent read as-needed.
    2. <b>Server Nonce Announcement</b><br/>
    The server announcement is comprised of a single 32 byte string of hexadecimal characters. 
    > The server will respond with a Nonce to every request, even those with invalid client identifiers. This is to prevent a malicious agent from attempting to find valid identifiers with a brute force attack.
    3. Client Cnonce Announcement
    4. Server Acceptance Accouncement
1. Transfer Setup
    1. Client File Information Announcement
    2. Server Transfer Configuration Announcement 
1. Transfer 
    1. Control (TCP)
        1. Client Transfer Notifications
        1. Server Transfer Acknowledgements
    2. Data (UDP) 