# Proposal: distinguish IMAP content identity from JMAP Email identity

Status: proposal for discussion. This document changes no runtime behavior.

## Why this matters

[RFC 8474 section 5.1](https://www.rfc-editor.org/rfc/rfc8474#section-5.1)
allows distinct messages with independently mutable keywords to share one
EMAILID. EMAILID can therefore identify equal immutable content without
identifying one mutable occurrence.

The current proxy uses EMAILID as the JMAP Email ID when available
(JMAP/ImapDB.pm, _msgid_for). Otherwise it hashes the envelope and message
size. The accompanying t/msgid.t asserts that an identical re-upload maps
to the same ID. Neither value by itself distinguishes two independent
copies with equal content. This is a source observation, not a claim that
every supported backend actually produces a collision.

For example, let E1 be in INBOX and let E2 be an independent copy in
Archive. Both may have the same EMAILID while E1 is Seen and E2 is
unread. A JMAP client must be able to change E1 without silently changing
E2. If E1 is expunged and another copy of E2 appears in INBOX before a
sync, matching EMAILID cannot prove the new occurrence is E1.

[RFC 8621 section 2](https://www.rfc-editor.org/rfc/rfc8621#section-2)
requires the ID of the same Email to remain stable when it changes
mailboxes. This creates a second requirement: do not allocate a new ID for
a proven move. A content match alone cannot prove a move.

## Proposed model

Keep separate fields for:

- Backend content identity, such as EMAILID.
- Backend mailbox occurrence, including mailbox identity, UIDVALIDITY,
  and UID, scoped to its lifetime.
- Proxy JMAP Email ID, which identifies one independently mutable Email.
- Authoritative lineage evidence that binds a source occurrence to a
  destination occurrence for a logical move.

Use EMAILID for content verification and candidate lookup, not as
sufficient evidence for JMAP ID reuse. A provider-specific identifier
may qualify as occurrence identity only when that provider documents and
tests its stronger semantics.

For a proxy-initiated native MOVE, record the exact source-to-destination
UIDPLUS/COPYUID mapping, then update the stored occurrence while retaining
the JMAP ID. If the mapping is unavailable, the write outcome is not proved
merely by a successful command return. A separately committed COPY creates
another independently mutable occurrence unless the backend supplies
stronger logical-operation evidence.

For a move by another IMAP client, a polling proxy may see only one
occurrence disappear and another appear. When that observation is also
consistent with an independent delete and copy, do not infer continuity
from EMAILID, equal bytes, Message-ID, or timing. A deployment that
promises stable IDs for external moves needs authoritative source-side
lineage or an explicit exceptional recovery policy. Merely returning
destroy/create in an ambiguous case would describe one possible history,
not establish which history happened.

## Separate write-outcome question

The same evidence discipline applies to APPEND and MOVE replies. A backend
may commit before the proxy receives its tagged success response. A lost
reply must not be classified as definite no-effect solely because success
was not observed. A production-grade bridge needs an execution identity
and durable source-side effect evidence, or must retain an unresolved
outcome and stop conflicting work until it can settle. This proposal
does not claim that the current IMAP protocol path already provides that
recovery contract.

## Tests before changing the ID algorithm

1. Two independent copies share EMAILID but have different flags. JMAP
   exposes separate IDs and changing one does not change the other.
2. Expunge E1 from INBOX, then copy independent E2 with the same EMAILID
   into INBOX before sync. E1 is destroyed and the new occurrence gets a
   fresh ID.
3. Proxy-initiated native MOVE with a complete COPYUID mapping retains
   its JMAP ID, flags, and bytes.
4. An external native MOVE and an independent delete-plus-copy with
   identical content are both exercised. The proxy never claims to
   distinguish them from content alone.
5. APPEND commits, the tagged reply is lost, and the proxy restarts.
   The original attempt is not blindly replayed or reported as definite
   no-effect.

The first two tests can expose the current ID aliasing independently of
the harder external-move and crash-recovery work. This proposal asks
whether the maintainers agree with the occurrence semantics and would
welcome a staged implementation.
