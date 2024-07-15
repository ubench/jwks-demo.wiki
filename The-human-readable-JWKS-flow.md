# The JWKS flow
JWKS stands for _JSON Web Key Set_. When a server serves JWKS keys, it basically means that it'll return all possible valid public keys that the server is aware of and which can be used to verify a message. Now why is setting up a JWKS server worth the effort? Lets take some real-world examples.

## The username and password method
Remember the [Hogwarts School of Witchcraft and Wizardry](https://harrypotter.fandom.com/wiki/Hogwarts_School_of_Witchcraft_and_Wizardry), where a gargoyle would step aside in response to a password. As you can imagine, the protection on the head office is worth nothing, as any visitor that joined the Headmaster or Headmistress would basically hear the password and would be allowed entrance. And so does anyone that is eavesdropping in the nearby closet.

When someone succeeds in phishing the username and password for a specific UBench webservice account, it's easy to create a webservice request using these credentials to authenticate. It's worth nothing that on the client side, username and password must be stored unencrypted or in an decryptable way as this data must be transferred to UBench to authenticate. Besides, passwords must be transferred in some way to let the client know how to authenticate, and the password could be leaked in this process as well.

At UBench, we take security very serious, so we've implemented a more secure way for authentication.

## The private/public key method
Back to the headmasters office. During the process of becoming the head of the school, the new head puts a spell on a box. Any item that is bewitched by the same wand and the same wizard which is put inside the box, will be recognized and the box will turn green. The box is put at the reception desk of the school. 
1. Whoever wants to enter the Headmasters office must first pass the test at the reception. The visitor must put a spell on an item. 
2. That item is then placed in the box. 
3. When the box turns green, the reception delivers the visitor a code on parchment. 
4. The visitor takes the piece of parchment to the gargoyle and shows it. 
5. The gargoyle then calls the reception and verifies whether the code is correct and who the visitor is. 
6. The reception verifies that the code is correct and confirms that it's the schools Headmaster. 
7. At this point, the gargoyle would step aside and let the visitor pass.

In this story, the wizard and the wand are our private key. The box is the public key. The reception verifies the bewitched item based on the public key. If it matches, they issue an access token which then can be used to access the office.