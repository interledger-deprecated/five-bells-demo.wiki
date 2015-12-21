The Interledger Protocol (ILP) allows transactions to occur across networks/ledgers. This pattern can be used to create complex multi-ledger transactions that include the transfer of almost any asset.

The ILP Community Group is exploring a variety of use cases for ILP.

##Payments
The obvious use case for ILP is payments. Wholesale/large-value payments between disparate domestic payments systems are a challenge because the separate domestic networks were not designed to interoperate. Similarly, in retail payments the disconnection between the many large commercial payment networks means payers and payees must both have accounts with the same network in order to transact.

###Wholesale/Large-value Payments

ILP can be used to connect disparate domestic payment networks, effectively bridging any two global banks for direct cross-currency payments.

Using ILP implementations of would use a connector to perform an FX conversion as part of a payment out of a sending bank into a receiving bank in another country.

__Benefits of using ILP:__
 * Transparent costs
 * Competitive FX marketplace
 * Near-real-time payments
 * Traceability

__Known Proof-of-concept Implementations:__  
 None

__Known Product Implementations:__  
 1. [Ripple Cross-Currency Settlement Solutions](https://ripple.com)

###Retail Payments

In retail payments the value of ILP is less about facilitating cross-currency transactions (although this is still important) and more about allowing payers and payees to hold unrelated and unconnected payment instruments and still make a payment.

####P2P Remittances

Predominantly cross-border, P2P remittances are notoriously expensive. ILP could facilitate a more competitive market-place for remittances where the sender is able to fund the transaction from any source (bank account, mobile wallet, deposit at an agent) and the receiver is able to also receive the funds into any account/wallet.

__Benefits of using ILP:__
 * Lower costs
 * Competitive FX
 * Near-real-time settlement into receiving account
 * Sender and receiver don't need to be on the same network

__Known Proof-of-concept Implementations:__  
 None

__Known Product Implementations:__  
 None

####Micropayments

Micropayments are payments of very small denominations. These payments are usually unaffordable as the small amount is not worth transferring given the transaction costs. While a number of extremely low cost payment schemes (such as crypto-currency based networks) have emerged that make micropayments viable these schemes are not widely used by end-users and therefor have struggled to gain adoption.

ILP has the potential to provide these schemes with "last mile" connectivity and make micropayment viable enabling new business models to emerge on the Web

__Benefits of using ILP:__  
 * Lower costs as a result of competitive transaction processing environment
 * Sender and receiver don't need to be on the same network

__Known Proof-of-concept Implementations:__  
 None

__Known Product Implementations:__  
 None

####e-commerce

e-commerce today is tied to a small set of payment methods and requires that both buyer and merchant have a common payment instrument resulting in "nascar" payment pages littered with scheme logos and complicating the checkout experience.

With ILP users and merchants would be able to transact even if they don't carry a common payment instrument and the transaction fees would be determined by a competitive market of connectors meaning they will be pushed down by market forces.

ILP, in conjunction with the work being done in the [Web Payments WG](https://www.w3.org/payments/WG/), would deliver a seamless checkout experience for buyers that guarantees merchants payments will be processed at the lowest possible cost.

__Benefits of using ILP:__  
 * Lower costs as a result of competitive transaction processing environment
 * Sender and receiver don't need to be on the same network
 * Simpler buyer experience

__Known Proof-of-concept Implementations:__  
 None

__Known Product Implementations:__  
 None