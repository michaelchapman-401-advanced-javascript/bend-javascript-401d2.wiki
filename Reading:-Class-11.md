Notes on JWT:

JSON web token defines a compact and self-contained way for securely transmitting information between parties as a JSON object.
  - This information can be verified and trusted due to it being digitally signed

When should JWTs be used:
  1. Authorization: Once a user is logged in each subsequent request will include the JWT
     - This allows the user to access routes, services, and resources permitted by the token
  2. Information exchange: For securely transmitting information between parties;

Structure:
- The web tokens are in JSON format, hence JSON web tokens. 
- They take the structure of header, payload, signature
  - Example: 
``` xxxxx.yyyyy.zzzzz ```

Header:
- Consists of two parts:
  1. The type of token - JWT
  2. The signed algorithm being used (HMAC, SHA256, RSA)
- Example:
```
{
  "alg": "HS256",
  "typ": "JWT",
}
```

Payload:
- This part contains the claims which are statements about an entity and additional data
- There are three types of claims: 
  1. Registered - provides a set of useful, interoperable claims which are recommended
  2. Public - should be defined in the IANA JSON Web Token Registry, or be defined as a URI that contains a collision resistant namespace
  3. Private - Custom claims created to share info between parties

Signature:
- To create the signature, you must take the encoded header, the encoded payload, a secret, the algorithm specified in the header, and sign that. 
- This depends on the specified algorithm
- Used to verify the message wasn't changed along the way

How it works: 
- In authentication, when the user successfully logs in, a JSON web token will be returned
- When accessing a protected route or resource, the user agent should send the JWT as authorization
  