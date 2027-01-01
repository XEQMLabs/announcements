# EXIOM Community Q&A: Financial Privacy and the Oracle

A member of our Telegram community asked how a regulated company could use EXIOM. How
could it show an auditor what it paid a supplier without also showing its competitors?

They also asked where that leaves XEQM as exchanges and regulators tighten the rules around
privacy coins. Thank you for asking both questions. Here is what we can do today and
what we still have to prove.

## 1. How would a regulated company use EXIOM?

We see two practical uses. A financial institution could use the EXIOM Oracle to check
whether a customer meets a particular requirement while keeping sensitive documents private.
Where local rules permit it, a business could also use XEQM for confidential payments and
account for those payments in its books.

A company might need one of these services without ever needing the other.

## 2. How could a company keep its finances private and still satisfy an auditor?

Take a manufacturer that buys parts from a specialist supplier. The auditor needs to match
a payment to an invoice. A competitor could use the same information to work out who makes
the parts, what they cost and how often the manufacturer orders them.

The approach we are exploring would let the manufacturer keep encrypted records in its own
systems. It could privately give an authorized auditor or regulator the invoice, proof of
payment and any required information about the supplier. The company would remain responsible
for keeping and providing the records required of it.

## 3. Are view keys and selective disclosure planned?

The XEQM wallet already supports view keys. A view key lets someone see incoming payments
without giving them the power to spend. On its own, it gives an auditor an incomplete
picture of outgoing payments.

Selective disclosure means sharing just the evidence needed for a particular review. If an
auditor asks about one invoice, the wallet can already produce a proof for that payment.
For a broader review, we are exploring reports limited to a particular business account or
reporting period. We are still working out how to control that access.

## 4. What stops a company from leaving payments out of a report?

A proof can establish that a payment happened. Ten valid payment proofs cannot tell an
auditor whether there was an eleventh payment.

For a full audit, the first step would be to establish which accounts belong in the review.
The auditor could then compare incoming and outgoing transfers with the company's books,
check opening and closing balances, and investigate discrepancies.

We are also considering a way to detect changes to records after the books close. That
would help an auditor spot a later edit. It would still take reconciliation to discover a
payment missing from the original records.

## 5. Would this give a regulator access to my wallet?

No. The design we are exploring has no network-wide viewing key. If you supply parts to
the manufacturer, its records may identify you and the payment it made to you. Disclosing
that payment would give the reviewer no access to your unrelated transactions or the
balance of your wallet.

## 6. What would the EXIOM Oracle do for a financial institution?

The [EXIOM Oracle](https://github.com/XEQMLabs/whitepaper#10-exiom-oracle) already signs
eligibility results, such as whether an address qualifies under a jurisdiction rule.
Here is one way we could extend that work.

Imagine a fund that can accept only investors who meet certain qualifications. An approved
provider reviews an investor's documents. The fund's application needs to know which
eligibility check the investor passed, who verified it and when the result expires.

The Oracle could provide a signed confirmation of that result. The investor's bank
statements could stay off the public blockchain. The fund would still decide whether to
admit the investor and remain responsible for its own checks.

## 7. What do exchange delistings and tighter regulation mean for XEQM?

Exchange access matters. When [Kraken delisted Monero in the European Economic Area](https://support.kraken.com/articles/support-for-monero-xmr-in-europe),
its customers there lost a route to trade it. Restrictions of that kind could limit where
people can buy, sell or use XEQM.

The details matter for each institution.

- [Japan's Financial Services Agency](https://www.fsa.go.jp/common/law/guide/kaisya/16.pdf#page=11)
  describes rules that bar exchanges from handling assets whose transfers are especially
  difficult to trace unless the audit and financial crime risks are addressed.
- [South Korea's Financial Services Commission](https://www.fsc.go.kr/no010101/75591)
  announced a ban on service providers handling assets that pose a high money laundering
  risk because transaction histories are difficult to establish.
- [Dubai's VARA](https://rulebooks.vara.ae/rulebook/c-prohibited-virtual-assets) prohibits
  the issuance of anonymity-enhanced cryptocurrencies and related virtual asset activities
  within its jurisdiction.
- From July 10, 2027, [EU rules](https://eur-lex.europa.eu/eli/reg/2024/1624/oj/eng)
  prohibit covered institutions from keeping accounts that allow holders to remain anonymous
  or make transactions harder to trace, including through anonymity-enhancing coins.
  See Articles 79 and 90.

Selective disclosure cannot make a prohibited activity permissible. Each proposed use needs
to be assessed under the rules that apply to it.

## 8. Could a firm use the Oracle while continuing to settle payments through its bank?

Yes, that is one of the uses we want to pursue. The fund in our example could use an
eligibility confirmation in its application and continue to receive subscriptions and pay
redemptions through its bank. Its customers would have no need to convert their investment
money into XEQM for that check.

How a firm accesses and pays for an Oracle service is a separate question from how it
moves its customers' money.

## 9. How important is institutional adoption to XEQM Labs?

It is a priority for us. We would like to start by testing two things with the people
who would actually use them.

- Can a fund verify an investor's eligibility without publishing their financial documents?
- Can an auditor verify one supplier payment, then reconcile a full month of activity and
  catch a missing payment without seeing unrelated wallets?

These institutional workflows are proposals. If you work in audit, compliance or financial
operations, we would like to hear what evidence you would need before accepting either
result. Please use a hypothetical example and keep customer information private.

---

*For more on the design of the Oracle, see the [EXIOM Platform Whitepaper](https://xeqmlabs.com/blog/exiom-platform-whitepaper).
For a related guide to proving ownership, see [How to Prove What You Own](./XEQM_Proving_What_You_Own.md).*
