# If XEQM Were Ever Breached, What Happens to Your Coins

A fair question has been going around the community. If XEQM is ever compromised, whether by some future software flaw or by quantum computers down the road, can someone drain the coins in your wallet and the coins you have staked in a service node? We want to answer it plainly, because the honest answer is more reassuring than the fear, and it is different for wallet coins than for staked coins.

## The one idea to hold onto: a stolen key is not a stolen coin

Coins do not move because someone has your keys. They move only when a transaction is accepted and confirmed on the XEQM network. That network is run by the service nodes, and no single party controls it. Stopping it or upgrading it takes the operators acting together. So a breach is not an instant, total loss. It is the start of a race, and it is a race the network is set up to win, because the last step every thief needs is a confirmed transaction, and that transaction has to pass through a chain the operators collectively govern.

## We treat a breach as one of two very different problems

We do not lump every threat together, because the right response is not the same.

The near-term and more likely kind is a software flaw, the sort of bug a clever attacker or an AI code analysis might find in a wallet, the daemon, or the signing code. This is not the underlying mathematics breaking. It is a defect we patch and roll out, the same way we already push updates across the fleet.

The longer-term and more serious kind is a break in the cryptography itself, the scenario people mean when they say quantum. This is years out, it would affect every blockchain built on today's cryptography, not just XEQM, and we are building for it deliberately rather than hoping it stays distant.

## What happens the moment we find out

We will not know the instant a breach begins. We will learn when something surfaces, and some time will pass before then. That gap is exactly why the next part matters.

Once we know, the response fits the breach type, but every path ends at the same chokepoint. The attacker still needs a confirmed transaction, and the service node operators can act together to stop block production and move the network onto an upgraded, fixed version of the software before it continues. No one party can do this alone, and that is by design. The project operates the seed nodes and roughly half of the service nodes, and community operators run the other half, so halting or repairing the chain is a coordinated decision made together. That makes it a serious step rather than a routine button, and it carries a second benefit worth naming, that no single compromised operator can force the network to accept a theft, because the honest majority has to agree to extend the chain.

## Wallet coins and staked coins are not equally exposed

This is the heart of the question, so here is the honest comparison.

Coins in your wallet are liquid. If your keys are compromised, the theft is a single transaction that confirms in minutes and cannot be reversed. Your protection is either to move your coins to safety yourself the moment a threat is known, or for us to freeze the chain before the attacker reaches you. Both are a race against the clock.

Coins staked in a service node are locked. By protocol, on the current network your stake cannot be unlocked for fourteen days. An attacker who steals your keys cannot pull your stake any faster than that, and the attempt to begin the unlock is a public event on the blockchain that starts a fourteen day countdown in full view. In other words, an attack on a staker does not quietly succeed. It announces itself and then waits two weeks, which is close to an ideal window for us to detect it and act, and that protection is automatic, it works even before we have done anything.

There is one more point in a staker's favor that is easy to miss. The keys your service node uses to help run the network are not the keys that control your money. Someone who takes your node's signing keys can disrupt the node, but cannot spend your stake. Only your wallet's spend key can do that, and that key is the one sitting behind the fourteen day lock.

## So who is actually safer

It runs against intuition, but staked coins are the harder ones to lose in a breach. A staker takes on more day-to-day surface for disruption, since a node is a live service on the internet, but less risk of actually losing the principal once a breach is known, because the lock gives both you and us a guaranteed, self-announcing window to respond. Wallet coins carry less surface day to day, but their safety in a breach depends on winning a fast race. If you are staked, the protocol already gives you a head start.

## The long game, and the "harvest now, decrypt later" worry

Here is the part specific to quantum, explained plainly. Everything written to a public blockchain is permanent and public, including the cryptographic keys that protect coins. A future quantum computer could copy today's blockchain and work on breaking those keys years from now. This is true of every public chain, Bitcoin and Monero included, and the clock is already running for all of them. Nobody can un-publish what is already on chain.

Two things protect you anyway. First, even a broken key is useless to a thief until they submit a transaction to the live network, and that is precisely where a coordinated halt or a required post-quantum upgrade stops them. Second, and more important, we are building post-quantum protection now, so that coins can be moved onto keys a quantum computer cannot break before such computers exist. That is a planned, multi-year track on our roadmap, not a scramble after the fact.

## What you can do

Keep your wallet keys and recovery seed safe and offline. That remains your first and best defense against the most likely kind of breach, which is a software flaw rather than a math break. Stay reachable through our official channels, so that if we ever need to coordinate an emergency upgrade you get the instructions quickly. And know that staking does not make your principal easier to steal. On the question you asked, the lock works in your favor.

## The short version

A breach is a race, not an instant loss. The operators, the project and the community together, can halt and upgrade the network to win that race. Wallet coins depend on moving fast. Staked coins come with a built-in fourteen day shield that no attacker can skip and that shows itself the moment anyone tries to use it. We would rather over-prepare for threats that are years away than be caught flat.
