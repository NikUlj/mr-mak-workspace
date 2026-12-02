# Code plan for the first combat playtest

**Plan updated 2 December 2026 · Movement baseline at `ab5d1fa`**

Build one repeatable fight in **Prototype Map**. The player can already move, jump, dash, aim and fire. Give the existing target health, then let one opponent signal and return fire. Show who took damage, end the fight when either combatant dies, and restart it with one input. The first question is whether maneuvering, tracking and dodging one opponent feels good enough to want another attempt.

**Current scope.** Steps 1–4 establish the stationary duel and retry. Step 5 gives the grounded opponent a short sidestep to regain a clear shot around cover. Use the same placeholders, straight projectile and HUD. Aiming remains automatic near the reticle, with free aim when there is no eligible target. Playtest with keyboard and mouse. Keep the existing gamepad bindings and read gameplay input through named Input System actions. [Input priority decision D-010](#/mech-prototype/3)

**Implementation handoff · 25 November 2026.** The owner completed the Step 2 hands-on playtest. Prototype Map now has a stationary opponent with a visible wind-up and a choice of direct or predictive aim. Play the same opening with each setting before tuning the attack. Keep ground speed 15 and dash impulse 50 for comparison. [Prototype test records](#/mech-prototype/1)

## What the project already establishes

- **Game direction.** Third-person, Armored Core-inspired mech combat in a roguelike or roguelite. The Workspace favors thruster-driven movement and whole chassis that can share equipment. The hand and back weapon layout is a design reference. Run structure, equipment rules and persistence are open. One chassis and one gun are sufficient to test the controls. [Decisions](#/mech-prototype/3) · [Working brief on chassis and enemies](#/mech-world-concepts/1)
- **Code in the scene.** The player has a capsule motor, third-person camera, automatic target selection and held fire. Both actors have health, independent weapons and a shared projectile pool. The HUD displays both HP values and the lock state. Step 4 adds the encounter result and retry.
- **Changes since the October review.** The shallow-ramp clearance fix is in `11087b1`. Four earlier Play Mode checks on a temporary scene copy passed for the 5.7° ramp at 30/60/120 updates per second, a 25 cm step in both directions, ceiling clearance on the ramp, and a flat-ground jump and landing. The reticle now supplies live screen coordinates (`96d6395`). Moving projectile colliders to Ignore Raycast (`df1b108`) also has a passing temporary test covering lock, cover, reacquisition and initial firing direction. Window resizing and projectile damage were outside that test. [Prototype test records](#/mech-prototype/1) · [October review](#/mech-prototype/4)
- **Verification for this plan.** The owner completed the movement and aim route on 22 November. The project now includes `HealthTests` (Edit Mode) and `ShootingControllerTests` (Play Mode). The latter exercises held fire through the Input System in a copy of Prototype Map. A Windows build of the duel is part of step 4.

## Implementation order

### 1. Establish the movement and aim baseline

Use this route again when movement or aiming changes. Cross the ramp and step, jump, air-dash into a corner, jump into a low ceiling and turn the camera near cover. Fire with and without a selected target. Resize the Game view and repeat both shots. The player prefab now sets ground speed to 15 and dash impulse to 50. Keep those values and the existing 0.3 step height for comparison. The owner reported that the route worked and that the revised speeds felt more natural.

**Step 1 passed on keyboard and mouse.** The tester could move, turn, acquire and lose the target, and fire at the visible reticle. Use this route as a regression check when the controller changes. Carry the documented movement and lock cases into project Play Mode tests as those paths are touched.

### 2. Make a shot count

**Lock boundary and fixed aim point.** The original selector tested the hitbox center against the ring and aimed its visibility ray at the pivot. An offset hitbox could therefore lose lock in clear sight. Selection, visibility and locked fire now use the same hitbox center, and targeting resolves the actor that owns it. Regression tests cover the offset case and all four ring edges at 1280 × 720 and 800 × 600. [Prototype test records](#/mech-prototype/1)

The target uses `Health : IDamageable`. Damage clamps HP at zero, publishes each change and emits death once. The HUD observes the target and shows its remaining HP. Restarting Play Mode resets it.

**Shot behavior.** The camera selects the intended point. The moving projectile determines the hit. If the camera can see around cover but the muzzle is blocked, the round stops at the cover. Skip the shooter's colliders and other projectiles, then resolve the first valid world or actor hit along the traveled segment. A straight round returns to the pool after that hit. On reuse, set its owner and shot data from the new firing request.

**First hands-on test.** With a temporary 30 HP target and the existing 10-damage shot, three unobstructed hits should take it to zero. Shoot from inside the 20-unit lock range, then use free aim from beyond it. Repeat with an offset child hitbox, behind cover and while firing across another projectile. One hit changes health once, cover blocks damage, and a dead target drops out of selection. Ask the tester to strafe and dash while tracking it. Write down when the reticle, impact and intended target disagree.

### 3. Add one opponent that can be dodged

Reuse `Health` on the player. `ShootingController` already owns the weapon cooldown and launches a shot toward a supplied world point. Reuse this operation for the stationary enemy’s committed shot. The player supplies an aim point from the current camera and lock. The enemy supplies the point captured at wind-up.

Give the attack component a C# state machine. During **Wind-up** it signals the shot and commits its aim. During **Fire** it calls the shared weapon once. After **Recovery** it reports completion and can accept another request. The caller can request the attack, observe completion and cancel it. Death or the end of the encounter cancels a pending attack and clears its cue. The weapon owns its firing cooldown. Set wind-up and recovery durations in serialized fields on the attack component. [Decision D-009](#/mech-prototype/3)

**First playtest setup.** The opponent starts 14.2 units from the player. A clear sightline starts a 0.75-second amber muzzle cue. The enemy commits to a point as the cue appears, fires once, then recovers for 1 second. Both actors start with 30 HP and deal 10 damage per hit. These are playtest defaults.

**Compare aim modes.** On Target, change Shooting Controller → Aim Mode between Direct and Predictive. Direct captures the player's current hitbox center. Predictive uses measured world movement through the wind-up and the straight round’s flight. It falls back to the current center when there is no reachable point during the round’s lifetime. The player uses predictive aim on locked shots and the reticle for free aim. Try a steady strafe, then reverse after the cue, keeping the same starting position and timings. [Aim mode decision](#/mech-prototype/3)

**Ready to proceed when** standing in the shot costs player health, a timed dash can avoid it, and cover protects either combatant. Show both health values. Fire both guns from the same pool and verify their cooldowns are independent. Reuse a player projectile for an enemy shot and confirm it can damage the player while ignoring its new shooter. Let one wind-up finish and verify that exactly one shot launches before recovery. Kill the enemy during its next wind-up and verify that the cue ends and the pending shot never fires.

### 4. Close the encounter and play it repeatedly

**Implemented 30 November 2026.** Prototype Map shows the result and an R-to-retry hint. The first lethal projectile decides the outcome, and loading the scene again starts a fresh duel. [Prototype test and build records](#/mech-prototype/1)

Give a scene-local encounter controller three states called **Fighting**, **Won** and **Lost**. It listens to the two death events, resolves one outcome, stops combat and exposes Retry. Prototype Map can start and finish a fight on its own. A future run controller can start that same encounter and consume its result when there is a carryover rule to test. Reload the scene for a fresh attempt. Include a keyboard retry action and a visible control hint. Build the Windows player from the tested revision and run it outside the Editor.

**End-of-fight rule for this playtest.** The first lethal hit processed while Fighting fixes the result. Enemy death wins the duel, and player death loses it. Cancel pending attacks and stop applying projectile damage as soon as the result is set, including later impacts in the same frame. Keep the result and retry hint visible. Test both outcomes with another shot already in flight, then retry and confirm the new encounter accepts damage normally.

**First combat playtest is ready when** a tester can win, deliberately lose and retry in the player without opening the Editor. Repeat with shots in flight at the end of a fight. Both actors must return to their starting positions and health. Check that cooldowns reset, targeting starts fresh, old shots disappear and each death produces one result. Replay the same setup several times before changing a variable.

### 5. Sidestep for a clear shot

Give the grounded opponent one reason to move. When the player breaks sight before wind-up, the enemy can step out from cover, plant its feet and signal the next shot. [Nine Breaker AI experiment](#/mech-prototype/8)

**Implementation**

1. **Set up ground movement.** Bake a `NavMeshSurface` for the arena floor and fixed cover in Prototype Map, sized for the enemy's footprint. Put a matching `NavMeshAgent` on the enemy. Let the agent move the chassis and control facing separately so the mech can strafe while facing the player. Wire the player hitbox and encounter references in the scene.
2. **Give Unity Behavior the attack decision.** While the encounter is Fighting, check sight from the actual muzzle to the player hitbox center using the existing `CombatRaycast` rules. With clear sight, stop and call `TryStartAttack()` when the weapon is ready. Remove the automatic request from the Ready branch of `EnemyRangedAttack.LateUpdate`. Once accepted, keep the graph's attack action active until `AttackCompleted`. The attack component owns the cue, committed aim point, shot and recovery. The weapon owns its cooldown. Losing sight after the cue lets the committed shot finish.
3. **Choose a reachable firing angle.** When sight is blocked before the cue, try a short offset on each side, perpendicular to the horizontal direction to the player. Project each candidate onto the nearby NavMesh. Require a complete, short path and clear sight from the prospective muzzle position. Take the shorter valid path and keep that destination until arrival or until progress stalls. Recheck sight from the real muzzle before requesting a shot. If neither side works or the move stalls, stop, wait briefly and reevaluate.
4. **Stop with the encounter.** On win or loss, stop the graph, clear the agent's path and cancel any pending attack. Retry should start the new scene at the original positions with a fresh decision.

**Keyboard and mouse playtest**

Use the same spawn positions, one gun and one piece of cover. Run the route first with sidestepping disabled, then with it enabled. Use Direct enemy aim, a 0.75-second wind-up and 1-second recovery for both runs. These are comparison settings. The saved scene currently uses Predictive aim, a 0.0001-second wind-up and 0.25-second recovery.

| Player action | Expected result |
| --- | --- |
| Stand in the open, then repeat and dash after the amber cue. | Both opponents hold position and fire once per cue. Standing still costs HP. A well-timed dash can avoid the shot. |
| Break sight before the cue at the edge of cover. Try both edges. | The stationary enemy waits. The mobile enemy takes a reachable sidestep, stops with a clear muzzle angle and cues its shot. |
| Break sight after the cue. | The enemy stays planted and fires once at its committed point. A wall in the round's path absorbs it. |
| Stay behind cover wide enough to block both candidate angles. Step back into view. | The enemy waits without pacing or shooting through cover, then resumes when it has a clear shot. |
| End the fight during a sidestep and during wind-up. Retry each time. | Movement and the cue stop on the result. No pending shot fires. The opening can be repeated after retry. |

Record time from sight loss to the next cue, direction reversals during a sidestep, and what the committed round hit. Ask the tester whether they could tell why the enemy moved and when they still had time to dodge. Extend the existing Play Mode attack and encounter tests with the blocked-before-cue sidestep, both sides blocked, and fight ending in motion.

**Verified during planning, 2 December 2026.** The project lists AI Navigation 2.0.16 and Unity Behavior 1.0.17. The saved scene timings and the Ready-phase attack request above were checked against the Unity project. The moving-enemy duel is pending implementation and playtest.

## Code review and rewrite decisions

| Area | Finding and recommended change |
| --- | --- |
| **Movement and look** | Keep the custom motor and its ground-clearance correction. The airborne slide path flattens every contact normal and returns a position without reconciling stored velocity. If a ceiling or corner regression appears, repair that case and rerun the route. When control handling changes, separate reading input and applying camera look from motor simulation. Move the frame cap to project startup when revisiting frame timing. |
| **Aim and reticle** | Step 2 fixed the offset-pivot failure. The selector and shooter share the aim point. `CombatHud` listens for lock changes and colors the existing ring. The ring-edge test protects the current calibration across aspect ratios. |
| **Hit detection** | Step 2 configured projectile travel for Default, Target and Player. `CombatRaycast` skips the shooter’s hierarchy and ordinary triggers. Damageable trigger hitboxes can receive hits through their parent actor. Pooled projectile colliders use Ignore Raycast. |
| **Weapon and projectile code** | The pool resets the shooter and shot data on reuse. A muzzle impact can block a camera-selected point. Both weapons now use the same firing operation, with independent cooldowns and aim modes. Gravity and piercing are disabled on the tested round. Verify them when a planned weapon needs either behavior. |

**Controller readability and Inspector layout · 1 December 2026.** `PlayerController` groups its settings under References, Ground movement, Air movement, Jump and dash, Collision, and Camera look. A tooltip explains the capsule clearance set by `skinWidth`. The cleanup removed the unused aim field, frame counter and old experiments. The collision methods call per-frame travel `displacement`.

Unity 6000.5.2f1 compiled the cleanup with zero console errors. The player prefab still loads ground speed 15, dash impulse 50 and step height 0.3, with both controller references assigned. Four temporary Play Mode checks on a saved copy of Prototype Map passed for a shallow ramp, a 25 cm step, jumping and landing, low-ceiling contact, an air dash into a corner, and camera turning. The original and cleaned controllers had identical results across all 25 Play Mode cases, including 12 existing combat test failures.

The owner tested the controller cleanup and reported no issues on 2 December 2026. The project switched to Input System Package (New) before the shared boost energy experiment. [Current input setup](#/mech-prototype/1)

## Architecture for this prototype

- **Player aim and firing order.** `PlayerAimAndFire` samples the Attack action during `Update`. The scene connects the player camera’s Brain Updated event to `OnCameraUpdated`. Once Cinemachine has applied its pose, that callback refreshes lock and passes the current world aim point to the weapon if a shot is due. The HUD reacts to lock changes. Projectile travel stays in `BulletManager.Update`. [Decision D-011](#/mech-prototype/3)

- **Component composition.** Give the player and enemy their own health and weapon components. Player input and enemy attack logic can then drive the same weapon code. Only the player needs a camera and reticle.
- **Composition Root and manual dependency injection.** Use the Prototype Map scene setup as the place that connects the duel. Assign each weapon its projectile pool and the HUD the actors it observes through Inspector references. If enemies later spawn at runtime, wire their spawner here and let it pass the target and pool to each new enemy. Keep win, loss and retry in the encounter controller. If setup is repeated across encounters, evaluate Reflex at this wiring point so gameplay components can keep receiving their dependencies directly. [Composition Root by Mark Seemann](https://blog.ploeh.dk/2011/07/28/CompositionRoot/)
- **Use ScriptableObject architecture (SOAP) selectively.** Treat the existing `BulletType` as a shared definition for base damage and speed. Two guns can use the same definition while keeping independent cooldowns. Each actor owns its current health, and the pool owns in-flight projectile state. [Unity ScriptableObject manual](https://docs.unity.com/en-us/engine/6000.5/manual/scripting/fundamental-unity-types/class-scriptable-object)
- **Strategy when firing rules diverge.** Changing projectile speed or damage only requires tuning. If a later weapon charges on press and fires on release, extract the firing rule into an interchangeable behavior. Both rules can still launch shots through the existing projectile pool.
- **Observer for local notifications.** A projectile hit calls `IDamageable.TakeDamage` directly. Each actor’s health raises typed C# events such as `HealthChanged` and `Died`. The HUD and encounter controller listen to the actors they track and unsubscribe when disabled. Consider a ScriptableObject event channel when independently loaded systems need the same notification, for example if music and UI in different scenes both respond to the end of a fight.
- **Start with one HUD component and defer Model–View–Presenter (MVP).** Health owns HP, targeting owns the lock, and the encounter controller decides the outcome and handles retry. The HUD reads their initial values, listens for changes and updates the widgets. At this stage a separate presenter would mostly forward those same values. Extract one when there is a presentation rule worth testing on its own, such as which warning takes priority, or when a second HUD needs the same display logic.
- **Enemy tactics, attack and encounter flow.** Step 5 uses a Unity Behavior graph to choose between shooting, sidestepping and waiting. The attack advances through wind-up, fire and recovery in C#. The encounter independently tracks fighting, won or lost. [Decision D-009](#/mech-prototype/3)

## What the playtest decides

For each attempt, note the input device, outcome, approximate duration and one concrete moment the tester found satisfying or confusing. Ask whether they could keep the enemy in view during a dash, predict when to evade, and explain why a shot hit or missed. Capture the simplest reproduction for a problem. Use Edit Mode tests for damage arithmetic and single death notification. Use Play Mode tests for hit, cover and retry behavior alongside the movement fixtures.

**Keyboard and mouse remain the priority.** Use them for the duel and the shared boost energy playtest. Keep existing gamepad bindings and use shared Input System actions for new mechanics so they can be played with a controller later. Defer dedicated gamepad tuning and playtesting to a later milestone. [Input priority decision D-010](#/mech-prototype/3)

**Deferred gamepad checks.** The current controller normalizes movement input, so half stick deflection gives full directional input. It also treats a held right stick like a mouse delta. When gamepad playtesting begins, preserve left-stick magnitude, interpret right-stick look as a turn rate over time, and keep mouse look based on pointer delta. Test half and full stick travel and a one-second turn at 30, 60 and 120 FPS. Then run the same duel through retry with a gamepad and recheck mouse look.

### Shared boost energy · 2 December 2026

In Prototype Map, a directional dash uses up to 25 energy and delivers its full impulse whenever any energy remains. Powered climb uses 30 per second. A tap of Space uses the existing jump impulse. Holding it sustains a climb once the natural takeoff slows to the powered climb speed. Release it to fall under normal gravity. The pool holds 100 energy and refills at 40 per second after 0.75 seconds without spending, or after 2 seconds if emptied. The timer also runs in midair. Failed dash inputs leave it alone. After depletion, release and press Jump again to resume thrust once some energy returns. The HUD shows the shared bar and labels depletion, and retry starts with a full bar. [Shared boost energy decision D-014](#/mech-prototype/3)

Tune the values in **Player Controller → Boost energy**. Start with a powered climb speed of 8 m/s and acceleration of 24 m/s². Use the same opponent and Prototype Map with ground speed 15 and dash impulse 50 for comparison. Try a dash with less than 25 energy and check that it empties the bar, delivers a full dash and triggers the longer recovery. Check tap-jump, releasing and reapplying thrust, low ceilings, landing and retry. Is the trade between using the last bit of energy for a dodge and keeping the shorter recovery delay clear during the fight?

If camera or control problems dominate, repeat the same fight after changing one thing. Use the Step 5 comparison to decide whether repositioning makes cover more interesting and the attack still gives the player time to react. When the duel holds up and the question becomes what makes a second fight interesting, try two encounters using the same arena with one explicit carryover rule.

Procedural rooms, rewards, permanent progression, saves, chassis selection, four-weapon loadouts and energy, heat or stagger systems each answer later design questions. The first milestone ends when a tester can fight, retry, and tell us what should change next.
