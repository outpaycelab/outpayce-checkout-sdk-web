# Outpayce Checkout SDK - Release Notes
### 7.4.0 - Supported until May 2027
- Added new logo for CIB, Algerie Poste.
- **PayPal SDK Integration**: Added support of PayPal payment through PayPal SDK for an integrated (no redirection) experience. The SDK now provides `createPayPalButton()` and `createPayPalPayLaterButton()` methods that return PayPal and Pay Later button elements. Each button is created independently based on their eligibility. Pay Later messaging is also possible via the `createPayPalMessages(options?)` method, which returns a promotional financing element to display to buyers.

### 7.3.1 - Supported until May 2027
- Added new vendor logo for Alipay+.
- Small 3DS Direct api enhancements

### 7.3.0 - Supported until May 2027
- **Cybersource 3DS Direct API**: Due to Cybersource new domain migration. All Cybersource Direct API users must migrate to this SDK version or a later one.
- Added new vendor logo for Mercado Pago.
- **onError Callback Enhancement**: Enhances the `onError` callback with a new `errorTrace` array (error code, owner, and description) to provide clearer, more consistent payment failure messages. Please contact your payment implementation team to enable it.

### 7.2.0 - Supported until May 2027
- **Google Pay Price Breakdown**: The Google Pay `paymentRequest` option now supports `displayItems` and `totalPriceLabel`, allowing integrators to display a price breakdown (e.g. line items, taxes, discounts) and a custom total label on the Google Pay Payment Sheet. Refer to the SDK Userguide for more details.
- Added the possibility to customize the digit at which the bin call is triggered when entering a card - Contact our payment implementation team to enable it.
- Introduced shadow partner for fraud via the `shadowPartner` profile setting, supporting two fraud scripts that share the same session ID (currently limited to Riskified).

### 7.1.0 - Supported until May 2027
- Updated MTN logo.
- Fixed minor bug that invalidates the credit card form when a billing address is entered and a payment fails, followed by a page refresh.

### 7.0.1 - Supported until May 2027
- Fix minor bug about displaying error message

### 7.0.0 - Supported until May 2027
- Added new vendor logo for octopus.
- Migrated to Angular 21
- **FPX Bank Selection**: Added bank selection dropdown for FPX payments with bank logos.

### 6.3.0 - Supported until 21 Nov 2026
- Improved error reporting when the `ppid` has expired before the SDK could load: the `onError` callback now returns `errorType: "SessionTimeout"` (with `nextAction: "Reset"`) instead of the generic `Unexpected`, making it easier to distinguish expired sessions from real failures.
- Apple Pay can now supports Multi Currency Pricing (MCP). This feature requires a configuration - Contact our payment implementation team to enable it. Integrators to check `isMcpEnabled` field of the payment method in the `onReady` callback to check if it can be proposed.

### 6.2.0 - Supported until 21 Nov 2026
- Introduced new SDK option `iframeStyle/fontUrl` which now allows custom fonts to be used in iframe fields. In order to work, font domain must be whitelisted on our side (contact your payment implementation team).
- Introduced a widget for Tabby along with support for future widgets configured via `WidgetManagement` in the profile manager.
- Added new vendor logo for Jaywan.

### 6.1.1 - Supported until 21 Nov 2026
- **3DS ACI Support**: Added support for ACI 3D Secure authentication provider.
- Added new vendor logo for handsin.

### 6.1.0 - Supported until 21 Nov 2026
- Introduced new SDK option `currencyDisplayFormat` which will control the appearance of currency.
- Introduced `CheckoutUIHandler` functionality to control the display of `saveMyCard` toggle element and `billingAddress` section of `creditcard` MOPs.
- Enhanced accessibility across payment forms with improved labels and descriptions, keyboard navigation support, and screen reader compatibility.
- Added definition of Maya payment method. This is replacing the PayMaya payment method following PayMaya's rebranding. If you were using the AmopPaymaya in an older SDK version, please use AmopMaya from this SDK version onward.
- Added new vendor logos for Sctinstant, QR Code, GhQR, PSE, Iris Payments, M-Pesa, PesaLink, Tingg, and Wave.
- Updated iDeal logo following rebranding.
- Added support of new Fraud partner Riskified

### 6.0.0 - Supported until 21 Nov 2026
- Migrated to angular 20
- Added new vendor logo for Tabby.

### 5.8.0 - Supported until 19 May 2026
- Added new vendor logo for MVola.

### 5.7.0 - Supported until 19 May 2026
- `createApplePayButton()` and `createGooglePayButton()` will now by default use the sdk language passed at initialisation. It can still be changed at call time through function parameters (cf userguide).
- Updated Songbird JavaScript solution to comply with PCI DSS v.4 requirements as per Cardinal guidelines
- Added support for all flavours of Google Pay (Crypto3DS + PAN_ONLY transactions)

### 5.6.3 - Supported until 19 May 2026
- Added new vendor logo for Tamara.

### 5.6.2 - Supported until 19 May 2026
- Fix ApplePay Button Creation issue: Load the applepayjs for all scenarios when applepay is an eligible MOP.

### 5.6.1 - Supported until 19 May 2026 - Deprecated due to a bug on ApplePay - Please use 5.6.2
- Making apple pay on non-safari browsers enhancement configurable via the profile manager configurations.

### 5.6.0 - Supported until 19 May 2026 - Deprecated due to a bug on ApplePay - Please use 5.6.2
- Support Apple Pay on non-safari browsers
- **Enhanced Apple Pay Integration**: Added `createApplePayButton()` method to the Core SDK orchestrator, allowing direct creation of Apple Pay buttons without requiring Angular-specific components
- New Logos Added:
  - Payment Method: Fawry, STC Pay, TRU, ThaiQR
  - Added new vendor logo for Thai QR

### 5.5.1 - Supported until 19 May 2026
- Fix Minor bug for closing 3ds v2 direct api challenge iframe

### 5.5.0 - Supported until 19 May 2026
- **Enhanced Google Pay Integration**: Added `createGooglePayButton()` method to the Core SDK orchestrator, allowing direct creation of Google Pay buttons without requiring Angular-specific components
- New Logos Added:
  - Payment Method: Benefit, Meeza, Naps, Omannet, Online bank transfer, SiD, Thunes Bank Transfer, Thunes Gift Card , InstallmentPayment, UPI QR

### 5.4.1 - Supported until 19 May 2026
- Fixed GooglePay integration: read merchantId from the profile and send it to Google in  production environment

### 5.4.0 - Supported until 19 May 2026
- Added support for PayNow and PayTo payment methods

### 5.3.1 - Supported until 19 May 2026
- Sanitize miles data received to avoid exception in case of missing information

### 5.3.0 - Supported until 19 May 2026
- Apple Pay Enhancements: Convey billingContact information when provided
- Fix miles UI component inconsistent behaviour in case of low value ranks
- Added translation for Icelandic language support
- Added support for Google Pay (Crypto3DS only transactions)

### 5.2.0 - Supported until 19 May 2026
- Apple Pay Enhancements: Enabled multiple modes of payment with Apple Pay.
- Fix Wallet not working when no decimals provided
- New Logos Added:
  - Vendor Card: CMI
  - Payment Method: Klarna (rebranding)

### 5.1.0 - Supported until 19 May 2026
- **3DS Direct API Support**: Added support for Cardinal Commerce Direct API mode.
- New Logos Added:
  - Vendor Card: Jalcard
  - Payment Methods: mybank
- Fix major MCP issue: Selected currency was not conveyed at authorization (issue introduced in version 3.2.3)

### 5.0.1 - Supported until 19 May 2026
- Fix input fields color

### 5.0.0 - Supported until 19 May 2026
- Migrated to angular 19
- Wallet Login Page: The wallet login page is now controlled by SDK Option showWalletLoginScreen.
  - Added the ability for SDK user to set Wallet Information like accountnumber,balance and pin through a helper function.
