# MeshTail changelog

This changelog records changes between publicly available releases of MeshTail, not intermediate development or beta builds. Android and iOS share a release number; platform-specific differences are noted. An entry marked **Unreleased** describes planned changes, not app-store availability.

## 1.3.0 (build 126) — Android released · iOS submitted for review

Compared with the previous publicly available build (1.2.91, build 105). This update includes the changes prepared for 125 plus the corrections below.

- iOS. Apple shows Waiting for Review as of December 30, 2026. Automatic release is selected for all eligible users after approval.
- Android. Google Play released 1.3.0 (126) on December 30, 2026, with a full rollout across all 176 targeted countries and regions.

### Messages and conversations
- On Android, reading a conversation prevents an older grouped notification summary from reappearing after it finishes posting. [#713](https://github.com/meshtailapp/meshtail-issues/issues/713)
- Reading a conversation clears a reaction notification after any pending alert finishes posting. [#718](https://github.com/meshtailapp/meshtail-issues/issues/718)
- Closing a chat menu preserves your place in older messages. Reading through multiple pages now counts the unread messages you saw on earlier pages. [#712](https://github.com/meshtailapp/meshtail-issues/issues/712), [#716](https://github.com/meshtailapp/meshtail-issues/issues/716)
- If an older page fails to load, you can still retry after jumping to the latest message or interrupting the jump. [#712](https://github.com/meshtailapp/meshtail-issues/issues/712), [#716](https://github.com/meshtailapp/meshtail-issues/issues/716)
- More reliable jump-to-latest arrow and unread indicator across direct messages, channels and rooms, including when a message arrives during scrolling. [#709](https://github.com/meshtailapp/meshtail-issues/issues/709)
- Search results open the matching message; improved visible context, search focus, filters and keyboard handling. [#617](https://github.com/meshtailapp/meshtail-issues/issues/617), [#653](https://github.com/meshtailapp/meshtail-issues/issues/653), [#672](https://github.com/meshtailapp/meshtail-issues/issues/672), [#687](https://github.com/meshtailapp/meshtail-issues/issues/687)
- Improved notification navigation and conversation reuse. [#606](https://github.com/meshtailapp/meshtail-issues/issues/606)
- Reply, Copy and Forward are easier to find; improved queued messages, delivery feedback and recovery from damaged history. [#607](https://github.com/meshtailapp/meshtail-issues/issues/607), [#621](https://github.com/meshtailapp/meshtail-issues/issues/621), [#630](https://github.com/meshtailapp/meshtail-issues/issues/630)
- Clearer conversation colours, mute, mention and snooze indicators. [#637](https://github.com/meshtailapp/meshtail-issues/issues/637), [#657](https://github.com/meshtailapp/meshtail-issues/issues/657)
- App icon unread badges: iOS 16 and later with existing badge permission; Android supports notification counts on compatible launchers. Android may display a dot rather than a number. Native icon display remains to be confirmed. [#711](https://github.com/meshtailapp/meshtail-issues/issues/711)

### Connections and reliability
- Improved Bluetooth reconnection, discovery, cancellation and recovery behaviour. [#605](https://github.com/meshtailapp/meshtail-issues/issues/605), [#608](https://github.com/meshtailapp/meshtail-issues/issues/608), [#611](https://github.com/meshtailapp/meshtail-issues/issues/611), [#613](https://github.com/meshtailapp/meshtail-issues/issues/613), [#623](https://github.com/meshtailapp/meshtail-issues/issues/623), [#627](https://github.com/meshtailapp/meshtail-issues/issues/627)
- Better send-status feedback and recovery from interrupted connections; improved disconnected state when automatic reconnect is off. [#601](https://github.com/meshtailapp/meshtail-issues/issues/601), [#614](https://github.com/meshtailapp/meshtail-issues/issues/614), [#583](https://github.com/meshtailapp/meshtail-issues/issues/583)
- Save named Wi-Fi radio connections, retain working endpoints and improve Wi-Fi address validation, cancellation, and connection help. [#597](https://github.com/meshtailapp/meshtail-issues/issues/597), [#600](https://github.com/meshtailapp/meshtail-issues/issues/600), [#684](https://github.com/meshtailapp/meshtail-issues/issues/684)
- Support email is accessible before pairing, with a user-reviewed diagnostic attachment choice; improved editable report drafts when email is unavailable. [#588](https://github.com/meshtailapp/meshtail-issues/issues/588), [#597](https://github.com/meshtailapp/meshtail-issues/issues/597)

### Contacts and network
- In Network → Heard, the list scrolls above the floating Add button so each node’s Add action stays reachable. A search that finds only unsaved nodes now shows those results without a misleading “No matches” panel. [#720](https://github.com/meshtailapp/meshtail-issues/issues/720)
- Preserve the active radio's advertised name and local aliases for other contacts; correct local names and translated labels. [#616](https://github.com/meshtailapp/meshtail-issues/issues/616), [#619](https://github.com/meshtailapp/meshtail-issues/issues/619), [#620](https://github.com/meshtailapp/meshtail-issues/issues/620)
- Simpler first setup: Overwrite oldest defaults on for new installations; existing choices are preserved, and an existing radio set off is not silently changed. [#651](https://github.com/meshtailapp/meshtail-issues/issues/651), [#710](https://github.com/meshtailapp/meshtail-issues/issues/710)
- During first setup, the region choice stays locked while the app saves it. If the save fails, you can edit the choice and try again. [#717](https://github.com/meshtailapp/meshtail-issues/issues/717)
- Smaller Add buttons next to heard nodes; inspect heard nodes before adding, open them in Discover and improve contact selection under filters. [#692](https://github.com/meshtailapp/meshtail-issues/issues/692), [#696](https://github.com/meshtailapp/meshtail-issues/issues/696), [#700](https://github.com/meshtailapp/meshtail-issues/issues/700), [#708](https://github.com/meshtailapp/meshtail-issues/issues/708)
- More reliable contact notes, QR importing and dark-theme QR readability. [#264](https://github.com/meshtailapp/meshtail-issues/issues/264), [#628](https://github.com/meshtailapp/meshtail-issues/issues/628), [#629](https://github.com/meshtailapp/meshtail-issues/issues/629), [#638](https://github.com/meshtailapp/meshtail-issues/issues/638), [#640](https://github.com/meshtailapp/meshtail-issues/issues/640), [#655](https://github.com/meshtailapp/meshtail-issues/issues/655)

### Maps, coverage and Line of Sight
- In German, the captured route warning now explains when a position timestamp is ahead of the phone’s clock.
- Line of Sight keeps the coverage plan’s curvature setting. Long links follow the shortest arc so terrain beside the path is less likely to affect the result. [#721](https://github.com/meshtailapp/meshtail-issues/issues/721), [#724](https://github.com/meshtailapp/meshtail-issues/issues/724)
- The profile chart distinguishes reduced Fresnel clearance from terrain above the direct path. Coverage distinguishes signals below receiver sensitivity from missing terrain. [#722](https://github.com/meshtailapp/meshtail-issues/issues/722)
- Long-range coverage uses faster terrain calculations. Line of Sight can load up to three terrain blocks at a time. Actual loading times depend on the network and cache. [#723](https://github.com/meshtailapp/meshtail-issues/issues/723)
- Improved map grouping, sorting, filtering and offline-map editor. [#622](https://github.com/meshtailapp/meshtail-issues/issues/622), [#641](https://github.com/meshtailapp/meshtail-issues/issues/641), [#650](https://github.com/meshtailapp/meshtail-issues/issues/650), [#685](https://github.com/meshtailapp/meshtail-issues/issues/685), [#686](https://github.com/meshtailapp/meshtail-issues/issues/686)
- Coordinate display choices, direct coordinate entry, Maidenhead grid locators and map search by locator. [#639](https://github.com/meshtailapp/meshtail-issues/issues/639), [#652](https://github.com/meshtailapp/meshtail-issues/issues/652), [#688](https://github.com/meshtailapp/meshtail-issues/issues/688), [#690](https://github.com/meshtailapp/meshtail-issues/issues/690)
- Compare antenna coverage sites with retained reference locations and independent layers; clearer coverage controls, selected units and analysis origin. [#644](https://github.com/meshtailapp/meshtail-issues/issues/644), [#649](https://github.com/meshtailapp/meshtail-issues/issues/649), [#678](https://github.com/meshtailapp/meshtail-issues/issues/678), [#679](https://github.com/meshtailapp/meshtail-issues/issues/679), [#695](https://github.com/meshtailapp/meshtail-issues/issues/695), [#699](https://github.com/meshtailapp/meshtail-issues/issues/699), [#702](https://github.com/meshtailapp/meshtail-issues/issues/702)
- Improved Line of Sight selectors, multi-link comparison and map framing; open Line of Sight from coverage analysis. [#643](https://github.com/meshtailapp/meshtail-issues/issues/643), [#645](https://github.com/meshtailapp/meshtail-issues/issues/645), [#654](https://github.com/meshtailapp/meshtail-issues/issues/654), [#691](https://github.com/meshtailapp/meshtail-issues/issues/691), [#693](https://github.com/meshtailapp/meshtail-issues/issues/693), [#694](https://github.com/meshtailapp/meshtail-issues/issues/694)
- Discover map/list views, grouped markers and cached map tiles; improved survey search, recording controls and focus. [#642](https://github.com/meshtailapp/meshtail-issues/issues/642), [#689](https://github.com/meshtailapp/meshtail-issues/issues/689), [#705](https://github.com/meshtailapp/meshtail-issues/issues/705)

### Settings and tools
- Scrolling back with a mouse wheel in the Companion console keeps your place when a reply arrives. [#719](https://github.com/meshtailapp/meshtail-issues/issues/719)
- The Companion console uses the compact Repeater Admin layout for common actions and keeps the separate device and history controls.
- About shows the licence text on a separate line so it can wrap on small screens. [#715](https://github.com/meshtailapp/meshtail-issues/issues/715)
- Check for MeshTail app updates in your device’s store. The app still shows its installed version and retains the separate radio firmware controls.
- Expanded multilingual Settings search with clearer unavailable-option explanations and direct access to relevant controls. [#618](https://github.com/meshtailapp/meshtail-issues/issues/618), [#636](https://github.com/meshtailapp/meshtail-issues/issues/636), [#647](https://github.com/meshtailapp/meshtail-issues/issues/647), [#648](https://github.com/meshtailapp/meshtail-issues/issues/648), [#682](https://github.com/meshtailapp/meshtail-issues/issues/682), [#683](https://github.com/meshtailapp/meshtail-issues/issues/683)
- Choose a saved region for each channel, or follow the global setting. [#675](https://github.com/meshtailapp/meshtail-issues/issues/675)
- More readable live noise-floor chart, timestamps, gaps and statistics; better temperature/distance units, frequency entry, Console search, activity and RX log filtering. [#596](https://github.com/meshtailapp/meshtail-issues/issues/596), [#656](https://github.com/meshtailapp/meshtail-issues/issues/656), [#658](https://github.com/meshtailapp/meshtail-issues/issues/658), [#660](https://github.com/meshtailapp/meshtail-issues/issues/660), [#661](https://github.com/meshtailapp/meshtail-issues/issues/661), [#680](https://github.com/meshtailapp/meshtail-issues/issues/680)
- Repeater Manager alarm snoozes use the correct local day and device clock format. [#707](https://github.com/meshtailapp/meshtail-issues/issues/707)
- Optional Supporter reminder closes after three seconds rather than eight; all app features remain free. [#576](https://github.com/meshtailapp/meshtail-issues/issues/576)
- Translation, accessibility, keyboard, text scaling and layout improvements throughout all supported languages.

### Release status
Both stores currently offer 1.2.91 (105). The original iPhone send report, OpenHop connection drops, Android notification ordering and native badge display still need device confirmation. Coverage is a planning estimate.

## Build 125 — Unreleased

Superseded by 126. This earlier candidate was never released.

Compared with the previous publicly available build (1.2.91, build 105). These are changes in the current release candidate; availability and the final scope will be confirmed after store review.

### Messages and conversations
- On Android, reading a conversation prevents an older grouped notification summary from reappearing after it finishes posting. [#713](https://github.com/meshtailapp/meshtail-issues/issues/713)
- Reading a conversation clears a reaction notification after any pending alert finishes posting. [#718](https://github.com/meshtailapp/meshtail-issues/issues/718)
- Closing a chat menu preserves your place in older messages. Reading through multiple pages now counts the unread messages you saw on earlier pages. [#712](https://github.com/meshtailapp/meshtail-issues/issues/712), [#716](https://github.com/meshtailapp/meshtail-issues/issues/716)
- If an older page fails to load, you can still retry after jumping to the latest message or interrupting the jump. [#712](https://github.com/meshtailapp/meshtail-issues/issues/712), [#716](https://github.com/meshtailapp/meshtail-issues/issues/716)
- More reliable jump-to-latest arrow and unread indicator across direct messages, channels and rooms, including when a message arrives during scrolling. [#709](https://github.com/meshtailapp/meshtail-issues/issues/709)
- Search results open the matching message; improved visible context, search focus, filters and keyboard handling. [#617](https://github.com/meshtailapp/meshtail-issues/issues/617), [#653](https://github.com/meshtailapp/meshtail-issues/issues/653), [#672](https://github.com/meshtailapp/meshtail-issues/issues/672), [#687](https://github.com/meshtailapp/meshtail-issues/issues/687)
- Improved notification navigation and conversation reuse. [#606](https://github.com/meshtailapp/meshtail-issues/issues/606)
- Reply, Copy and Forward are easier to find; improved queued messages, delivery feedback and recovery from damaged history. [#607](https://github.com/meshtailapp/meshtail-issues/issues/607), [#621](https://github.com/meshtailapp/meshtail-issues/issues/621), [#630](https://github.com/meshtailapp/meshtail-issues/issues/630)
- Clearer conversation colours, mute, mention and snooze indicators. [#637](https://github.com/meshtailapp/meshtail-issues/issues/637), [#657](https://github.com/meshtailapp/meshtail-issues/issues/657)
- App icon unread badges: iOS 16 and later with existing badge permission; Android supports notification counts on compatible launchers. Android may display a dot rather than a number. Native icon display remains to be confirmed. [#711](https://github.com/meshtailapp/meshtail-issues/issues/711)

### Connections and reliability
- Improved Bluetooth reconnection, discovery, cancellation and recovery behaviour. [#605](https://github.com/meshtailapp/meshtail-issues/issues/605), [#608](https://github.com/meshtailapp/meshtail-issues/issues/608), [#611](https://github.com/meshtailapp/meshtail-issues/issues/611), [#613](https://github.com/meshtailapp/meshtail-issues/issues/613), [#623](https://github.com/meshtailapp/meshtail-issues/issues/623), [#627](https://github.com/meshtailapp/meshtail-issues/issues/627)
- Better send-status feedback and recovery from interrupted connections; improved disconnected state when automatic reconnect is off. [#601](https://github.com/meshtailapp/meshtail-issues/issues/601), [#614](https://github.com/meshtailapp/meshtail-issues/issues/614), [#583](https://github.com/meshtailapp/meshtail-issues/issues/583)
- Save named Wi-Fi radio connections, retain working endpoints and improve Wi-Fi address validation, cancellation, and connection help. [#597](https://github.com/meshtailapp/meshtail-issues/issues/597), [#600](https://github.com/meshtailapp/meshtail-issues/issues/600), [#684](https://github.com/meshtailapp/meshtail-issues/issues/684)
- Support email is accessible before pairing, with a user-reviewed diagnostic attachment choice; improved editable report drafts when email is unavailable. [#588](https://github.com/meshtailapp/meshtail-issues/issues/588), [#597](https://github.com/meshtailapp/meshtail-issues/issues/597)

### Contacts and network
- Preserve the active radio's advertised name and local aliases for other contacts; correct local names and translated labels. [#616](https://github.com/meshtailapp/meshtail-issues/issues/616), [#619](https://github.com/meshtailapp/meshtail-issues/issues/619), [#620](https://github.com/meshtailapp/meshtail-issues/issues/620)
- Simpler first setup: Overwrite oldest defaults on for new installations; existing choices are preserved, and an existing radio set off is not silently changed. [#651](https://github.com/meshtailapp/meshtail-issues/issues/651), [#710](https://github.com/meshtailapp/meshtail-issues/issues/710)
- During first setup, the region choice stays locked while the app saves it. If the save fails, you can edit the choice and try again. [#717](https://github.com/meshtailapp/meshtail-issues/issues/717)
- Smaller Add buttons next to heard nodes; inspect heard nodes before adding, open them in Discover and improve contact selection under filters. [#692](https://github.com/meshtailapp/meshtail-issues/issues/692), [#696](https://github.com/meshtailapp/meshtail-issues/issues/696), [#700](https://github.com/meshtailapp/meshtail-issues/issues/700), [#708](https://github.com/meshtailapp/meshtail-issues/issues/708)
- More reliable contact notes, QR importing and dark-theme QR readability. [#264](https://github.com/meshtailapp/meshtail-issues/issues/264), [#628](https://github.com/meshtailapp/meshtail-issues/issues/628), [#629](https://github.com/meshtailapp/meshtail-issues/issues/629), [#638](https://github.com/meshtailapp/meshtail-issues/issues/638), [#640](https://github.com/meshtailapp/meshtail-issues/issues/640), [#655](https://github.com/meshtailapp/meshtail-issues/issues/655)

### Maps, coverage and Line of Sight
- Improved map grouping, sorting, filtering and offline-map editor. [#622](https://github.com/meshtailapp/meshtail-issues/issues/622), [#641](https://github.com/meshtailapp/meshtail-issues/issues/641), [#650](https://github.com/meshtailapp/meshtail-issues/issues/650), [#685](https://github.com/meshtailapp/meshtail-issues/issues/685), [#686](https://github.com/meshtailapp/meshtail-issues/issues/686)
- Coordinate display choices, direct coordinate entry, Maidenhead grid locators and map search by locator. [#639](https://github.com/meshtailapp/meshtail-issues/issues/639), [#652](https://github.com/meshtailapp/meshtail-issues/issues/652), [#688](https://github.com/meshtailapp/meshtail-issues/issues/688), [#690](https://github.com/meshtailapp/meshtail-issues/issues/690)
- Compare antenna coverage sites with retained reference locations and independent layers; clearer coverage controls, selected units and analysis origin. [#644](https://github.com/meshtailapp/meshtail-issues/issues/644), [#649](https://github.com/meshtailapp/meshtail-issues/issues/649), [#678](https://github.com/meshtailapp/meshtail-issues/issues/678), [#679](https://github.com/meshtailapp/meshtail-issues/issues/679), [#695](https://github.com/meshtailapp/meshtail-issues/issues/695), [#699](https://github.com/meshtailapp/meshtail-issues/issues/699), [#702](https://github.com/meshtailapp/meshtail-issues/issues/702)
- Improved Line of Sight selectors, multi-link comparison and map framing; open Line of Sight from coverage analysis. [#643](https://github.com/meshtailapp/meshtail-issues/issues/643), [#645](https://github.com/meshtailapp/meshtail-issues/issues/645), [#654](https://github.com/meshtailapp/meshtail-issues/issues/654), [#691](https://github.com/meshtailapp/meshtail-issues/issues/691), [#693](https://github.com/meshtailapp/meshtail-issues/issues/693), [#694](https://github.com/meshtailapp/meshtail-issues/issues/694)
- Discover map/list views, grouped markers and cached map tiles; improved survey search, recording controls and focus. [#642](https://github.com/meshtailapp/meshtail-issues/issues/642), [#689](https://github.com/meshtailapp/meshtail-issues/issues/689), [#705](https://github.com/meshtailapp/meshtail-issues/issues/705)

### Settings and tools
- Scrolling back with a mouse wheel in the Companion console keeps your place when a reply arrives. [#719](https://github.com/meshtailapp/meshtail-issues/issues/719)
- The Companion console uses the compact Repeater Admin layout for common actions and keeps the separate device and history controls.
- About shows the licence text on a separate line so it can wrap on small screens. [#715](https://github.com/meshtailapp/meshtail-issues/issues/715)
- Check for MeshTail app updates in your device’s store. The app still shows its installed version and retains the separate radio firmware controls.
- Expanded multilingual Settings search with clearer unavailable-option explanations and direct access to relevant controls. [#618](https://github.com/meshtailapp/meshtail-issues/issues/618), [#636](https://github.com/meshtailapp/meshtail-issues/issues/636), [#647](https://github.com/meshtailapp/meshtail-issues/issues/647), [#648](https://github.com/meshtailapp/meshtail-issues/issues/648), [#682](https://github.com/meshtailapp/meshtail-issues/issues/682), [#683](https://github.com/meshtailapp/meshtail-issues/issues/683)
- Select saved regions per channel. [#675](https://github.com/meshtailapp/meshtail-issues/issues/675)
- More readable live noise-floor chart, timestamps, gaps and statistics; better temperature/distance units, frequency entry, Console search, activity and RX log filtering. [#596](https://github.com/meshtailapp/meshtail-issues/issues/596), [#656](https://github.com/meshtailapp/meshtail-issues/issues/656), [#658](https://github.com/meshtailapp/meshtail-issues/issues/658), [#660](https://github.com/meshtailapp/meshtail-issues/issues/660), [#661](https://github.com/meshtailapp/meshtail-issues/issues/661), [#680](https://github.com/meshtailapp/meshtail-issues/issues/680)
- Repeater Manager alarm snoozes use the correct local day and device clock format. [#707](https://github.com/meshtailapp/meshtail-issues/issues/707)
- Optional Supporter reminder closes after three seconds rather than eight; all app features remain free. [#576](https://github.com/meshtailapp/meshtail-issues/issues/576)
- Translation, accessibility, keyboard, text scaling and layout improvements throughout all supported languages.

### Release status
This entry is not a claim that every referenced issue is fully resolved. Hardware-specific connection reports and native badge display still need verification. Store submission and availability dates will be recorded here after confirmation.



