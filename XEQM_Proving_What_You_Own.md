# How to Prove What You Own

A short, practical companion to the breach explainer. You will most likely never need this,
but it is worth knowing how it works. We have also written an internal recovery runbook, so
that if a breach ever happens the steps to protect holders are decided in advance rather than
improvised.

The short version is that you can prove how many coins you control, to anyone, without ever
revealing the key that spends them. The simplest method works right now, and a second one that
proves your whole balance in a single signature is close behind.

## Proving coins you have staked

Staked coins work in your favor here, because your ownership is already written on the chain in
the open, and you can prove it today. When you stake, the service node's registration records
your address and the amount you contributed, and anyone can read that record from the network.
You do not have to generate anything for it to exist.

To show that the recorded contributor address is yours, you sign a short message with it:

```
sign [<account_index>,<address_index>] <filename>
```

and anyone can confirm the signature came from that address with:

```
verify <filename> <address> <signature>
```

That pair, the public on-chain record plus a message signed from your address, is a complete
proof of a staked balance and does not depend on anything else. Your own wallet also lists your
locked stakes with `print_locked_stakes`.

## Proving your whole balance in one proof

Your wallet can also produce a single signed proof that you control at least a given amount,
tied to your address, without exposing your spend key:

```
get_reserve_proof (all|<amount>) [<message>]
```

This one is worth understanding well, because it covers everything you hold that you have not
spent, including coins locked in a service node, so a single proof can stand for your entire
balance rather than only the liquid part. It discloses the specific amounts to whoever checks
it, so only share one when you need to, and a proof stops being valid for a coin once that coin
moves, so generate one while your coins are safe and keep it dated.

The companion step that lets someone else verify a reserve proof is being finalized in the
wallet software. Until that lands, the staked-balance method above is the one to rely on for
proving holdings to others, and you can still generate and keep a dated reserve proof now so you
have it ready when verification is available.

## Why this matters in a breach

If the network ever had to be halted and rolled back to a point before a breach, the rollback
restores everyone's coins directly, because you still hold your own keys. You would not need to
prove anything to be made whole. These proofs matter for the harder case, where recovery means
reissuing balances rather than a clean rollback, and for any audit or dispute along the way. In
that situation a dated proof you already hold, from before any trouble, is the cleanest evidence
there is.

As part of this work we now keep dated, verified snapshots of the chain, retained over time rather
than only the latest. This is already running, with copies held both on our own infrastructure and
in an independent, write-once offsite archive. That gives any recovery a clean, known-good point
from before a breach to restore from. It is a background measure you do not have to do anything
about, and it strengthens the rollback path described above.

One honest limit worth stating plainly. A signed proof is only as trustworthy as the signature
system behind it. For an ordinary software problem that holds, and these proofs are solid. For
the far-off scenario where the cryptography itself is broken, the same break that would let a
thief move coins could also let them forge proofs, so in that one case the authoritative record
is the network's own history from before the break, not an individually generated proof. That is
exactly the scenario our post-quantum work on the roadmap is built to get ahead of.

If you have questions about running any of this, ask in the official channels and we will walk
you through it.
