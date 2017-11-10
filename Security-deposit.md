The security model of Bisq requires that both traders pay a **security deposit** when they start a trade.
The security deposit will be fully refunded once the trade is completed. 
Only in case of a dispute the security deposit will be used as payment for the effort of the arbitrator to resolve the dispute. Only the losing party will lose his security deposit, the winning party gets fully refunded his security deposit after the dispute is resolved.
 
The trader who is creating the offer (offerer) needs to fund his local trade wallet with the required amount of funds (security deposit + trading fee + mining fee, if he is the bitcoin buyer also the trade amount).  
That funds are not leaving his local wallet (except the trading fee which is paid at offer creation) but is reserved for the time when another trader will take the offer and the software is going to execute the trade.  
As your client software does not require user interactivity the needed funds to start the trade and do the payment to the 2 of 3 MultiSig deposit address needs to be available.  
The trader who is taking the offer (taker) will pay the required amount of funds at the time when he takes the offer.  
With that moment the trade starts and the payment to the 2 of 3 MultiSig deposit address will be executed.
The security deposit is needed to avoid that one of the traders does not follow the **trade protocol**.  
In the case of the bitcoin buyer the critical moment is when he needs to transfer the Fiat amount to the seller. Without security deposit the buyer has nothing to lose (except the small trading fee), so we need an incentive that he will follow the trade protocol. In case he would not transfer the Fiat amount, the seller can call the arbitrator after the max. trade period is over and the arbitrator will sign togehter with the seller a payout transaction from the 2 of 3 MultiSig deposit address in favor of the seller.  
The arbitrator will get paid by the buyer's security deposit which is then lost for the buyer. That way the buyer has an incentive to follow the trade protocol to not run risk to lose his security deposit.

A similar situation would be at the end of the trade when the seller needs to confirm that he has received the Fiat payment. If he would not follow the trade protocol and does not confirm the receipt, he would also run the risk that his security deposit will get lost and will be used as payment for the arbitrator who will decide in favor of the buyer.

The amount for the security deposit is 0.03 BTC and is independent of the trade amount, as in case of a dispute it is needed as payment for the arbitrator and his required work to resolve a dispute is independent of the trade amount as well.

For more information regarding the security model and the overall concept please check out the [whitepaper](https://bisq.network/docs/exchange/whitepaper).