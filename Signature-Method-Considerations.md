# Available Signature Methods

The following signature methods are available by the module, using the Sha2 module that is credited on the main GitHub page:

- PLAINTEXT
- HMAC-SHA1
- HMAC-SHA256
- HMAC-SHA512

## PLAINTEXT

PLAINTEXT is the simplest signature method (and fastest) but also lacks security. This insecurity is best described by [OAuth.net](https://oauth.net/core/1.0/#anchor22): 
> The PLAINTEXT method does not provide any security protection and SHOULD only be used over a secure channel such as HTTPS. It does not use the Signature Base String.

## HMAC: SHA1, SHA256, SHA512

All HMAC methods are available and are recommended for use, though there are performance drawbacks to using stronger algorithms such as SHA256 and SHA512. This is due to the increased operations used by such algorithms, leading to performance issues and slower header generation times. SHA512 can be particularly taxing with the average time for generation running around 0.00166 seconds, (compared to SHA1's 0.00051 seconds) meaning that if you need to generate large amounts of headers, it could take a good amount of time. While these stronger algorithms provide stronger protection against possible attacks and intercept attacks, these attacks are also not likely unless you're handling sensitive information. Overall, when choosing which algorithm you'd like to use, balance your security concerns with possible performance drawbacks.  


