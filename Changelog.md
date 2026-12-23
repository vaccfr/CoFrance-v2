# CoFrance v2.4.1 Changelog

### Improvements
- Updated server detection SDK version
- 
### Fixes
- Fixed tag release not minimizing tag when "unconcerned tag minimized" option was enabled
- Fixed Observers popup access in live and sweatbox sessions
- Fixed tag values no updating on "Assumed as" flights tag in sweatbox


# CoFrance v2.4.0 Changelog

> [!WARNING]
> From v2.4.0 onward, plugin is strictly compatible with EuroScope v3.2.13 and v3.2.14

### Improvements
- SID, STAR and TRANS popups now list procedures alphabetically and open centered on the current one
- RGB values inside Range rings window are now scrollable
- Map window now opens to correct folder based on connected callsign
- CoFrance popups now control pseudo pilots behavior when connected in sweatbox
- Middle click in Man Trf popup allows to preselect next sector
- HOP in ASPD and AHDG popups now also works from the tracking sector: it proposes the speed/heading to the next sector, who accepts (left click on coordination field, or picking the same value) or refuses (right click)
- Tag positions are now kept per radar screen and per inset window: moving a tag in one ASR or inset no longer moves it everywhere else
- Holding list now only auto-opens if relevant for current sector
- Improved radar display performance with many aircraft on screen, especially while hovering or dragging tags
- Reduced CPU usage in many cases (when drawing aircraft tags, waypoint and departure lists with many aircraft connected, tag anti-overlap in busy sectors, tag drawing, many flight plan updates, hovering the CFL popup list, moving the mouse over the radar, intention codes and flight filters on every radar update,  tag hover detection, medium-term conflict detection, ETA predictions and the QDM/SEP tools
- The hover SEP is now pinned with the left or right Alt key instead of Caps Lock
- Pinned hover SEP now draw QDM and SEP lines, each can be hidden using right click on it
- Modify SFPL window OK button is now disabled when not connected as a controller
- Direct-to and heading clearances no longer send holding clear messages to other controllers when the aircraft was not holding
- A reconnecting aircraft is only restored (re-tracked with its previous clearances) when it is near where it disconnected; another pilot reusing the callsign now appears as a new flight
- CPDLC clearances are now sent to the pilot immediately instead of up to 5 seconds later
- Faster and safer EuroScope shutdown and plugin unload
- A map file saved with an error (or caught half-written) no longer makes all maps disappear: the current maps are kept until the file loads correctly
- Settings profiles and saved views can no longer be lost if EuroScope crashes while saving, or when views.json could not be read at startup
- Lists now sort flight level columns numerically (FL90 before FL350), and sorting the departure list can no longer crash EuroScope
- Aircraft appear much faster after connecting on a busy network
- Contextual filter now stays on until the wheel is released even if the mouse leaves the field
- While contextual filter is enabled cursor becomes a funnel and a tooltip is shown with the filtering values
- Optimized performance: lighter route drawing, flight-plan updates and holding list checks
- Datablock icon (chain left of the tag) can now be left-clicked to recall the aircraft's conflict group from the Agenda, if the aircraft is in several datablocks, each click moves to the next one
- Radar drawing order: all aircraft symbols and speed vectors are drawn first, then the leader lines, and the tags last, so no symbol or leader line is ever drawn over a tag
- Conflict group octagon is now drawn smooth and symmetrical
- Vz in tagged layout is now a persistent option in setting window
- Improved map window with folder tree and search functionality
- Improved Views window with folder tree and search functionality
- Quick look is now active until disabled instead of lasting 5 seconds
- CPDLC indicator now becomes blue as long as a downlinked request is unanswered
- Better rendering of the CPDLC History message window with sortable columns
- CPDLC History message window now has a fixed width, hovering a message too long to fit shows it in full
- Better rendering of the inset windows
- Auto mouse position option now always places cursor to correct position when opening popups
- RAM alert is now more tolerant
- Hovering COPX button in popup  Waypoint now preview route to this waypoint
- COPX button in popup Waypoint now shows and selects the full waypoint when the COPX is abbreviated to its first 3 letters (LOR for LORNI)
- Improved STCA logic to reduce false positives
- The STCA list and its sound are now only triggered by alerts involving at least one assumed flight
- Scratchpad read logic is now correct
- An unread scratchpad is only displayed for flights being transferred or assumed, and from notified when the other controller of the pair wrote it. It stays in the detailed tag for the others
- AFK time and state is now shared between controllers
- Right click on the coordination field now also dismisses a COPN/COPX/EFL/XFL request left unanswered
- MINHSEP list now only opens if at least one of the flight in the pair is assumed
- 3 letters COPX now correctly expand to full FIX name
- CoFrance maps now correctly shows when using "Display scope as" option

### Additions
- REV highlight: on a seen flight, an EFL, XFL, next sector, intention code, HFL, STAR or arrival runway changed by someone else (the other controller of the pair, another sector or EuroScope) is displayed in bold with the callsign, until a right click on one of them or on the iCOOP. These flights are also in the NotSeen/Rev list. Requires Seen / Not Seen to be enabled
- iCOOP tag field (`icoop` in the tag layout) for the notified, transferred and assumed flights of a radariste / organique pair. Click to check it: both see it, and once checked only the detailed tag shows it
- Local highlight: modifier + middle click on a tag field makes its text pink, only for you. The existing highlight (middle click) is now the suite highlight, shared between the radariste and the organique
- Radariste / organique pairs: two controllers work one position with the same information. The radariste creates a code in the settings window ("Pair..."), the organique (connected as another position) enters it. What the organique does on a flight is done by the radariste's EuroScope, both can point flights to each other. Each confirms holds, clears notifications and coordination results, and acknowledges lost flights, FMP measures and the next sector indicator, for themselves. "FAILED" blinks in the top bar of the organique while the radariste is disconnected: they can only read until then
- Holds, HFL, lost and min/max rates are now shared between controllers through the CoFrance server instead of scratchpad messages (VATSIM, sweatbox and sweatbox-2), including with controllers who connect later.
- POINT, Skip and speed, heading and runway coordinations go through the CoFrance server too. A message tells you when the other controller is not connected to CoFrance or did not receive it. "REDUCED" is shown in the top bar, with what does not work under it, while the server cannot be reached
- DCL column inside CoFrance Departure list
- Right click on the SID tag field writes the displayed SID (vSID's or EuroScope's) and its runway into the flight plan route
- Added CDM items to CoFrance departure list
- Mode S SFL, IAS and Mach tag fields now use EHS Link's downlinked data when available (falls back to computed IAS/Mach otherwise)
- Added @SFL alert when available
- Added NeoChat native integration
- Added TopBar menu type in place of sidemenu. Option is found in setting window
- Added notes (only through topbar menu)
- Added "Windows Follow EuroScope" option, making CoFrance window position saved relative on Euroscope screen position
- Added route out-of-scope symbol when a route extend beyond the sector area
- Added controller late CPDLC downlinked request state
- Added Modifier + Left click on GS tag field to toggle individual VV for this flight
- Added proposed XFL in parentheses
- Added "CPDLC dialogue pending" transfer confirmation window
- Added Modifier + Left click on holding symbol to open corresponding holding list

### Fixes
- Fixed Tags not being draggable inside inset windows
- Fixed radar menu opening when right-clicking Euroscope toolbar/chatbox with "Right click for menu" setting enabled
- Fixed Contextual filters not activating if Tag Font size offset was greater than 0
- Fixed possible EuroScope freeze or crash when using Stream Deck buttons
- Fixed assigned vertical rate being cleared by other controllers when the aircraft reached its cleared level
- Fixed clicking a CPDLC request in the message list or history opening the wrong request, or crashing EuroScope
- Fixed EuroScope closing at startup when a CoFrance data file is malformed
- Fixed EuroScope crashing later in the session after CoFrance failed to start
- Fixed EuroScope possible crash when CoFrance is unloaded and loaded again in the same session
- Fixed possible EuroScope freeze when closing some CoFrance windows or pressing Enter in a CoFrance text field
- Fixed possible crash drawing restricted area labels after saving settings or reloading the configuration
- Fixed EuroScope crashing when typing a CoFrance command before opening a CoFrance radar screen
- Fixed possible EuroScope crash when a holding aircraft has an empty or unreadable route
- Fixed possible EuroScope crash or freeze when the wind data download is corrupted
- Fixed setting the ground state erasing or corrupting the scratchpad
- Fixed possible crash and CPDLC request/uplink indicators disappearing from tags after a flight plan update
- Fixed EuroScope crash when the CPDLC server sends a message without a valid time
- Fixed possible crashes and wrong results from invalid numbers typed in EFL/XFL popups or received in coordination messages
- Fixed the contextual filter sometimes hiding or showing aircraft at random when their CFL is not a number (CA, CL)
- Fixed possible crash when closing a radar screen while a CoFrance popup, altitude filter panel or radar menu opened from it was still shown
- Fixed restricted areas and their intrusion alerts disappearing for a minute when the area server has a brief error, and one bad reservation no longer hides all the others
- Fixed rare silent EuroScope crashes from errors inside combo-box selections or the browser window
- Fixed tags disappearing or EuroScope failing to load CoFrance when a tag format, intention code, predefined hold or aircraft data file contains an unexpected value
- Fixed possible EuroScope crash or freeze on exit caused by the tag anti-overlap
- Fixed Oceanic clearances and ECFMP measures bad entries from the server hiding all the others, the oceanic clearance time is no longer off by the local time zone, and a repeated oceanic error is shown only once
- Fixed pilot text prefill and command-line reads possibly targeting a closed EuroScope input box
- Fixed memory use slowly growing for each aircraft over a long session
- Fixed Conflict alert sound stopping other sound notification while active
- Fixed filed being reloaded mid write
- Fixed ASSR popup returning empty SSR when closed without a value
- Fixed Waypoint list not saving its maximum number of entries
- Fixed a case where Range rings and anti-overlap zones saved in the ASR could not be loaded
- Fixed several rare crashes
- Fixed wind data not downloaded due to antivirus HTTPS scanning
- Fixed Contextual filter filtering flight climbing through the filters FL span
- Fixed hover SEP pinning not being consistent
- Fixed flight group indicator not shown in tagged layout when flight was part of a group
- Fixed extended tags closing when mouse didn't left it in inset windows
- Fixed tooltip not showing in inset windows
- Fixed hovered field detection in inset windows
- Fixed track actions not being recorded in inset windows
- Fixed SEP/QDM and route extrapolation not working in inset windows
- Fixed views not refreshing background map when clicked
- Fixed leader line drawing through flight tag
- Fixed highlighted extended tag field not being displayed in tagged layout
- Fixed a bug where agenda was not displayed at startup although configured to be shown
- Fixed Lost list ack column being cropped
- Fixed window framing border too thin
- Fixed Waypoint popup not updating its COPX button after a COPX coordination
- Fixed XFL not being hidden when CFl and XFL both equals RFL
- Fixed disconnect flight tag still considered hovered and preventing radar zoom
- Fixed ASPD showing for traffic on ground
- Fixed COPN and EFL coordinations staying stuck in progress when you are not the next sector: they are no longer sent and a message tells why
- Fixed directs not being sent to the other controllers
- Fixed INTRU showing, and the tag staying open, for the other controller of a pair when one releases a flight
- Fixed the assigned descent rate shown as a climb for the organique
- Fixed REL staying for the organique after the flight was assumed
- Fixed the STAR field keeping the previous STAR when the new procedure starts at its transition (ASBARxILSxZ is now displayed as ASBAR), or when there is none anymore
- Fixed the organique seeing EFL and COPN instead of CFL and next waypoint on flights that do not concern the radariste
- Fixed the REV highlight appearing when the next sector shown had not changed, or only disappeared for a while, and when the XFL became a predicted one (in brackets)
- Fixed the organique's CPDLC History missing messages of the radariste: after a logoff, for flights out of sight, and all but the last 8 of a flight. Messages they removed no longer come back
- Fixed a COPN/COPX/EFL/XFL request cancelled with a right click staying for the other controller of the pair and for the controller who received it (they need CoFrance too)
- Fixed drawn route and WPT field showing the next point instead of the direct assigned by another controller, or assigned before the flight was loaded
- Fixed WPT and CFL fields keeping the coordination color after it was accepted or refused
- Fixed flights with an ongoing coordination being hidden below a TMA filter floor or in a custom filter area
- Fixed Range Ring disappearing after switching ASR
- Fixed real wind being used in sweatbox leading to wrong ModeS data calculations
- Fixed a bug where first IAF was published to bridge instead of last
- Fixed letter icon not showing for REL flights if scratchpad was not empty during transfer
- Fixed AFK return time midnight wrap around
- Fixed some NOTIFIED flights tag staying minimized instead of unminimizing
- Fixed ASSUMED and TRANSFERIN flights being filtered by TMA filters when "filter asssume" was turned off


# CoFrance v2.3.9 Changelog

### Improvements
- Contextual filter is now activated by holding middle click (instead of the modifier key) over a compatible tag field or a CFL popup level, a short middle click still highlights the field / prepares the CFL
- Contextual filter now filters traffic as soon as it is activated

### Additions
- Added Contact Me & Request Info button to track menu for standby SSR traffics
- Added "Use short right click for menus" setting: a short right click on the radar background opens the radar menu, a long press still pans
- Added 3 NM range rings interval option 

### Fixes
- Fixed some freezes when another controller connects or disconnects, the background map is no longer rebuilt unless what it draws changes
- Fixed own controller not being recognized in controller updates, which could list you among connected controllers and leave restricted areas unfiltered for your position
- Fixed CLAM alert displaying for some QNH values when under transition level
- Fixed rate clearance auto reset shortly after setting it for leveled aircraft
- Fixed some arrival name losing a letter during parsing
- Fixed traffic assumed by a controller whose position EuroScope identifies late showing CR instead of their sector
- Fixed empty routes SID/STAR/RWY assignment and rendering


# CoFrance v2.3.8 Changelog

### Fixes
- Fixed arrival runway changes being ignored on some routes
- Fixed Browser window failing to display open tab after being hidden
- Fixed some system blocking HTTP requests
- Fixed windows moving to the center of the screen on radar screen change under Linux (Wine)


# CoFrance v2.3.7 Changelog

### Improvements
- Sequence popup now opens to correct sequence if previously set

### Additions
- Added Tag position anchoring (left + right click on tag background)
- Added 25 NM range rings interval option
- Added unactiveRunway map activation, the opposite of activeRunways
- Added zoomin/zoomout map properties to limit a map to a zoom range
- Added aerodrome map symbols (paved and unpaved runway, with and without ticks)
- Added automatic EATs from AMAN over the Plugin Bridge (amanplugin/eat), and publishing of the EAT CoFrance holds (cofrance/eat)


# CoFrance v2.3.6 Changelog

### Improvements
- CPDLC Uplink reliability
- CPDLC now prevents LOGON and Auto LOGOFF for flights below FL150
- CPDLC connections is retained between server requests to avoid timeouts on some network configurations
- Added Sector Load window to User Manual
- Y-value of Sector load window is now adjustable using scroll wheel
- Improved runway assignment logic

### Additions
- Added compatibility with new AMAN Plugin
- Added ICAO navaid map symbols (VOR/DME, DME, VOR, NDB, basic navaid, TACAN, VORTAC)

### Fixes
- Fixed CPDLC sent CFL being incorrect
- Fixed ASPD popup Mode S reported values being incorrect
- Fixed TAKAS missing from OCA Waypoint list
- Fixed Waypoint List using incorrect ETAs
- Fixed crash hazard in Waypoint List sorting
- Fixed Anti-Overlap being always on when tag format selected
- Fixed race condition on maps reload
- Fixed freeze on neighbor sector connection
- Fixed crash hazard in CPDLC polling, which read EuroScope flight plans from a background thread
- Fixed crash hazard when a config, preference, tag format, TMA filter, view, font or aircraft file changes while EuroScope is running


# CoFrance v2.3.5 Changelog

### Improvements
- Reverted RFL to show filed RFL instead of highest on route
- Modified Contact Me action position inside Callsign Menu
- Removed ASSR notification reappears if flight is changing its SSR
- Now using Central Squawk for SSR assignments
- Rewrite of TCT & STCA
- Custom ETA calculation for route
- Better mode S downlinked IAS and MACH computation

### Additions
- Added built-in Browser window
- Added `.cofrance manual` command to open CoFrance User Manual
- Added DUPE notification based on Central Squawk reports
- Added "Next" sector notification
- Added STAR notification
- Added CPA in QDM/SEP Tag
- Added vSID Compatibility
- Added VATCAN Booking Compatibility

### Fixes
- Fixed COPX showing in Tagged tag even if flight was cleared to this waypoint
- Fixed Areas min/max levels display
- Fixed APW alert not stopping when flight left the Area
- Fixed IDENT notification being wrong color
- Fixed display conditions of Invalid SSR notification
- Fixed flight not being minimized when handed off and setting enabled
- Fixed pseudo pilot mode not working if not controller
- Fixed scratchpad not being cleared on release
- Fixed "Continue" button in assigned rate popup when flight descending
- Fixed Assigned rate sign not displaying in tag
- Fixed reentry symbol logic
- Fixed RAM triggering instantly in some instances


# CoFrance v2.3.4 Changelog

### Improvements
- Fewer false positive STCA Alerts
- Incorrect SSR Notification now showing on coordinated, and transfer in flights

### Additions
- Pseudo Pilot mode to open default Euroscope popups instead of CoFrance to drive Simulator pilots
- Added filtering option inside frequency list menu
- Added command definition in User Manual (Section 3.16)

### Fixes
- Fixed overwritten CPDLC messages if sent too fast
- Fixed race condition on CPDLC messages publish
- Fixed doubled CPDLC History window entries on CFL clearance
- Fixed tag field rectangle height
- Fixed minimized tag position
- Fixed REL being displayed after handoff on ADVISORY
- Fixed NAVAID command not accepting 4 char FIX
- Fixed `.ring` command crashing if no ring number was provided
- Fixed CR tooltip showing previous controller when selft tracking flight


# CoFrance v2.3.3 Changelog

### Fixes
- Fix race condition on config reload
- Fix dump file not being generated for specific crashes

# CoFrance v2.3.2 Changelog

### Improvements
- TCT & STCA logic to avoid false positives (Credits: Simon N.)
- Aknowledging Alert in Alert list stops Alert sound (Credits: Simon N.)
- Waypoint tag in flight route now don't overlap (Credits: Simon N.)
- Updated Leader Line drawing (Credits: Simon N.)
- Updated Blue notification color (Credits: Simon N.)
- COPX/COPN/XFL/EFL popups gradient to better differentiate them from WAYPOINT/CFL popups (Credits: Simon N.)
- Updated Vz Popup to better match the real popup

### Additions
- Added background to Extended tag tabs (Credits: Simon N.)
- Added Sector Load window (Credits: Simon N.)
- Added Alert List (Credits: Simon N.)
- Added blindspot indicator inside CFL popup (Credits: Simon N.)
- Added `.display <navaid>` command to display FIX/VOR/NDB over CoFrance Maps (Credits: Simon N.)

### Fixes
- Fixed Contactme action not setting flight as seen when flight was unassumed
- Fixed rounded corners of Extended tag (Credits: Simon N.)
- Fixed Window Framing triggering for traffic outside of Radar view (Credits: Simon N.)
- Fixed AFL using standard pressure instead of local below transition level (Credits: Simon N.)
- Fixed minimized tag position resetting every radar draw (Credits: Simon N.)
- Fixed Departures being added to Waypoint List when list opened using an ICAO (Credits: Simon N.)
- Fixed lower Areas not being displayed for Military Enroute sectors
- Fixed RFL being resetted after changing CFL
- Fixed Route Extrapolation diverging at long distances (Credits: Simon N.)
- Fixed duplicated sector level in LFMM A sector
- Fixed incorrect tag fields spacing when using tag font offset setting
- Potential fix for AVISO crashs


# CoFrance v2.3.1 Changelog

### Fixes
- Fixed crash hazard


# CoFrance v2.3.0 Changelog

### Note
Make sure to enable `Restricted Areas Enabled` option in CoFrance user settings

### Improvements
- Not Seen list can now be striped
- Raised minimum altitude for TCT detection
- Improved Restricted Areas drawing
- History trail is now ASR dependent and persistent (Credits: Simon N.)
- Revised STCA activation conditions (Credits: Simon N.)
- Contactme action on flight now marks it as seen

### Additions
- Added ADES field to Not Seen list
- Added Pause alert
- Added Assigned Vz popup  (Credits: Simon N.)
- Added V-LARA Restricted Area support
- Added reentry symbol  (Credits: Simon N.)
- Added minidump generation if CoFrance crashes

### Fixes
- Fixed EOBT parsing in FP Window
- Fixed flights drawn above Inset Radar Window header
- Fixed graphic artifact around lines in Inset Radar Window
- Fixed click spot discrepancy in Inset Radar Window
- Fixed tag layouts not hot reloading
- Fixed some map feature not drawing  (Credits: Simon N.)
- Fixed APW warning stuck if area deactivated during Warning
- Fixed FileWatcher crash hazard
- Fixed superimposed area labels when multiple layers reserved at same time


# CoFrance v2.2.9 Changelog

### Improvements
- Assigning CFL to aircraft with holding confirmed now update HFL
- Auto hold confirmed when aircraft entering holding pattern and aircraft assumed

### Fixes
- Fixed EAT being cleared when Holding was cleared


# CoFrance v2.2.8 Changelog

### Improvements
- Assumed aircraft on ground are now displayed
- Split SIDs/STARs from base map in LFML map (Credits: Chriss K.)
- HFL popup now only display available HFL in the hold
- Optimised maps drawing
- Sector ownership now compatible with double underscore callsigns

### Additions
- Added support for polygon transparency in maps
- Added History Trail Skip Update property to a majority of CCA Tags (Credits: Chriss K.)
- Added predefined LFMD Holds to `LFMN_` position (Credits: Goulven G.)
- Added LFTZ VFR points in LFMN maps (Credits: Chriss K.)
- Added LFQQ RNP points in LFQQ maps (Credits: Chriss K.)

### Fixes
- Fixed AVISO scrolling changing speed vectors instead of zoom
- Fixed RAM/CLAM displaying for VFR flights
- Fixed history trail skip update drawing logic
- Fixed Diamond track symbol
- Fixed LFMD Extended Centerline (Credits: Chriss K.)
- Fixed LFML AMSR polygons (Credits: Chriss K.)
- Fixed Holding list display conditions
- Fixed Holding list being radar screen dependant instead of plugin wide
- Fixed EFL zero padding


# CoFrance v2.2.7 Changelog

### Fixes
- Fixed tag formats track symbol size
- Fixed OK button in scratchpad not assigning custom input text
- Increased crash safety around critical areas


# CoFrance v2.2.6 Changelog

### Fixes
- Fixed incorrect map ICAO LFNL -> LFLN
- Fixed CoFrance blank windows on AVISO radar


# CoFrance v2.2.5 Changelog

### Improvements
- Map Window overhaul with subfolders support
- Completed predefined holds list (Credits: Chriss K.)

### Additions
- Added CCA specific approach maps (Credits: Chriss K.)
- Added CCA specific tag formats (Credits: Chriss K.)

### Fixes
- Fixed CoFrance window not reappearing on radar screen change
- Fixed crash on AVISO zoom
- Fixed transparent tag background interaction not registered
- Fixed Departure airport being tied to euroscope controlled value leading to wrong tag formatting
- Fixed some maps features not drawing in radar inset windows
- Fixed LFBB arrivals intention codes
- Fixed stuck detailed tag if traffic disconnect while tag is detailed
- Fixed RAM alert triggering for traffic in holding patterns


# CoFrance v2.2.4 Changelog

### Improvements
- Dynamic DyP now triggers on flight hover
- Track Symbol subtext now align with tag position
- Orly flight group families in CDG Tag Format are now their own group (L/M)

### Additions
- Added custom Intention codes for all FIRs
- Added CDG tag format departure subtext

### Fixes
- Fixed tag being initially displayed above primary track
- Fixed Flight families not being filtered by Altitude filter
- Fixed TTLEET flight plan parsing
- Fixed Square track symbol alignement
- Fixed Tooltips inside popups
- Fixed conditions on extended tag scroll
- Fixed non CoFrance radar screen's reference


# CoFrance v2.2.3 Changelog

### Improvements
- Holding lists can now be opened if hold is assigned by another sector
- Sector levels indicator in MM now displays correct ownership between bandbox and U sector

### Additions
- Added QDM reciprocal bearing

### Fixes
- Fixed exceptions when using AVISO radar screen
- Fixed Flight tag being filtered when it should not
- Fixed aircraft not being selected if clicking tag background
- Fixed Dynamic maps not redrawing immediately after airport config change
- Fixed Departure/Waypoint lists stacking on each other when changing ASR
- Fixed text only message not appearing for drag heading
- Fixed ECFMP API URL


# CoFrance v2.2.2 Changelog

### Improvements
- Selecting flight in list now update dynamic DyP flight
- STCA Alert sound now defaults to false

### Fixes
- Fixed CTD on AVISOs


# CoFrance v2.2.1 Changelog

### Improvements
- Replaced VA button via CL button in CFL popup
- Improved window hiding when changing focus
- Potential fix to ECFMP API errors
- Left click on sequence number now opens sequence popup
- Improved CoFrance_Preference.toml not found error message
- Clicking Flight in list now selects it in euroscope

### Additions
- Added LOC/FTRK option in AHDG popup
- Added possibilty to release tag without cleaning using modifier key
- Added STCA Alert sound
- Added Coordination Accepted/Refused notification
- Added Waypoint lists
- Added Ctrl+C, Ctrl+X, Ctrl+V support in edit boxes
- Added new maps symbols

### Fixes
- Fixed CTD hazard on incomplete FP Window submit
- Fixed CTD when closing departure list
- Fixed AHDG popup width
- Fixed right click detection
- Fixed CoFrance Windows reappearing on AVISO when refocusing Euroscope
- Fixed Combo box not being scrollable
- Fixed crash hazard when opening man trf popup on no flightplan flight
- Fixed tooltip flickering across draw calls


# CoFrance v2.2.0 Changelog

### Fixes
- Fixed RMP & FSS sector not detected by the plugin
- Fixed Window Framing on Tag Filtered out
- Fixed OCL notification on flight exiting OCA


# CoFrance v2.1.9 Changelog

### Improvements
- Per Ring customization
- Side menu panels now auto close on outside click
- Range Rings now saved in ASR file


# CoFrance v2.1.8 Changelog

### Improvements
- Modified Clean Speed Tag representation
- Anti alliased Multi lines and lines in Maps

### Additions
- Added RECAT-EU categories option
- Added Frequency List
- Added Unlimited list max entries option 
- Added number of ring parameter to .ring command

### Fixes
- Fixed Auto Flight Leg not showing on Transfer In flights
- Fixed ECFMP API connection issues


# CoFrance v2.1.7 Changelog

### Additions
- Added MINCLN ASPD option
- Added CAPS hotkey to convert hover QDM to static

### Fixes
- Fixed Man Trf SCH list ordering
- Fixed HOP button being togglable on assumed aircraft
- Fixed MIN/MAX ASPD
- Fixed DEP Runway assignation
- Fixed auto REL acknowledge
- Fixed Deleted flights remaining in Holding List
- Fixed Man Trf Popup Next Sector not being first


# CoFrance v2.1.6 Changelog

### Improvements
- ARRRWY now shows on detailed tag for arrival aircraft when an Approach Tag Format is selected
- Setting Window automatically open if CoFrance_Preference.toml not found on startup

### Additions
- Added ARRRWY coordination

### Fixes
- Fixed route stuck drawn after closing popupWaypoint if was temp or auto flight leg


# CoFrance v2.1.5 Changelog

### Improvements
- Further improvements on tag Anti-Overlap
- REL notification now auto acknowledge 10 seconds after accepted transfer
- Acknowledging POINT now clears it for both ATC

### Additions
- Added ASPD & AHDG coordination
- Added sound to ASPD & AHDG coordinations

### Fixes
- Fixed AFK tag field tooltip not resetting
- Fixed Assigned squawk format issue when empty
- Fixed Joystick buttons making modifier key stuck
- Fixed Popup open positions to work on secondary screens
- Fixed SHRQ remaining on tag once transfer accepted
- Fixed Flight Group Filter window closed state not saved
- Fixed ASSR Column empty if no assigned squawk


# CoFrance v2.1.4 Changelog

### Improvements
- Improved minimized tag placement
- Improved Tag Anti-overlap
- Window position & visibility now reloaded when switching settings

### Additions
- Added persistence to Flight Group Filter window position/state

### Fixes
- Fixed Side Menu window not opening correctly if side menu on 2nd screen
- Fixed lists not opening correctly on 2nd screen


# CoFrance v2.1.3 Changelog

### Fixes
- Recompiled Binary


# CoFrance v2.1.2 Changelog

### Improvements
- Increased Radar pointer safety

### Additions
- Added `.ring <position>` command

### Fixes
- Fixed Datablock icon using wrong font if flight was unconcerned
- Fixed Sector Indicator showing current owning sector if flight was Unconcerned
- Fixed Find command showing wrong position when element not found
- Fixed Man Trf popup sector ordering
- Fixed OBS and SUP being displayed in Man Trf popup
- Fixed unseen TRANSFER IN flights displayed in regular font
- Fixed TCT update not triggered when switching to TCT enabled profile
- Fixed Range Rings side menu button state not updated when switching Radar Screen


# CoFrance v2.1.0 Changelog

### Improvements
- Removed persistence logs
- Using private font loading instead of system wide fonts

### Additions
- Added Assign Current ("CURR") button inside ASSR popup
- Added Auto-Updater
- Added `.cofrance report` & `.cofrance changelog` commands
- Added CoFrance Window Hide side menu button

### Fixes
- Fixed Hand-off tag minimization position
- Fixed asr data saving on non-CoFrance Radars
- Fixed issue with notified flights not starting as not seen
- Fixed heavy lags when dragging tags with Dynamic DyP opened
- Fixed Agenda & DyP not hiding on non-CoFrance radar screen
- Fixed Inset Radar Window 2 named "Inset 1" in window header
- Fixed CoFrance Window Display Window incorrect opened state
- Fixed Contactme being available on assumed aircraft instead of Transfer In aircrafts
- Fixed Contextual filter blinking when using CTRL as modifier key
- Removed predicted EOD/TOD/TOC/EOC


# CoFrance v2.0.8 Changelog

### Improvements
- Flights Lists are now togglable inside CoFrance Window Display Window instead of Radar Menu
- Right Click on scratchpad clears it
- Can't input more than 4 char inside ASSR popup text entry
- Popups now only accepts numeric inputs
- Keyboard entry box now behave like native OS input box
- Right Click on a predefined view now save current viewing area to selected view
- Adjusted Zoom button increment
- Static STCA (STCA between unconcerned/notified flights) are now filterable
- CoFrance Windows now hide instantaneously when switching to non-CoFrance radar screen

### Additions
- Added Drag heading in Inset Radar Window
- Added Radar Menu and Track Menu actions to Inset Radar Window
- Added Custom Area Filters
- Added Setting Profiles selection
- Added per ASR Setting Profile
- Added Contact Me button to callsign menu of "tracked by other" flights

### Fixes
- Fixed TOD/BOC/EOC/EOD predictions not cleaned up
- Fixed agenda not updated immediately when adding datablock
- Fixed ° char in QDM/SEP
- Fixed Drag heading assigning 000 instead of 360
- Fixed ALTGR triggering modifier action after being released
- Fixed Find command timer starting even if not on CoFrance Radar screen
- Fixed inset not using associated radar's tag format
- Fixed flights disappearing randomly on inset window
- Fixed Auto Flight Leg remaining drawn after acknowledging flight
- Fixed auto flight leg/temporary flight leg delay before hiding


# CoFrance v2.0.7 Changelog

### Improvements
- Renamed Man Trf UNICOM to ADVISORY
- Adjusted history trail and track symbols sizes
- Restricted CPDLC connection to CTR positions
- Inbound SHRQ now triggers Find on concerned flight
- Inbound SHRQ notification now takes highest priority

### Additions
- Added Striped list option
- Added 6, 7, 8, 9, 12 nm interring distance for Range Rings
- Added Ground State popup
- Added Views management window
- Added Inset Windows
- Added Static & Dynamic DyP windows
- Added temporary Route draw
- Added TOD/BOC/EOD/EOC predictions drawing on route
- Added CoFrance Windows Display window

### Fixes
- Fixed z-order drawing of lists contextual menu
- Fixed z-order drawing of side menu windows
- Fixed List entry drawing not being vertically centered
- Fixed List Header not being vertically centered
- Fixed min/max speed character
- Fixed Holding list holding indicator character
- Fixed CoFrance windows visible on non-CoFrance ASRs
- Fixed AFL displaying Pressure Altitude instead of Fight Level
- Fixed default Group Highlight symbol
- Fixed Datablock symbol
- Fixed ° char in QDM Drawing
- Fixed FPASD symbol not being aligned with aircraft heading
- Fixed squawk 7400 notification tooltip


# CoFrance v2.0.6 Changelog

### Improvements
- Improved leader line drawing
- Clicking primary track symbol can now be used to send Euroscope commands
- Left Click on Speed Vector Side Menu button now toggle speed vector
- Multiline Text Input box support
- Switched to using only one font (`CoFrance.ttc`)

### Additions
- Added auto CPDLC removal of messages in CPDLC message list (10mins)
- Added CPDLC rectangle around Assigned squawk
- Added CPDLC LOGOFF message to message list
- Added custom Text input boxes
- Added Text Entry field inside ASSR Popup
- Added OAT & GAT route switch point
- Added STAY notification

### Fixes
- Readded scrolling speed vector button to cycle speed vector value
- Fixed Hover QDM target selection triggering Speed Vector control
- Fixed Hover QDM target selection not saved throughout draw calls
- Fixed popups having window framing when they should not
- Fixed List context menu opening on uncompatible lists
- Fixed stale CPDLC list entry when flight disconnect
- Fixed Streamdeck speed vector controls
- Fixed Text input boxes not being drawn
- Fixed AFL rounding
- Fixed CR contextual filter
- Fixed blinking departure list

### Note
- Disabled Alert List until update


# CoFrance v2.0.5 Changelog

### Improvements
- Improved all window rendering to use layered windows
- Improved backend window management
- Speed vectors are now ASR dependant
- Adjusted minimized tag position
- Improved Leader Line drawing
- POINT now uses Coordination Tag field instead of Notification
- Increased refresh rate of Coordination Tag field
- Hovering single aircraft QDM info box now shows same information as in preview mode

### Additions
- Added turn radius when dragging Heading
- Added Not Seen list
- Added Negotiation list
- Added FL? point symbol
- Added Abbreviated Flight Plan Creation window

### Fixes
- Fixed Virtual Machine file path not being parsed correctly
- Fixed text-only message not prefiling
- Fixed incorrect ground speed formatting for speed inferior to 100kts
- Fixed incorrect ordering in SCH list of man trf popup
- Fixed CFL contextual filter being too restrictive
- Fixed group highlight and invidualVV not forcing speed vector drawing if disabled
- Fixed CPDLC uplink canceling on CFL, AHDG, WAYPOINT
- Fixed empty line between tag and CPDLC request
- Fixed CLAM showing if no CFL set
- Fixed AFL being rounded down
- Fixed CR tooltip not deleted
- Fixed UNICOM not showing in Man Trf window
- Fixed no FP flight being filtered
- Fixed Point Popup opening position
- Fixed RAM Alert triggering when flight was in a turn
- Fixed Right Click on callsign intercepted by drawn route below when trying to mark flight as seen
- Fixed ASPD CPDLC message


# CoFrance v2.0.3 Changelog

### Additions
- Added clearer information on "Add Departure List" window
- Quick QDM now uses Double `Modifier + Left Click`
- Added ASSR popup

### Fixes
- Fixed UNICOM not being available inside Man Trf scheduled list if not empty
- Fixed Man Trf always sending as CPDLC disregarding DLK button state
- Fixed `Alt + Left Click` on SI not sending CPDLC handoff
- Fixed De-Assume always sending CPDLC handoff
- Fixed CPDLC history message window now scroll to the end automatically
- Fixed STCA warning concerned flights being added to alert list
- Fixed RAM displaying when cleared Approach
- Fixed Holding lists opening when hold assigned to not Assumed traffic
- Fixed `Alt + Left Click` not sending ASSR via CPDLC


# CoFrance v2.0.2 Changelog

## Additions
- Added route preview when hovering COPN/COPX popups
- Manual Transfer popup now opens centered and on a non empty list if available
- Added custom RAM and CLAM computations
- Complete Route now displays when extrapolating
- Added auto mouse cursor positioning option
- Transfer Confirmation window now moves cursor to transfer button if option is enabled
- Find window now auto focuses entry field when opening and moves cursor to it if option enabled
- Now saving Agenda window size & position
- Minimizing tag now moves them close to track symbol
- Added SID & ARWY in intention field for approach positions
- Added Quick QDM using `double Left Click` on radar background *(Now, to close a chat window, use `double Right Click` instead of `double Left Click`)*
- Added UNICOM option in Manual Transfer popup to allow `double Left Click` Sector Indicator to release a flight
- Added RNAV capabilities inside INFO tab of Extended Tag

## Fixes
- Fixed list menu being mapped to `Modifier Right Click` instead of `Modifier Left Click`
- Fixed opening CCAMS squawk menu being bound to `Right Click` instead of `Left Click`
- Lost aircraft (GHOST) track symbol changed to FPASD
- Fixed acknowledging of Lost flight in Lost List not removing flight from list
- Improved History Trails lines drawing
- Fixed ASSR, RAM, CLAM, AFK notifications not showing again after being manually cleared
- Fixed Tag Formats not updating when changing runway config
- Fixed Tag Format "flightstate" property parsing
- Fixed config files auto downlaod
- Removed unused and confusing "airway_filepath" property inside CoFrance_Preference.toml
- Fixed Euroscope UI disappearing due to DC corruption
- Fixed unconcerned flight not showing correctly in Alert List
- Fixed track symbol size and drawing
- Fixed horizontal Side Menu panel display
- Fixed route not updating with flight progression
- Fixed STCA not updating after conflict has passed
- Fixed route deviation when a Direct-To was assigned
- Fixed Alert List not being cleared when deactivating STCA
- Fixed DLK button not being enabled in Manual Transfer popup
- Fixed unconcerned STCA being added to Alert List
- Fixed Contact Me & CPDLC flag disappearing
- Fixed Text Only message pre-filing
- Fixed Extended Tab font weight not updating correctly
- Fixed TCT not updating if both aircraft became unconcerned
- Fixed ASR setting not being saved correctly on close
- Fixed coordination popups UI drawing
- Fixed Euroscope windows (FP, runway configs,...) unable to open
- Fixed CPDLC Messages window not being ordered
