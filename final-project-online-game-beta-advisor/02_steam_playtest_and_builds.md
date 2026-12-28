# Online Game Beta Testing Advisor: Steam Playtest and Beta Builds

**Scope:** A concise summary of public Steamworks documentation. Check the linked Valve pages for current product-specific requirements.

## Steam Playtest app identity
Valve's Steam Playtest uses a **separate associated Playtest appID** tied to the main game. The separate app is intended to let developers gather playtest data while keeping key elements of the main game (such as wishlists and reviews) separate. The playtest signup can appear on the main game's store page.

## Limited versus open signup
Steam Playtest offers **limited signup**, where interested players request access and the developer admits participants in batches, and **open signup**, where requests are accepted automatically. Developers should size and schedule cohorts based on their capacity and test goals. Limited access can help test a smaller group; open signup helps reach a wider pool.

## Playtest access using keys
Steam Playtest can also be distributed with playtest keys. Keys are not a replacement for planning your capacity or eligibility criteria. Always check the up-to-date official key request rules before arranging distribution. Steam Playtest is intended to be free to customers; do not sell Playtest keys.

## Scheduled multiplayer events and notifications
Steam Playtest may run during limited testing windows for multiplayer games. Valve recommends communicating the windows via **Steam Events and Announcements**. Granting access and making a Playtest 'Playable' are distinct actions; Steam does not automatically send players an email solely because the build switches to playable, so explicit scheduling communication matters.

## Ending a Playtest
A developer can change the Playtest to **Not Playable** to end access. Valve recommends setting expectations and communicating with the player community when ending an event. Once the event ends, publish a concise follow-up with what you tested and next steps without promising unconfirmed changes.

## Beta branches
Steamworks also supports **beta branches**, which let developers make separate builds available from the default branch. Branches can be public or password-protected. They are useful for testing patches or supporting separate tester cohorts without replacing the default public build for everyone. In Steam client settings, players can choose an available beta branch.

## When should a team choose which mechanism?
For a separate pre-release test whose access may open and close independently of the main game, investigate Steam Playtest. For testing an alternative build or patch branch for an existing app, investigate Steam beta branches. Exact options vary with account configuration, so confirm details in Steamworks before release.

## Public references
- Valve Steamworks, 'Steam Playtest' — https://partner.steamgames.com/doc/features/playtest
- Valve Steamworks, 'Testing On Steam' — https://partner.steamgames.com/doc/store/testing
- Valve Steamworks, 'Branches (Betas)' — https://partner.steamgames.com/doc/store/application/branches

**Attribution:** Original concise summary of official Valve Steamworks documentation. No Valve text is reproduced as a lengthy excerpt.
