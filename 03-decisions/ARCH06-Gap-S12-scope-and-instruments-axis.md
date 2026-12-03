# ARCH-06 gap (§51.6 BLOCKED): how `scope` and `instruments` constrain authority (§12)

**Status: RECORDED AS BLOCKED under §51.6, 2026-12-03.** Raised by engineering
(§51.3) on the ruling of Hussain, ledger addendum 1542 item 5 (R-CL790-2,
ratified as recommended): *"§12's silence on how scope and instruments
constrain authority is recorded as a §51 gap; authority stays global for now
(G1: existing behaviour stands)."* The repo's dated ledger entry is the record
of the ruling (CLAUDE.md S13 (b) and S12); this note is the raise, not the
ruling. Fault row CL-790 (F203). Research:
`research/R-F203-arch-ratifications.md` sections 11.4 and 13.4 (repo).

## The gap (§51.1(a), SILENT)

§12 lists `scope` and `instruments` among the Authority Envelope's fields, and
names *"new instrument"* as an escalation trigger. It says nothing on how
either constrains an authority class: whether they are one axis or two, and
what a class held for one instrument permits on another.

## What the system does today (measured 2026-12-02, repo)

- `adaptive_apex/governance/authority.py` `AuthorityRequest` carries no scope
  and no instrument, so every resolution is GLOBAL. The module discloses this
  as `SCOPE_AXIS_GAP` (§51.6: *"its absence is disclosed wherever the
  architecture would otherwise be read as complete"*).
- `traded_universe` (`config/system.yaml`) carries BTC-USD and XRP-USD; nothing
  on the authority side sees which one a request concerns.
- The kill switch, legacy item 11's precedent for combining the two, now reads
  VENUE, INSTRUMENT and STRATEGY as three separate scopes per order
  (`runtime/kill_switch.py` `ORDER_SCOPES`, F204 / CL-796), so "one combined
  axis" is broken by its own precedent.
- Legacy 11's blocker #9 (*"no reliable venue/instrument identity to key it
  on"*) is discharged (CP-VENUE-IDENTITY), so an amendment can now be written.

## Why it is BLOCKED, not written (§51.6)

The specification would rest on operating experience that does not exist: no
authority has ever been granted per instrument or per scope, and no stage
above 0 has been entered. Writing the rule now would choose between one axis,
two, or neither on no evidence.

## What would unblock it

The first act that grants authority per instrument or per scope. Until then
authority is GLOBAL (G1: *"Where the architecture is silent, existing behaviour
stands"*), and §51.8 holds: that behaviour is a description of what is, not a
specification of what should be. Whether to commission the amendment is
Hussain's (§51.3).
