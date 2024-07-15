# The JWKS flow
JWKS stands for _JSON Web Key Set_. When a server serves JWKS keys, it basically means that it'll return all possible valid public keys that the server is aware of and which can be used to verify a message. Now why is setting up a JWKS server worth the effort? Lets take some real-world examples.

## The username and password method
Remember the [Hogwarts School of Witchcraft and Wizardry](https://harrypotter.fandom.com/wiki/Hogwarts_School_of_Witchcraft_and_Wizardry), where a gargoyle would step aside in response to a password. As you can imagine, the protection on the head office is worth nothing, as any visitor that joined the Headmaster or Headmistress would basically hear the password and would be allowed entrance. And so does anyone that is eavesdropping in the nearby closet.

When someone succeeds in phishing the username and password for a specific UBench webservice account, it's easy to create a webservice request using these credentials to authenticate. It's worth nothing that on the client side, username and password must be stored unencrypted or in an decryptable way as this data must be transferred to UBench to authenticate. Besides, passwords must be transferred in some way to let the client know how to authenticate, and the password could be leaked in this process as well.

At UBench, we take security very serious, so we've implemented a more secure way for authentication.

## The private/public key method
Important here is that a private key is generated in the private environment of the machine that is going to communicate with UBench. This private key will never have to leave the server. It must not be transfered to anyone. It's private, meaning that this machine and only this machine will know it. Based on this private key, a public key can be generated. This public key can be distributed to anyone that want it. It is even safe to make it publicly available to the world. Using this public key, anyone can verify whether any content was signed by the private key, without ever knowing it.

Using this system, the authentication flow will look as follows:
