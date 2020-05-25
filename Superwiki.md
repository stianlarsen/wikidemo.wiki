## Documentation
Confluence page - https://confluence.elkjop.com/display/CMS/ITDS.Payments

## Runtime status 

Prod (3.1.3 - Since 2020-05-04 22:31:31 )Test  
Dev 

## Activity status

## Source status



## Relevant (non-ITDS) people
Armen Kirakosyan - <armen.kirakosyan@elkjop.no> (payment architect, ITRS, consultant)
Marius Rødde - <marius.rodde@elkjop.no> (head of finance development)
Amund Ellensønn Hol - <amundho@elkjop.no> (digital business developer)

## Relevant ITDS people
Marcus B
Martin WL
Jon-Anders

## Services
- ITDS.Payments.PaymentsService - Processes all incoming calls from the salessystems and SAP
- ITDS.Payments.<psp>IntegrationService - Handles all direct integration towards/from PSP XYZ
- ITDS.Payments.NotificationService - Forwards notifications from the integration services to SAP and Salessystems.


## Terminology

|Term|Meaning|
|--|--|
|PSP|Payment service provider (Adyen, Payex, Santander, etc.)|
|PSP Reference|A PSP's reference/ID to a transaction (payment or modification)|
|Modification|A capture, refund, cancel or adjust operation|
|Authorize|Usually the starting phase of a new payment. When a payment is authorize it means the amount is reserved on the customers card|
|Capture|This command captures(withdraws) an amount that has been authorized(reserved). This amount can be the full amount that was authorized or just a partial amount (some PSPs).|
|Cancel|This command cancels (voids) an authorized (reserved) amount on a payment. This will cancel all remaining authorized amount. It's not possible to cancel a captured amount, but it is usually possible to cancel a partially captured payment.|
|Refund|This command refunds (returns) an amount that has been captured. This amount can be the full amount that was captured or just a partial amount. Not all payment types support partial refund.|
|Adjust|This command extends the duration an authorization is valid for.|
|Merchant|In a payment there are multiple participants, the customer, the merchant, the payment provider and certain aquirers (issuing banks, etc.). The merchant in this equation is Elkjøp.|
|MerchantId|Elkjøp has several merchant account IDs with the different PSPs, usually one per country and one per franchise store. These IDs are determined by the PSPs and are different between the PSPs (e.g. elkjop.no might be ElkjopECOM towards Adyen and 7916471 towards Payex|
|MerchantReference|MerchantReference or MerchantTransactionReference is the merchant's reference to a payment in the PSPs system. This is usually provided by SAP or the salessytem in our context|
|Direct capture/auto-capture/pruchase/sale|These are all terms used to refer to an authorize operation where the amount authorized is automatically captured, either immediately or after a certain delay|
|Callback/Notification|In this context it means a status update, usually a webhook, from a PSPs on the payment. Either the payment as a whole or the status of an operation on that payment|