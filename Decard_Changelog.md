## Change Logs

# 20261224
__Payload encryption (JWE)__

- The collection pre-request script encrypts `encryptedData` automatically: write it as a plain JSON object, and the script queries the DCS public key, encrypts the object and signs the request
- Requires a Postman version with Web Crypto support (tested with the runtime of 11.69.6). On older versions, requests with `encryptedData` are not sent; other requests are not affected
- The environments point to the sandbox by default. Fill in your own API Key and Secret Key
- Replace the sample IDs, references and contact details in the requests with placeholders

__Upgraded to v2__

- POST /captcha/v2/send-mobile-code
- POST /captcha/v2/send-email-code
- POST /account/v2/register
- POST /kyc-ticket/v2/apply-kyc
- GET /kyc/v2/detail

__Enterprise__

- GET /open-api-decard/enterprise/v1/dcs-encryption-keys
- POST /open-api-decard/enterprise/v1/upload-encryption-key
- GET /open-api-decard/enterprise/v1/encryption-keys

__Other__

- Move the v1 versions of the endpoints above into the deprecated folder

# 20261202
__Captcha__

- POST /captcha/v1/send-email-code

__KycTicket__

- POST /kyc-ticket/v1/apply-kyc
- POST /kyc-ticket/v1/apply-kyc-h5
- GET /kyc-ticket/v1/detail

__Card__

- GET /card/v3/detail
- GET /card/v1/apply-list
- GET /card/v1/virtual-card/detail

__FastPayIn__

- GET /open-api-decard/deposit-fastpayin/v1/wallet-list
- POST /open-api-decard/deposit-fastpayin/v1/create
- GET /open-api-decard/deposit-fastpayin/v1/detail

__FinCon__

- POST /financial-connection/v1/query-bank-transfer-list
- POST /financial-connection/v1/withdraw: add required field fundMode to example

__QrPay__

- POST /qrpay/v1/submit-extra-info

__Simulation__

- POST /simulation/v1/generate-kyc-token
- POST /open-api-decard/simulation/v1/query-code

__Ping__

- GET /ping/v1

__Other__

- GET /account/v2/kyc-status: use {{host}} instead of hard-coded host
- Move legacy / deprecated requests into the deprecated folder

# 20260805
__Simulation__

- POST /simulation/v2/deposit

# 20260715
__Card__

- GET /card/v1/bill-pdf

# 20260702
__DigitalWallet__

- POST /card/v1/bind-wallet-ticket

# 20260525
__KYC__

- GET /kyc/v1/detail

# 20260319
__Redirect__

- POST /redirect/v2/guidance-link

__Card__

- GET /card/v2/detail
- POST /card/v2/block
- GET /card/v2/statements
- GET /card/v2/statements/detail
- GET /card/v2/physical-shipping-info

__DigitalWallet__

- POST /card/v1/apple-bind-wallet
- POST /card/v2/apple-bind-wallet
- POST /card/v1/google-bind-wallet
- POST /card/v2/google-bind-wallet

__Simulation__

- POST /simulation/v2/fund-auth

# 20260106
__QRPay__

- POST /qrpay/v1/decode
- POST /qrpay/v1/create
- POST /qrpay/v1/confirm
- GET /qrpay/v1/order-list
- GET /qrpay/v1/order-detail

__Financial-Connection__

- POST /financial-connection/v1/create-user
- GET /financial-connection/v1/query-user-info
- POST /financial-connection/v1/virtual-card/apply
- GET /financial-connection/v1/virtual-card/detail
- POST /financial-connection/v1/payment
- GET /financial-connection/v1/query-payment-info
- POST /financial-connection/v1/transfer-to-spending
- GET /financial-connection/v1/query-transfer-info
- POST /financial-connection/v1/withdraw
- GET /financial-connection/v1/query-withdrawal-info
- POST /financial-connection/v1/query-tran-list

__Simulation__

- POST /simulation/v1/fund-auth

# 20251224
__Account__

- POST /account/v1/update-extra-info


__Card__

- GET /card/v1/physical-shipping-info

# 20250621
__Account__

- GET /account/v2/query-travel-rule
- POST /account/v1/update-travel-rule


__Wallet__

- GET /crypto/v2/deposit-address


# 20241118
__Account__

- POST /account/v1/bind-invite-relationship

__card__

- GET /card/v1/statements
- GET /card/v1/statements/details

__Asset__

- POST /user-asset/v1/credit 
- POST /user-asset/v1/debit
- GET /user-asset/v1/transfer-query

__Websocket__

- GET /websocket/v1/get-channel
 
  

# 20240925

__Account__
- POST /account/v1/register
- GET  /account/v1/kyc-status
- GET /account/v1/user-status
- POST /redirect/v1/guidance-link


__Wallet__

- GET /crypto/v1/network-coin
- GET /crypto/v1/deposit-address


__Asset__

- GET /user-asset/v1/balance 
- POST /user-asset/v1/transactions 
- POST /user-asset/v1/transaction-detail


__captcha__
- POST /captcha/v1/send-mobile-code


__card__

- GET /card/v1/list
- GET /card/v1/detail 
- POST /card/v1/block 
- POST /card/v1/transactions