- Enhanced onError callback to support Wallet related errors.
- Enhanced Action `travelcredit` by retrieving the details of wallet via just the account number.

### 4.9.0 - Supported until 15 May 2025
- Minor Internal Improvements

### 4.8.0 - Supported until 15 May 2025
- Billing Address Collection Restriction: Introduced the `billingAddressExclusionsByBIN` SDK option, allowing the exclusion of billing address collection for specific countries based on the credit card’s BIN issuance country.

### 4.7.0 - Supported until 15 May 2025
- New Logos Added:
  - Payment Methods: qr , mobilebanking, installment, ewallet  payment

### 4.6.0 - Supported until 15 May 2025
- Added  `cardholderNameRegex` option

### 4.5.0 - Supported until 15 May 2025
- Improved wallet and miles layout, spacing and typography
- Adapted setLoyalty helper function to work with miles
- Added useHelperFunctionForMiles option
- expiryDate display is now configurable (based on configuration)
- CVV length can now be taken from Cobadge card (based on configuration)
- Automatic removal of duplicates from provided list of preferredCountryCodes
- New Logos Added: Korean AMOP, EMIS, SEMIS

### 4.4.1 - Supported until 15 May 2025
- New Logos Added:
  - Payment Methods: Oney, Wafacash, Fatourati

### 4.4.0 - Supported until 15 May 2025
- Added the ability for users to customize URLs for better connectivity and flexibility with the checkout system.
- Added New Payment Method:
  - South Korean Payment Methods
- New Logos Added:
  - Payment Methods: Airtel, MTN, Paga, T Money, Tigo Cash, UBA, Vodafone.

### 4.3.1 - Supported until 15 May 2025
- Fix some bugs on contact form :
  - Prefilled phone number was not correctly validated.
  - Some countries phone formats were erroneously validated.

### 4.3.0 - Deprecated due to a bug on contact form - Please use 4.3.1
- New Logos Added:
  - Payment Methods: OSB, FPS, CliQ, GIP, Pix.
- Contact-Form Enhancements:
  - Added support for prefered countries.

### 4.2.0 - Deprecated due to a bug on contact form - Please use 4.3.1

- Wallet Login Enhancement: The wallet login page is now bypassed if account information is already available in the load response.
- Wallet Account Details: The `showWalletAccountDetails` option has been added, enabling the display of wallet information post user login.
- Contact-Form Enhancements:
  - Autocomplete for Country Code: Filter country codes by country name or code.
  - Dynamic Phone Number Validation: Implemented a length validation mechanism for phone numbers that dynamically adjusts based on the selected country code.
  - Optimized Input: Automatically removes phone indicator if already entered and country code is selected.
  - Auto-Select Country Code: The country code field now auto-populates based on the prefilled phone number.
- UI Adjustments
  - Wallet Component:
    - Updated the Wallet Component by removing the Amount field, apply button, title, and subtitle, and refining the remaining UI fields.
- CardBinCheck Enhancements:
  - Extended BIN Support: Enhanced `CardBinCheck` Reply and `OnChange` Callback to accommodate 7 and 8 digit BINs. The `bin` field will continue to hold 6 digits, while the `extendedBin` field will now support 7 or 8 digit BINs, if applicable.
- New Logos Added:
  - Payment Methods: Uplift, Alma, Amazon Pay, Cartes Bancaires, Cheque Vacances, Clearpay, Riverty, Flexpay.
- Bug Fixes:
  - Split Payment: Rectified a previously existing issue that hindered the proper functioning of split payments when using two prefilled cards.
- Language Support:
  - Slovak Translation: Added support for the Slovak language.

### 4.1.1 - Supported until 15 May 2025

- Fix QRPh logo not displayed

### 4.1.0 - Deprecated due to QRPh logo not displayed - Please use 4.1.1

- Added `billingAddressOrder` as SDK option
- Replaced the instaPay AMOP logo with the one of QRPh
- Replaced InstaPay Amop label name by QRPh

### 4.0.0 - Supported until 15 May 2025

