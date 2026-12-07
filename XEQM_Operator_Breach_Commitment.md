# To XEQM Service Node Operators: Breach Response Commitment

We have written a recovery runbook for the unlikely event that XEQM is ever breached, whether by
a software flaw or, much further out, by a break in the cryptography itself. Most of that runbook
is ours to execute. One part is not, and it is the most important part.

XEQM has no single party that can stop or rewrite the chain. The project runs the seed nodes and
roughly half of the service nodes. You, our operators, run the other half. That is a deliberate
strength. It means no single compromised operator, the project included, can force the network to
accept a theft, because the honest majority has to agree to extend the chain. But it has a
consequence worth being honest about. If a breach ever requires halting block production, rolling
the chain back to a safe point, or moving everyone onto a fixed version of the software quickly,
that only works if enough of us act together and act fast. A response the operators do not join
does not hold.

So we are asking for two things.

**First, that you are reachable.** Not every operator is in the current operators group, and in a
breach we cannot afford to be hunting for contacts. We would like a reliable way to reach you out
of band, away from the chain itself, the moment coordination is needed. Please join the operators
group, or at minimum give us a contact that will reach you quickly.

**Second, a standing commitment to coordinate.** Specifically, that if we ever send a verified
breach signal through the agreed channel, you will:

- Stop or hold your service node daemons at the height we identify, so block production pauses
  while the problem is contained.
- Upgrade to the fixed daemon binary we publish before resuming, so the chain does not restart on
  the vulnerable version.
- Resume from the agreed safe point together with the rest of the quorum, rather than extending
  the compromised chain.

We will define the verification method and the signalling channel with you, so that no one can
spoof a breach signal and so you always know a real call is genuinely from us. The whole point is
that this is a coordinated, verifiable decision, not a button any one party can press.

In return, you have our commitment that we maintain the dated chain snapshots that recovery
depends on, that we keep the fixed-binary pipeline ready, and that we never ask for a halt lightly,
because a halt is a serious step that interrupts the whole network.

If you are willing to make this commitment, please reply to confirm and join the group. If you
have concerns about any of it, we would rather hear them now, while there is time to work through
them, than discover them in the middle of an incident.
