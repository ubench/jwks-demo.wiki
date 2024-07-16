# The JWKS flow
JWKS stands for _JSON Web Key Set_. When a server serves JWKS keys, it basically means that it'll return all possible valid public keys that the server is aware of and which can be used to verify a message. Now why is setting up a JWKS server worth the effort? Lets take some real-world examples.

## The username and password method
Remember the [Hogwarts School of Witchcraft and Wizardry](https://harrypotter.fandom.com/wiki/Hogwarts_School_of_Witchcraft_and_Wizardry), where a gargoyle would step aside in response to a password. As you can imagine, the protection on the head office is worth nothing, as any visitor that joined the Headmaster or Headmistress would basically hear the password and would be allowed entrance. And so does anyone that is eavesdropping in the nearby closet.

When someone succeeds in phishing the username and password for a specific UBench webservice account, it's easy to create a webservice request using these credentials to authenticate. It's worth nothing that on the client side, username and password must be stored unencrypted or in an decryptable way as this data must be transferred to UBench to authenticate. Besides, passwords must be transferred in some way to let the client know how to authenticate, and the password could be leaked in this process as well.

At UBench, we take security very serious, so we've implemented a more secure way for authentication.

## The private/public key method
<p style="text-align: center;">

   ![Private key example](private-key.png)
   *example of a private key*

</p>

A private key is a basically a file that contains some seemingly random characters. Using maths, the content
of the file can be used to sign a message. This means that the message is altered in such a way that it can
be verified that the message was signed by the private key.

<p style="text-align: center;">

![Public key example](public-key.png)
*example of a public key*

</p>

This verification is done using the public key that can be generated based on the private key, again using
maths. It looks a bit like the private key, but it's different and often contains less data. The public key
can be distributed to anyone, and anyone can use it to verify the signature of the message signed by the
private key.

Important here is that a private key is generated in the private environment of the machine that is going 
to communicate with UBench. This private key will never have to leave the server. It must not be transfered
to anyone. It's private, meaning that this machine and only this machine will know it. Based on this 
private key, a public key can be generated. This public key can be distributed to anyone that want it. It 
is even safe to make it publicly available to the world. Using this public key, anyone can verify whether 
any content was signed by the private key, without ever knowing it.

To facilitate the distribution of the public keys, you can set up a JWKS server. This server will serve all 
public keys that are valid for the signature of authentication
requests. This JWKS server is pre-configured in the UBench authentication server and will
be contacted when a request for an authorization token is made.

Using this system, the authentication flow will look as follows:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./full-jwks-flow.dark.png">
  <img alt="JWKS flow Dark:'Dark' Light:'Light'" src="./full-jwks-flow.light.png">
</picture>
<ul>Open a <a href="full-jwks-flow.light.bg.png">high-rest version of the image</a> which is also available 
<a href="full-jwks-flow.dark.bg.png">for dark mode</a></ul>

1. A request for an authorization token is made to the UBench authentication server. A
   specially formatted message is sent along with the client id of the application that
   wants to authenticate.
2. The UBench authentication server will contact the JWKS server that was previously
   configured. It will ask for the public key that is valid for the client id that was
   sent in the request.
3. The JWKS server will respond with the public key that is valid for the client id.
4. Using the public key, the message of step 1 is verified. If the message is valid, an
   authorization token is returned to the client. This token will contain the information
   needed by UBench to authenticate the client. Among the data, it'll contain the 
   UBench user that is linked to the client id.
5. The client now sends the authorization token along with the request to the UBench
   webservice. 
6. The UBench webservice will contact the UBench authentication server to verify the
   authorization token. 
7. If the UBench authentication server confirms that the token is valid, UBench knows
   that the information in the token is correct and can be used to authenticate the
   client.
8. The UBench webservice will now process the request and return the requested data.