- Migration to Angular 17
- Migration to Material 17 with official Material Design Components for Web (MDC).
    <https://material.angular.io/guide/mdc-migration>
    <https://github.com/material-components/material-components-web>
- Removal of `standard` in `matAppearance`
- List of mop is now a `mat-selection-list` and not a `mat-radio-group`
- Added new Payment Method `PayByLink`
- Added news logos : bizum, duitnow, instapay and orange money
- Add Korean translation for missing cities

### 3.2.5 - Supported until 08 Nov 2024

- Added news logos : bizum, duitnow, instapay and orange money

### 3.2.4 - Supported until 08 Nov 2024

- Fixing the path to serve test static resources

### 3.2.3 - Supported until 08 Nov 2024

- bug fix on payment page is getting freeze when the length of email is more than 30 characters.

### 3.2.2 - Deprecated due to email bug - Please use 3.2.3

- fix bad import on previous version

### 3.2.1 - Deprecated due to email bug - Please use 3.2.3

- fix bad import on previous version

### 3.2.0 - Deprecated due to email bug - Please use 3.2.3

- Introduced new option in SDK `emitcontactformdetails`.If it set to `true`, the onReady and onChange callbacks will be enriched with contact form details information.
- Added new `contactForm`.Only present if `emitContactFormDetails` set to true (and contactDetails set to true in the profile manager mop-config) with the following properties (or Null if not filled or irrelevant):
  - `email`: String.
  - `phone`: String.
- Based on the emailconfig and phoneconfig the contact Detail fields should appear in the contactForm. Email and phone configuration should be done in the profile manager phone config.
- new urls for checkout sdk static files
- Introduced a new action `prepare`. This action streamlines the prepayment process by fetching obfees and installment plans (if applicable) in a single call.
- The card form component has been updated to utilize the new `prepare` action. As a result, it no longer uses the separate `obfees`and `installments` actions.
- Adding logo for Amop Blik, Przelewy24, StripeRedirect
- Added new error messages for wallet

### 3.1.0

#### Supported until 08 Nov 2024

- perform 3DS for highest amount card in multi-card payments
- Added new field `walletForm` to `PaymentMethodStatus`
- Added `maxOccurences` field for each mop in the onReady callback
- Wallet component is changed into an Input instead of a Slider
- Added a new component `miles-form` which provides the slider functionality to the end user. Using this functionality allows the user to slide to a certain miles rank and pay the equivalent amount of cash.
- Added a new field `rewardForm`, which contains two optional fields `rewardPointsUsed` and `equivalentAmount`, to the `PaymentMethodStatus`.
- Added `lastDigits` field in the `CardFormDetails`

### 3.0.5

#### Supported until 08 Nov 2024

- Fix konbini7-11 and konbini-conv amops type name

### 3.0.4

#### Supported until 08 Nov 2024

- Trustly logo updated

### 3.0.3

#### Supported until 08 Nov 2024

- bug fix on AMOP vnPay logo name

### 3.0.2

#### Supported until 08 Nov 2024

- add konbini-all and konbini-7-11 logos for VN

### 3.0.1

#### Supported until 08 Nov 2024

- Only pass necessary actionTokens to `delegateServerCall` in `ValidateFop` flavor

### 3.0.0

#### Supported until 08 Nov 2024

- Added split payment options when `mopSelectionInSdk` is false. Restrictions apply, please check with your implementation point of contact.
- `onChange` callback is now deprecated. Please migrate to `onPaymentMethodsChange` to support latest capabilities.
- `setLoyalty` added new helper function to pass the QBRPoints informations for payment that includes QBRPoints.
- Multi Currency Pricing offers are now available in `onReady` callback via `paymentDetails.mcpOffers`.
- Added translation for Polish, Turkish, Danish, Ukrainian, Bulgarian, Slovenian and Portuguese-Brazilian language support.
- Added `maskCVV` option to mask/hide user's input in CVV field.
- Added `isTokenInvalid` error when prefilled card does not have bin information.

