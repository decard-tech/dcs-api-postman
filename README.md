
## dcs-api-postman
Postman is an API Collaboration Platform.

DCS now offers the Postman Collections and Environments (JSON files) for a quicker and easier usage of our RESTful APIs.
You only need to import and set up with your own API and secret keys to begin.

# How to import and configure 
Download the `dcs-api-postman` repository
Click the `Import` button. On Postman for Mac, for example, the button is at the top left:
<img width="1152" alt="image" src="https://github.com/user-attachments/assets/26060f09-7e79-440b-b535-bdcb26fbb25e">

On the `Import` pop-up page, select the `folder` tab. then choose the downloaded collections and environment.
<img width="1152" alt="image" src="https://github.com/user-attachments/assets/41c2ec66-fa3d-4b68-8a87-2dc43119ebac">

Select the `Environments` tab on the left, choose an environment, and set your `Api Key` and `Secret Key` and `host` by changing the Current Value column (see screenshot); 
<img width="1261" alt="image" src="https://github.com/user-attachments/assets/35429d42-2882-4e8f-8e78-72e555a39828">

Select your newly-added `environment` from the environment dropdown menu. On Mac, this is at top right, to the left of the eye icon.
<img width="1261" alt="image" src="https://github.com/user-attachments/assets/b64e7383-7248-4af3-a762-051974d62343">

# Which collection to use
| Integration model | Collection | Environment | Changelog |
| --- | --- | --- | --- |
| Partner-Managed | `Partner-Managed OpenAPI` | `Partner-Managed Sandbox` | [Changelog](./Partner-Managed_Changelog.md) |
| DeCard-Managed | `DeCard-Managed OpenAPI` | `DeCard-Managed Sandbox` | [Changelog](./DeCard-Managed_Changelog.md) |

# Sample values
Values such as `YOUR_CARD_ID` in the requests are placeholders. Replace them with your own values before you send the request.
Comments starting with `//` in the request bodies describe the format of a field. The pre-request script removes them before the request is signed and sent.

# Payload encryption
For requests with an `encryptedData` field, write the field as a plain JSON object. The collection pre-request script encrypts it before the request is sent:

1. Query the DCS public key with your own `Api Key`.
2. Encrypt `encryptedData` with that key (JWE, `RSA-OAEP-256` + `A256GCM`).
3. Sign the encrypted request body.

The script queries the key for every request to keep testing simple. In your own system, verify the fingerprint once, cache the key, and query it again when you receive `DAPI_ENCRYPTION_KEY_UNKNOWN`.

The `kid` and fingerprint of the DCS public key are printed in the Postman console. Check them against the [documentation](https://docs.thedecard.com).
If the encryption fails, the request is not sent; see the console for the reason. Update Postman if it reports that Web Crypto is not supported.

Responses with `encryptedData` are shown as ciphertext. Decrypt them with your own private key.

# Postman safety practices
The following practices are advised to secure your account's safety:

- Don't use Collections obtained from an unknown source.
- Review the environment JSON file before its usage.
- Don't use any code that you don't understand.
