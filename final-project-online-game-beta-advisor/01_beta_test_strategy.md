# Online Game Beta Testing Advisor: Test Strategy and Goals

**Scope:** General recommendations for a hypothetical online multiplayer game. This document is an original educational planning guide, not a statement of requirements for any specific publisher or game.

## Closed beta versus open beta
A **closed beta** restricts participation to invited, selected, or registered groups. It is useful when the team wants controlled cohorts, a limited support load, and focused feedback on known gameplay or service issues. A **broader/open beta** welcomes substantially more participants and can reveal hardware diversity, networking variation, matchmaking constraints, user onboarding friction, and service behavior at higher concurrency. Access rules still depend on the actual platform and program; a Steam Playtest can use either limited or open signup.

## Server slam versus general beta
A **server slam** is a time-bounded, high-concurrency exercise intended primarily to stress online services. It typically emphasizes login, session creation, matchmaking, game server allocation, reconnection, queues, backend capacity, and incident response rather than comprehensive content feedback. This is a suggested planning distinction rather than an official Steam platform category.

## Define one primary decision for each test
Write a decision statement before recruiting. Example: 'Can the new matchmaking system sustain the intended concurrent traffic without unacceptable failed joins?' Then define the population, test window, test build, instrumentation, pass/fail conditions, responsible owners, and action if it fails. Avoid claiming a test is successful merely because many players participated.

## Suggested sequence for a multiplayer title
1. Internal controlled testing: remove blocking crashes and confirm basic service flows.
2. Closed beta: gather focused usability and balance feedback, confirm cross-region and PC hardware coverage, and measure critical services.
3. Wider/open beta or server slam: test broader real-world conditions and higher concurrency with incident response staffed.
4. Post-test review: compare observed metrics against goals, rank fixes, and decide whether another beta is needed.

## Participation and validity
Peak concurrent users (CCU) and unique players are different. CCU is the number online at the same time; unique players counts distinct participants across a period. Recruitment can be biased toward existing fans; deliberately broaden invitations if the research question needs less engaged users. Compare cohorts carefully, and document when sample sizes are too small for confident conclusions.

## Example metrics, not universal thresholds
Useful metrics include successful logins, matchmaking completion, time to match, match abandonment, backfill success, disconnect/reconnect rates, crash-free sessions, latency, server errors, and subjective difficulty feedback. A team should choose its own targets; this guide specifies **no official minimum pass rate**, target CCU, or shipping requirement.

## Limits of this source
This educational guide contains no actual confidential test telemetry, release dates, player totals, or specific studio go/no-go decisions. If asked for the actual performance of a particular unreleased game, the advisor should state that the information is not in the source documents.

## Public reference
- Valve Steamworks, 'Testing On Steam' — https://partner.steamgames.com/doc/store/testing
- Valve Steamworks, 'Steam Playtest' — https://partner.steamgames.com/doc/features/playtest

**Attribution:** General beta strategy, definitions, and illustrative metrics are original educational recommendations informed by public Steamworks documentation. They are not Valve-defined service-level targets.