### Migration from version 2.6.0 to 3.0.0

In SDK version 3.0.0, if you are are handling payment methods selection in your page, the process has been updated.
`checkout.create(containerId, mopId)` now returns a string representing the `componentId` of the payment payment method.

```Javascript
// - `container` can be either a String containing a HTML id or a HTMLElement
// - `mop` can be any element of the `mopsList` sent in `onReady` callback
const componentId =  await checkout.create(container, mop.id);
```

The returned componentId is crucial for further interactions with the component. When a payment method is selected, you should ensure its component is displayed. Instead of using `AmadeusCheckout.selectMop(mopId)`, you now call `checkout.selectMopComponent(selectedComponentId)` to get the right status updates. If another payment method is chosen, you can simply call `AmadeusCheckout.selectMopComponent(componentId)` again.

Version 3.0.0 also introduce support for multiple Methods of Payment via the helper function `AmadeusCheckout.selectMopComponents(mopSelections)` described below:

Parameters:

- `mopSelections`: Array. Array of objects, containing the following properties:
  - `componentId`: String.  Id of the payment method component.
  - `amount`: String. Amount used for the selected payment method. This property is optional (full amount considered if not present). We strongly advise to always provide it in case of multiple method of payments.

It is important to note that a debounce timer of 300ms has been added to the `selectMopComponents` function to reduce server calls.

Lastly, the `onChange` callback is now obsolete and should be replaced by `onPaymentMethodsChange`.

### 2.7.6

#### Supported until 08 Nov 2024

- Trustly logo updated

### 2.7.5

#### Supported until 08 Nov 2024

- Deliver stable 2.7.5 with userguide hyperlink update

### 2.7.4

#### Supported until 08 Nov 2024

- Adding logo for AMOP konbini7-11 and konbini-conv

### 2.7.3

- Only pass necessary actionTokens to `delegateServerCall` in `ValidateFop` flavor

### 2.7.2

#### Supported until 08 Nov 2024

- Add an option `forceChangeDetection` to force change detection on CVV and PAN field.

### 2.7.1

#### Supported until 08 Nov 2024

- Optimize SEPA logo

### 2.7.0

#### Supported until 08 Nov 2024

- Adding logo for Amop SEPA

### 2.6.0

#### Supported until 08 Nov 2024

- Upgrade to Angular 16

### 2.5.7 - Deprecated

- Fix to add catalan to supported langage

### 2.5.6 - Deprecated

- Added translation for Catalan language support

### 2.5.5 - Deprecated

- Added selected installment plan details in onChange callback

### 2.5.4 - Deprecated

- Added definition of Google Pay and Multibanco payment methods

### 2.5.3 - Deprecated

- Added definition of Napas Pay Now, KCP and Shopee Pay payment methods

### 2.5.2 - Deprecated

- Added definition of Napas payment methods

### 2.5.1 - Deprecated

- Added definition of Momo, VNPay, and VietQr payment methods

### 2.5.0 - Deprecated

- Improved accessibility

### 2.4.0 - Deprecated

- Added BIN information for prefilled cards in `onReady()` callback
- Added merchant vendor code mapping information in `onReady()` callback
- Added the possibility to configure the display of cardholderName through vendor configuration
- Added `collectBillingAddressForCountries` option

### 2.3.0 - Deprecated

- Added support of new Accertify Data Collector

### 2.2.0 - Deprecated

- Added support of alternative payment methods with parameters
- Added definition of LINE Pay payment method
- Updated billing address fields length
- Improved shadow DOM support
- Fixed minor bug on zipcode verification
- Fixed a bug preventing 2 card forms to work in a same session

### 2.1.1 - Deprecated

- Fixed a bug preventing the proper error handling of `delegateServerCall`

### 2.1.0 - Deprecated

- Added zipcode verification with a regular expression for each country
- Added definition of valU payment method

### 2.0.0 - Deprecated

- Breaking change: Updated callbacks to support payments with several methods
- Added currency conversion support
- Added support for Apple Pay on the Web
- Added translations for HU and AR languages
- Fixed minor bugs

### 1.10.9 - Deprecated

- Added `deniedCardIssuingCountries` option

### 1.10.8 - Deprecated

- Added `externalId` and `payMerchantReference` properties in `onSuccess()` callback

### 1.10.7 - Deprecated

- Added translations for CS language

### 1.10.6 - Deprecated

- Added definitions of PostFinance payment methods
- Added translations for NL language
- Fixed minor translation issues

### 1.10.5 - Deprecated

- Added a help tooltip on cardholder name field
- Updated cardholder name field to prevent special characters, and set its maximum length from 50 to 26 characters

### 1.10.4 - Deprecated

- Fixed a bug related to 3DSv2

### 1.10.3 - Deprecated

- Added macrolanguages support (`no` language is interpreted as `nb`, `zh` as `zh-Hans`)

### 1.10.2 - Deprecated

- Fixed a bug preventing the usage of `collectCardholderName` and `collectCardExpiryDate` options

### 1.10.1 - Deprecated

- Added definition of ShopBack payment method

### 1.10.0 - Deprecated

- Added support of prefilled payment cards
- Added support of cobadged payment cards
- Added the possibility to configure the display of CVV (mandatory or not, displayed or not, length) through configuration
- Added `showSaveCardToggle` and `preferredCountryCodes` options
- Added `hasInstallments` and `needUserInput` flags to payment method objects
- Added `details` inside `cardBin` object to provide detailed card information
- Added definitions of IataPay and Vipps payment methods
- Added logo for Carte Bancaire vendor
- Updated Klarna logo
- Fixed minor bugs

### 1.9.0 - Deprecated

- Updated installment panel to be displayed before billing address
- Added textAlign option to form fields iframes
- Added states support
- Added definitions of EMI, InternetBanking, Wallet, UPI payment methods
- Bug fix: Fixed a bug that may occur when third party cookies are deactivated

### 1.8.0 - Deprecated

- Breaking change: Dropped compatibility with IE11 and Edge Legacy <= 44
- Added installments support on payment card form component
- Added definitions of Giropay, Hoolah, Konbini, RuPay payment methods
- Added translations for EL, RU, RO languages

### 1.7.0 - Deprecated

- Added contact details
- Added support of vendors with no CVV or optional CVV
- Updated BIN check to use 8 digits instead of 6

### 1.6.0 - Deprecated

- Improved Accessibility
- Added definitions of EPS, Trustly payment methods
- Added logo for Mada card vendor
- Added `displayPlaceholder` parameter
- Improved handling of user cancellation
- Fixed a bug with web redirections in delegation flow

### 1.5.0 - Deprecated

- Added translations for PT language
- Updated `container` parameter to also accept HTMLElements
- Fixed bug related to shadow dom usage in host application
- Fixed various bugs

### 1.4.0 - Deprecated

- Added definitions of BillEase, GCash, Interac, Mada, PayMaya and Online Banking payment methods
- Added an alternative CSS file (`sdk-no-material.css`) for Angular Material based applications
- Improved CSS encapsulation

### 1.3.0 - Deprecated

- Added `delegateServerCall()` callback
- Added definitions of Humm and FNPL payment methods
- Added support of extra environements
- Fixed various bugs

### 1.2.0 - Deprecated

- Added extra information to `onSuccess()` callback: fees and payment references
- Added a new option to deactivate cardholder name collection
- Added `displayableName` property to alternative payment methods
- Added translations for ID, JA, KO, MS, TH and VI languages
- Updated default responsiveness of payment card form component
- Updated card expiry field type to display digital keyboard on mobile
- Fixed various bugs

### 1.1.0 - Deprecated

- `mount()` function renamed to `start()`
- Added support of fingerprints and 3DSv2
- Added `isLoading` flag in `onChange()` callback
- Added `create()` function to dynamically create components for a given payment method
- Added `getIconUrl()` function to retrieve payment method logos
- Fixed various bugs

### 1.0.0 - Deprecated

- Initial stable version
