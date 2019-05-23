The aim of Cloak is to disguise the proxy traffic as normal HTTPS traffic and hence spoof GFW's traffic analysis. It also avoids active detection by redirecting any non-Cloak traffic to a real website of choice. Hence to any third-party observer, the server running Cloak appears to be an ordinary web server providing its own content, or is one of the many servers as a part of a major website.

To achieve this, the server needs to identify if the incoming traffic is from an authorised Cloak client upon the establishment of a connection. If it is, Cloak then serves as a transparent proxy between Shadowsocks client and server so that Shadowsocks can deal with proxy-related logic (DNS lookups, encryption, data transfer between blocked websites and the end user etc.); if it isn't, Cloak then serves as a transparent proxy between the client and the IP address set in as `WebServerAddr` in the configuration. Since we aims to obfuscate our traffic as HTTPS traffic, the identification is done through "smuggling" extra (hidden) data in the TLS Handshake process, and more specifically, the ClientHello message.

As background knowledge, this is how a web browser establishes an HTTPS connection with a web server using the most commonly used TLS 1.2 protocol:

![](https://timtaubert.de/images/tls-hs-static-rsa.png)
_<sub>Source: https://timtaubert.de/blog/2015/11/more-privacy-less-latency-improved-handshakes-in-tls-13/</sub>_

Cloak needs to imitate this process, that is to send all these messages in valid formats. The Certificate is a problem for us: it's transmitted in plaintext (a shared key hasn't been established at this stage), which means a man-in-the-middle, namely the GFW, is able to obtain this and verify its validity. We can of course generate a certificate ourselves, but GFW will know that it's not issued by a Certificate Authority. This is not a deal breaker but it makes us look sketchy. It is possible to obtain a certificate that's issued by a trusted CA. In the old days you needed to pay a CA for the certificate; and although now we have Let's Encrypt, you'll still need to have your own domain (because a certificate is tied to a domain), which isn't free. 

Thankfully there is another handshake mechanism that avoids the use of certificates called Session Resumption, as presented in the following diagram. In normal scenarios this is used when the browser has recently established a connection with the server and knows the authenticity of the server as well as the established secret key. For us, this is very convenient.

