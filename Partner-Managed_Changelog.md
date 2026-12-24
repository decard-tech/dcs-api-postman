## Change Logs

# 20261224
__Payload encryption (JWE)__

- The collection pre-request script encrypts `encryptedData` automatically: write it as a plain JSON object, and the script queries the DCS public key, encrypts the object and signs the request
- Requires a Postman version with Web Crypto support (tested with the runtime of 11.69.6). On older versions, requests with `encryptedData` are not sent; other requests are not affected
- The environments point to the sandbox by default. Fill in your own API Key and Secret Key
- Replace the sample IDs, references and contact details in the requests with placeholders

__Upgraded to v2__

- POST /open-api/customer/v2/create-customer
- POST /open-api/customer/v2/send-otp
- POST /open-api/kyc-ticket/v2/apply-kyc
- POST /open-api/card-order/v2/apply-virtual
- POST /open-api/card/v2/reset-pin
- POST /open-api/card/v2/retrieve-secure-card

__Enterprise__

- GET /open-api/enterprise/v1/dcs-encryption-keys
- POST /open-api/enterprise/v1/upload-encryption-key
- GET /open-api/enterprise/v1/encryption-keys

__Other__

- Move the v1 versions of the endpoints above into the deprecated folder
- Fix the URL of POST /open-api/card/v1/terminate and the sample query of GET /open-api/enterprise/v1/authorisation-detail

# 20261202
__Card__

- GET /open-api/card/v1/list
- POST /open-api/card/v1/reset-pin
- POST /open-api/card/v1/digital-wallet-ticket
- POST /open-api/card/v1/digital-apple-pay
- POST /open-api/card/v1/digital-google-pay
- POST /open-api/card/v1/tokenization-list

__Enterprise__

- GET /open-api/enterprise/v2/enterprise-balance
- GET /open-api/enterprise/v1/enterprise-balance-record
- GET /open-api/enterprise/v1/authorisation-detail

__Simulation__

- GET /open-api/simulation/v1/query-sms-code
- POST /open-api/simulation/v1/update-card-status
- POST /open-api/simulation/v1/create-3ds-challenge
- POST /open-api/simulation/v1/submit-3ds-otp

__Other__

- Move GET /open-api/enterprise/v1/enterprise-balance (replaced by v2) into the deprecated folder

# 20260805
__KYC__

- GET /open-api/kyc-extra-info-ticket/v1/list

# 20260728
__Device__

- POST /open-api/device/v1/register

# 20260715
__KYT__

- POST /open-api/kyt/v1/create
- GET /open-api/kyt/v1/detail

# 20260611
__card order__

- POST /open-api/card-order/v1/virtual-to-physical （新增 mailMobileCode、mailMobile 字段，邮寄手机号国家码及手机号，均可选）

# 20260602
__OTP__

- POST /open-api/customer/v1/send-otp

__KYC__

- POST /open-api/kyc-ticket/v1/apply-kyc-h5

__Redirect__

- POST /open-api/card-redirect/v1/guidance-link （新增 type=7 申请 KYC-H5，新增 profileId 字段）

# 20260525
__KYC__

- GET /open-api/kyc/v1/detail

__Simulation__

- POST /open-api/simulation/v1/fund-auth

# 20260119
__Normal CardApplyMode__

- POST /open-api/customer/v1/create
- GET /open-api/customer/v1/detail
- POST /open-api/kyc-ticket/v1/apply
- GET /open-api/kyc-ticket/v1/detail

# 20251224
__Card__

- GET /open-api/card/v1/card-velocity-limits

# 20250813
__card order__

- GET /open-api/card-order/v1/detail
- POST /open-api/card-order/v1/apply-virtual
- POST /open-api/card-order/v1/virtual-to-physical
- POST /open-api/card-order/v1/replace

__card__
- GET /open-api/card/v1/detail
- POST /open-api/card/v1/freeze
- POST /open-api/card/v1/terminate
- POST /open-api/card/v1/physical-active
- GET /open-api/card/v1/shipping-info
- POST /open-api/card-redirect/v1/guidance-link

__3ds__
- POST /open-api/3ds-challenge/v1/authenticate

__intent ticket__
- POST /open-api/intent-ticket/v1/generate-pre-upload-url
- GET /open-api/intent-ticket/v1/detail
- POST /open-api/intent-ticket/v1/create

__enterprise__
- GET /open-api/enterprise/v1/enterprise-balance
- GET /open-api/enterprise/v1/settlement-file-url





