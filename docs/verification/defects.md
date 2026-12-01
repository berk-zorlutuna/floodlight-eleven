## 5. Defects found and corrected during verification

The first full run on 17 November 2026 failed 7 cases. Four of the failures were defects in the game, which were corrected; the other three were errors in the test script. The results above are from the rerun after the fixes.

| Case | Finding | Kind | Correction |
| --- | --- | --- | --- |
| VC-14 | At free kicks, opponents were as close as 4.4 to the ball when it was kicked (required: 9.15). Set pieces were taken on a fixed timer, before players had walked back. | Software defect | Set pieces now wait until opponents are 9.15 away. After 2.5 s any player still too close is moved back. Players retreat at running pace. |
| VC-15 | At penalties, players were still inside the penalty area when the kick was taken. | Software defect | Same fix: penalties wait for the area and the arc to clear, and move any players still in them after 2.5 s. |
| VC-19 | A diving keeper could carry on up to 1.6 past the ball's line. He was driven toward the target at full speed and could not brake in time. | Software defect | Dive and shot-tracking speeds now taper with the remaining distance, so the keeper stops on the line of the ball. |
| VC-17 (found while writing it) | If a second card was shown within 2.5 s of a red card, the first sent-off player was left standing on the pitch. | Software defect | A new card now removes any player still waiting to leave. |
| VC-20 (found while writing it) | The receive assist turned off when the user kept holding the direction they had passed in — the most common case. | Software defect | The assist now stays on when the user pushes along the ball's path, and turns off only when pushing away from the ball and across its path. |
| VC-18 | The crossbar shot was aimed at the bar's underside, and the ball correctly went in. | Test error | The shot now meets the front of the bar. |
| VC-20 | After the assist was cancelled, the test measured several frames later, after the game's auto-switch had handed control to another player. | Test error | The test now checks the first frame after the cancel. |
| VC-23 | The free-slide measurement used a player who was not the controlled one. | Test error | The test player is made the controlled player first. |
| VC-25 | The test read the shoot button's label while the opponents had the ball, so it read SLIDE. | Test error | Buttons are now identified by their role, not their label. |

### Version 1.1 (career mode, squads, club identity, match depth)

Found while verifying the new features, and corrected before this run:

| Case | Finding | Kind | Correction |
| --- | --- | --- | --- |
| VC-29 | The game file had no viewport tag, so phones laid it out 980 px wide and shrank it. With the tag added, the menu sheet was 36 px wider than a 390 px screen, because its padding was added to its width. | Software defects | Added the viewport tag; sheets now include their padding in their width. |
| VC-46 | A through ball with the forward key held went to a team-mate far out on the wing instead of the runner ahead. Space and distance outweighed the held direction. | Software defect | Direction now dominates; very long balls and team-mates already offside are penalised. |
| VC-46 | Computer teams played 0.6 through balls a match (required: at least 1). | Software defect | Runners up to 7 behind the defensive line are now considered, with slightly less space needed. Now about 3 per match. |
| VC-41 | Shooting rating changed shot accuracy too little: 91% v 84% on target for 95 v 40. | Software defect | The shooting rating now has a stronger effect on aim error. |
| — | Stamina first stayed near full all match (recovery outweighed drain), then emptied by half time. | Software defect | Drain and recovery rates re-tuned; average outfield stamina is now about 0.7 at full time. |
| VC-41, VC-47, VC-48 | Test helpers reused one kick ID, so the keeper ignored repeat shots; they did not clear skill-move cooldowns; and the half-time check set stamina before players had stopped running. | Test errors | Corrected in the test helpers. |

### Version 1.2 (referee and kick-off set pieces)

| Case | Finding | Kind | Correction |
| --- | --- | --- | --- |
| VC-51 | At a held kick-off, J with no direction kicked the ball forward to nobody, because every team-mate is behind the taker. | Software defect | A kick-off pass with no team-mate in the held direction now goes to the nearest team-mate. |
| VC-28 | The audio case waited for kick sounds without taking the user's kick-off, which now waits for the user. | Test error | The case now presses J after kick-off. |

### Version 1.3 (count from five down to zero; receiver always chases)

Requirement changes, not defects: SWR-071 (the receiver always chases, with no cancel and no time limit) and SWR-151 (the count runs 5 to 0). VC-20 and VC-53 were rewritten to match. While adjusting them, two test set-ups needed correcting: the delayed-receiver check let the ball roll to a parked opponent, and the count check did not allow for the new count at the other team's throw-in.

### Version 1.4 (goal kicks count down from eight)

A requirement change, not a defect: SWR-151 now gives goal kicks 8 counts and throw-ins 5. VC-53 now reads the goal-kick countdown. Its timing tolerance was widened slightly: the test starts timing a frame or two after the count begins, so 8 s measures as about 7.87 s.

### Version 1.5 (referee kit)

| Case | Finding | Kind | Correction |
| --- | --- | --- | --- |
| VC-52 | While recording a goal-kick clip, the referee's fluorescent yellow was nearly the same as Northvale's goalkeeper kit, so the keeper and the referee were hard to tell apart. VC-52 compared the referee only with the outfield shirts. | Software defect, and a gap in the test | Before each match the referee now wears whichever of five kits differs most from both teams' shirts and goalkeepers. VC-52 now includes the goalkeepers. |
| VC-44 | The development check counted overall-rating increases, but a single +1 attribute often does not change the rounded overall, so 12 matches could show none. | Test error | The check now counts attribute gains (the behaviour SWR-124 describes), and also confirms no player over 27 develops. |
| VC-41 | With a larger shooting sample, VC-41's goalkeeping trials ran after half-time in the same match. The ends had changed, so shots went toward a keeper running back to his own goal at the other end, and the weak keeper's save rate read 10% instead of about 75%. The check still passed, but the number was wrong. | Test error | The goalkeeping trials now start a fresh match. |
