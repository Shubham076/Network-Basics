
### 1: TCP Connection Setup (The Handshake)
This phase establishes a basic, reliable, but unencrypted connection between the client and the server.

- **SYN (Synchronize)**: The client sends a SYN packet to the server to initiate the connection.
- **SYN-ACK (Synchronize-Acknowledge)**: The server receives the SYN and sends back a SYN-ACK to acknowledge the request and accept the connection.

- **ACK (Acknowledge)**: The client sends a final ACK to acknowledge the server's response.

At this point, a stable TCP connection is open, and both parties can send data.

#### 2. TLS Handshake (The Security Negotiation)
This phase happens immediately after the TCP connection is established and is where the cryptographic keys and server identity are verified.

- **Client Hello**: The client sends a Client Hello message, listing its supported TLS versions and cryptographic algorithms.

- **Server Hello**: The server responds with a Server Hello, choosing the best TLS version and a specific cipher suite that both parties support. It also sends its digital certificate.

- **Certificate Verification**: The client receives the certificate and verifies its authenticity and trust by checking its signature against a list of trusted Certificate Authorities.

- **Key Exchange**: The client and server use a cryptographic key exchange algorithm (like Diffie-Hellman) to securely and independently generate a shared symmetric session key. They never transmit this key over the network.

Secure Connection Established: Both parties send "Finished" messages, encrypted with the new session key, to confirm that the handshake is complete and they are ready for secure communication.

###  3. HTTP Data Exchange (The Actual Conversation)
With the secure channel established, the client and server can now communicate by sending and receiving encrypted data.

- **Encrypted Request**: The client sends an encrypted HTTP request (e.g., GET /resource HTTP/1.1) over the secure channel.

- **Server Processing**: The server receives the encrypted data, decrypts it using the shared session key, processes the request, and generates a response.

- **Encrypted Response**: The server encrypts the HTTP response (including headers and body) with the same session key and sends it back to the client.

- **Decryption**: The client receives the encrypted response and decrypts it using its copy of the session key.

### 4. Connection Teardown (The Goodbye)
After the data exchange is complete, either the client or the server can initiate a graceful shutdown of the connection.

- **FIN (Finish)**: The party initiating the teardown sends a FIN packet to signal that it has no more data to send.

- **ACK**: The other party receives the FIN and sends an ACK to acknowledge it.

- **FIN** (from other side): The second party, when it is also finished sending data, sends its own FIN.

- **ACK (final)**: The first party sends a final ACK to acknowledge the second FIN.

The connection is now fully closed, and all resources associated with it are released