![](https://timtaubert.de/images/tls-hs-session-ids.png)
_<sub>Source: https://timtaubert.de/blog/2015/11/more-privacy-less-latency-improved-handshakes-in-tls-13/</sub>_

It looks like that we have one and a half roundtrip to authenticate the user, but actually we can only use ClientHello alone to confirm the identity of the incoming connection. This is because that, if the connection is not from a Cloak client, we need to send all the traffic up to that point to the redirection address, and Cloak cannot generate and send any data through the incoming connection because Cloak server is supposed to be transparent.

# Establishing shared secret
Obviously Cloak's relevant data (UID, multiplex headers etc.) cannot be sent in plaintext. Not only will this expose our encryption key (UID), more importantly the presence of these data is a significant identifier to be picked up by the GFW. Cloak uses Elliptic-Curve Diffie-Hellman for key exchange. Normally this requires 2 pairs of keys to be generated, one each by the client and server, and the public keys from each pair are to be shared. This requires a whole roundtrip, which is not acceptable for us. Instead we generate a pair of static ECDH keys, with the private key stored on the server and public key distributed to clients. Upon connecting the client generates a pair of ephemeral keys, and send the ephemeral public key to the server. The client calculates the shared secret from the static public key and ephemeral private key, and the server calculates the shared secret from the static private key and the ephemeral public key. This share secret is then used to symmetrically encrypt the UID.

# Stuffing up ClientHello
The format of the ClientHello message is a fixed standard and we cannot append arbitrary data onto it, so we need to "smuggle" some data in the ordinary fields. In this case, the fields are Random and SessionTicket.

## SessionTicket
_Relevant files: [internal/client/auth.go](https://github.com/cbeuw/Cloak/blob/master/internal/client/auth.go); [internal/server/auth.go](https://github.com/cbeuw/Cloak/blob/master/internal/server/auth.go)_

The SessionTicket is an arbitary data, normally around 200 bytes. Cloak uses it to send the ephemeral public key and the encrypted UID and the client-generated sessionID, with a padding.

Per TLS specs, the SessionTicket has an expiry duration (TicketTimeHint), and within this expiry duration, the SessionTicket needs to be identical with other connections established around this time. Since Cloak's client establishes multiple connections with the server and each connection has its own handshake, the SessionTicket across these connections need to be the same. 

Once the client attempts to establish a connection, a pair of ephemeral ECDH keys are generated (or looked up in the cache) and cached for each TicketTimeHint interval (floor(Unix epoch / TicketTimeHint)). This is then used to generate a symmetric key. This key is then used to encrypt (AES CTR mode) the 32 bytes UID concatenated with 4 bytes sessionID (generated on startup of Cloak client), with the first 16 bytes of the marshalled ephemeral public key as the IV. The padding is then generated with Go's default psudorandom algorithm, with tthInterval+sessionID as seed (this is explained in internal/client/auth.go). The SessionTicket is then the marshalled ephemeral public key || encrypted UID and sessionID || padding.

Although SessionTicket alone is sufficient to confirm whether the incoming connection is from Cloak and the identity (UID) of the client, it is still prone to replay attacks since the same SessionTicket is meant to be repeated by multiple ClientHellos. To solve this, we will also exploit the Random field of ClientHello.

## Random
_Relevant files: [internal/client/auth.go](https://github.com/cbeuw/Cloak/blob/master/internal/client/auth.go); [internal/server/auth.go](https://github.com/cbeuw/Cloak/blob/master/internal/server/auth.go)_

The Random field of ClientHello is, as the name indicates, random bytes. According to the TLS spec the first 8 bytes are supposed to be the Unix epoch while the random bytes begin from the 9th byte, however the implementation of Chrome and Firefox makes all the 32 bytes random, and we will follow this.

The Random field is used to prevent replay attacks. If this field is identical to one we received before, then we know the sender is malicious and we will not authenticate the connection even if the identity given in SessionTicket is valid. 

The Random field is constructed in such way that 1. it appears statistically random 2. its unique in each ClientHello and 3. it cannot be generated from public knowledge so that the sender's identity can be verified (otherwise the attacker can just generate their own Random while reusing the SessionTicket). 

Here it is constructed as 16 bytes of genuine random bytes followed by the first 16 bytes of sha256 of (32 bytes UID || 8 bytes floor(Unix epoch / the number of seconds in 12 hours) || 16 bytes of genuine random mentioned above). The server then use the UID decrypted from SessionTicket, its own clock and the first 16 bytes of the field to calculate the sha256 hash and check this against the hash generated by the client. 

The purpose of including floor(Unix epoch / the number of seconds in 12 hours) is so that the server only needs to cache 12 hours of used Random fields instead of forever. If the replay attack is carried out 12 hours after the original ClientHello was sent, although the said Random field is not in our cache, the server is still able to tell that it's not genuine because floor(Unix epoch / the number of seconds in 12 hours) would have a different value and thus result in a different hash. Theoretically if we can reduce the cache time to a much lower duration (such as 3 seconds), but due the error of clock, this is not feasible.

# Hiding Stream Headers
_Relevant files: [internal/multiplex/obfs.go](https://github.com/cbeuw/Cloak/blob/master/internal/multiplex/obfs.go)_

Each packet needs to contain information of which stream it belongs to and its sequence. This is included in the stream header, which is 4 bytes streamID || 4 bytes sequence || 1 byte closing flag || 3 bytes random nonce. This header must be obfuscated/encrypted or it will be trivial to detect Cloak traffic. The algorithm we use here is: we generate a random nonce of 3 bytes for each frame (so that the encryption is effectively one-time-pad), we calculate the sha1 of UID || nonce, and we xor the first 4 bytes of the digest with the 4 bytes streamID; the next 4 bytes with the 4 bytes sequence and the next one byte with the closing flag. We then prepend the xored data and the nonce to the frame data.