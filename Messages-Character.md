# Commands

## UiQueryResponse

## ListItemForSale

## SendMailToPlayer

## FillBuyOrder

## ToggleMarketplace

## JoinGroupLeader

## PlayerReady

## FetchQueueInfo
* Triggered by the UI.
* The server can respond with [FetchQueueInfo_Response](#fetchqueueinfo_response).

## MatchQueue
* Triggered by the UI function `Game.QueueForPvP`, and maybe `Game.QueueRandom`, `Game.QueueForLFG`

## ClearSavedMatchQueue

## MatchmakerSetPenalties

## MatchAccept
* Triggered by the UI function `Game.AcceptPvPMatch`

## ChallengeCreate

## ChallengeLeave

## ChallengeInvitation

## ChallengeInvitationResponse

## ChallengeInvitationSquadInfo

## ChallengeKick

## ChallengeSetReady

## ChallengeReadyCheck

## ChallengeSwapTeam

## ChallengeSetRoleAndTeam

## ChallengeSetMatchParameters

## ChallengeSetPowerPrivilege

## ChallengeStartMatch

## LFGCheckin

## LFGLeave

## MapOpened
* Triggered by the UI when the world map is opened.

## BattleframePurchased

## CollectLoot

## TempSlotAbilities

## SinAcquire_Source

## BroadcastWeaponTweaks

## MovementInput
* Sent continuously (~20 times per second) from Character BaseController with details about the character movement.
* The server response is presumed to be [ConfirmedPoseUpdate](#confirmedposeupdate) to the local player.

## MovementInputFake

## FireInputIgnored

## FireBurst
* Sent from Character CombatController when the local player presses the fire button.
* The server can use the received timestamp to update remote Character CombatView WeaponBurstFired.

## FireEnd
* Sent from Character CombatController when the local player releases the fire button.
* The server can use the received timestamp to update remote Character CombatView WeaponBurstEnded.

## FireCancel
* Sent from Character CombatController in some cases?
* The server can use the received timestamp to update remote Character CombatView WeaponBurstCancelled.

## FireWeaponProjectile
* Sent from Character CombatController when the local player weapon simulation believes a new projectile should be sent.
* The server can use the received timestamp and aim vector to send [WeaponProjectileFired](#weaponprojectilefired) for remote Character CombatView.
* This message is also sent when firing ability projectiles.

## ReportProjectileHit
* Sent from Character CombatController in some cases where the local player projectile simulation believes a projectile has hit a target.
* We don't know the full purpose of this message, there seems to be several problems with it:
  - We don't know how or if the message contents refer to the target that was actually hit.  
  - It does not always trigger. For example, it does not seem to trigger if the projectiles are fired at deployables or vehicles.
  - If there is a second target directly behind the first target, there are some cases where the client sends messages for both targets, whilst the visuals indicate only the first target being hit.
* The server can use the received information to send [ProjectileHitReported](#projectilehitreported) to remote Character CombatView.

## SelectFireMode
* Sent from Character CombatController in appropriate cases where the local player uses a weapon with an alternate fire mode and activates that fire mode by pressing/holding down alt fire.
* An example of a weapon supporting this is Heavy Machine Guns.
* The server can use the received information to update the local Character CombatController FireMode_0, and remote Character CombatView FireMode_0.

## UseScope
* Sent from Character CombatController in appropriate cases where the local player uses a weapon with a scope and activates it by pressing/holding down the scope / alt fire button.
* The server can use the received information to update the local Character CombatController FireMode_1, and remote Character CombatView FireMode_1.
* A status effect related to the scope should also be applied.

## SelectWeapon
* Sent from Character CombatController when the local player switches between their equipped weapons.
* The server can use the received information to update the local Character CombatController WeaponIndex, and remote Character CombatView WeaponIndex.

## ReloadWeapon
* Sent from Character CombatController when the local weapon simulation is reloading the weapon.
* The server can use the received timestamp to update remote Character CombatView WeaponReloaded.

## CancelReload
* Sent from Character CombatController in some cases?
* The server can use the received timestamp to update remote Character CombatView WeaponReloadCancelled.

## AcquireWeaponTarget

## LoseWeaponTarget

## NPCApplyEffect

## NPCRemoveEffect

## DockToPlayer

## ChangeLookAtTarget

## ActivateAbility

## NPCInteractWithTarget

## TargetAbility

## DeactivateAbility

## ActivateConsumable

## SetNoSpreadFlag

## ExitAttachmentRequest

## NPCSetInteractionType

## PerformEmote

## NotifyDialogScriptComplete

## PerformQuickChatCommand

## PerformTextChat

## PerformDialog

## SetDialogTag

## SetEffectsFlag

## AnimationUpdate

## SelectLoadout

## CallForHelp

## AbortCampaignMission
* Send by client when UI triggers `Player.AbortCampaignMission(missionId)`

## TryResumeTutorialChain

## DebugMission

## AssignBounties

## AbortBounty

## ActivateBounty

## ListActiveBounties

## ListActiveBountyDetails

## ListAvailableBounties

## ClearBounties

## ClearPreviousBounties

## ListPreviousBounties

## RequestRerollBounties

## TrackBounty

## SetBountyVar

## RefreshBounties

## ListAchievements

## RequestAchievementStatus

## RequestAllAchievements

## RequestMissionAvailability

## RequestNewActivity

## RequestPushMission

## LogDirectActivityRequest

## LogActivityPush

## LogLongTimeWithoutPush

## CameraPoseUpdate

## QueueUnstuck

## VehicleCalldownRequest

## DeployableCalldownRequest

## DeployableHardpointSelection

## ResourceNodeBeaconCalldownRequest

## FindNearbyResourceAreas

## GeographicalReportRequest

## UpdateChatPartyMembers

## ClientQueryInteractionStatus

## ResourceLocationInfosRequest

## DuelRequest

## PickupCarryableObjectByProximity

## DropCarryableObject

## AiError

## AiSignal

## NonDevDebugCommand

## UpdateShoppingList

## FindServiceProvider

## ClientUIEvent

## SetMovementSimulation
* Sent by the client when executing `network.interpolationDelay` in the console.

## RequestRespawn

## RequestTransfer

## VendorTokenMachineRequest

## TimedDailyRewardRequest

## SalvageRequest

## RepairRequest

## SlotModuleRequest

## UnslotAllModulesRequest

## SlotGearRequest

## SlotVisualRequest

## SlotVisualMultiRequest

## RequestSelfRevive

## RequestTeleport

## RequestFrameLevelReset

## LeaveEncounterParty

## JoinSquadLeadersArc

## LeaveArc

## JobLedgerOperation

## SeatChangeRequest

## RequestTrackerUpdate

## LootDistributionSetState

## LootDistributionSetVotes

## ResetTutorialId

## DismissTutorialId

## ClaimDailyRewardItem

## ClaimDailyRewardStreak

## BuyBackPreviousDay

## AcceptRewards

## FlushRewards

## RerollEliteLevelsAwardList

## RevertAllEliteLevelsUpgrade

## SelectEliteLevelsAward

## ResetAllEliteLevelsUpgrades_Debug

## FlushCharacterCache

## RunTeamManagerCommand
* Sent when client types /teaminvite

## NPCCombatUpdate

## BagInventorySettings

## SetSteamUserId

## EquipExperimentalLoadout

## ExecuteTinkeringPlan

## VendorPurchaseRequest

## TutorialEventTriggeredCmd

## Fabrication_FetchAllInstances

## Fabrication_FetchAllRecipes

## Fabrication_FetchInstance

## Fabrication_Start

## Fabrication_ApplyAction

## Fabrication_GenerateResult

## Fabrication_Finalize

## Fabrication_Claim

## FriendsListRequest

## UpdateFriendStatus

## ClaimBountyRewards

# Events

## MarketRequestComplete

## ReceiveWeaponTweaks

## TookDebugWeaponHitPublic

## TookDebugWeaponHit

## DebugWeaponStats

## RewardInfo

## ProgressionXpRefresh

## ReceivedDeferredXP

## PublicCombatLog

## PrivateCombatLog

## AnimationUpdated

## RaiaNPCDebugging

## WeaponProjectileFired

## AbilityProjectileFired

## ProjectileHitReported

## Stumble

## QuickChat

## ProximityTextChat

## JumpActioned

## JumpRolled

## Respawned

## CalledForHelp

## TookHit

## AlmostHit

## DealtHit

## Killed

## WarnLockTargeted

## CurrentPoseUpdate

## ConfirmedPoseUpdate

## PublicDebugMovementUpdate

## ForcedMovement

## ForcedMovementCancelled

## GrappleClimbPermission

## AbilityActivated

## AbilityFailed

## AbilityCooldowns

## NPCInteraction

## OpenMovieDialog

## PrivateDialog

## PublicDialog

## AddOrUpdateInteractives

## RemoveInteractives

## InteractionProgressed

## InteractionCompleted

## InteractedWithProgressed

## InteractedWithCompleted

## InventoryUpdate

## UnlocksUpdate

## WorkbenchUpdate

## SimulateLootPickup

## DisplayRewards

## TrackerEvent

## TrackerPulse

## PriorityTargetSet

## ResourceNodeCompletedEvent

## FoundResourceAreas

## GeographicalReportResponse

## ResourceLocationInfosResponse

## UiNamedVariableUpdate

## DuelNotification

## NewUiQuery

## UiQueryCancelled

## FetchQueueInfo_Response

## MatchQueueResponse

## ChallengeCreateResponse

## CharacterLoaded

## VendorTokenMachineResponse

## SalvageResponse

## RepairResponse

## SlotModuleResponse

## UnslotAllModulesResponse

## SlotGearResponse

## SlotVisualResponse

## SlotVisualMultiResponse

## TinkeringPlanResponse

## UnlockContentSuccess

## PushBehavior

## PopBehavior

## SelfReviveResponse

## ApplyCameraShake

## ReceivedWebUIMessage

## ExitingAttachment

## LootDistributionStartEvt

## LootDistributionUpdateEvt

## LootDistributionCompletionEvt

## ForcedWeaponSwap

## ChatPartyUpdate

## BagInventoryUpdate

## LevelUpEvent

## FactionReputationUpdate

## TutorialStateInitializeEvt

## TutorialStateUpdateEvt

## DailyLoginRewardsUpdateEvt

## Fabrication_FetchAllInstances_Response

## Fabrication_FetchAllRecipes_Response

## Fabrication_FetchInstance_Response

## Fabrication_Start_Response

## Fabrication_ApplyAction_Response

## Fabrication_GenerateResult_Response

## Fabrication_Finalize_Response

## Fabrication_Claim_Response

## PostStatEvent

## BountyRerollProductInfoUpdateEvt

## EliteLevels_InitAllFrames

## EliteLevels_InitFrame

## EliteLevels_UpgradesChanged

## EliteLevels_UnusedPointsChanged

## EliteLevels_IncreaseXp

## EliteLevels_IncreaseLevel

## EliteLevels_RerollCompleted

## EliteLevels_Initialized_Info

## FriendsListChanged

## FriendsListResponse

## PerkRespecTimerReset

