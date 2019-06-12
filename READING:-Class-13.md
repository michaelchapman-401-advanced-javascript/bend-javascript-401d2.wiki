NOTE: For class 11 I did notes on the intro to JWT reading, therefore here I am forced to take notes on the stack overflow link. I hope I can pull out enough from that to make this worth something.

Notes on are JWT secure:
JWTs can be either signed, encrypted or both:
- If the token is not encrypted then anyone could read it's contents, but when you don't know the private key it cannot be changed.
  - If it's changed then it won't work anymore

- It seems that this person is explaining the security comes from the signature and the client secrete. 
- Essentially, when you concatenate that signature to your payload your token is secure since anyone other than you and the receiver has that secret.
- Therefore if I am understanding this correctly, due to that secret being restricted to only the client authorized to use it and the receiver who originally authorized it, nobody else would be able to interact, use, or change that token.
- As explained above, nobody could change it, because if it was changed it would no longer match.
- Also, due to the secret, nobody can guess or steal this JWT token.
- Therefore, as long as you don't make your secret public by mistake, and you keep to good conventions in securing your site by using environmental variables, then the JWT is perfectly secure.
- It would be like giving someone a house key where the door doesn't just open because the key fits, but also due to the owners fingerprint on the key itself. Only the user has that fingerprint, and his door lock is the only one that would match both the key cut as well as that users particular fingerprint. 
