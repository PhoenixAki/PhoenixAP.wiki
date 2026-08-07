# Extra Information
This page is only necessary if you want to know more about the internal logic used by the randomizer when generating seeds. This is very lengthy (as if the other pages aren't already long enough, I know...) for the sake of thoroughness, mostly so that I can refer back to this to remind myself of the logic used before too much time passes and it all leaves my brain 😂

The 2.0 update introduced 2 different complete, game-wide redesigns of the logical regions used by the randomizer to split up both item locations and "gem events", which are internal locations (the player does not normally see them) that inform the randomizer how many gems are accessible to the player. I tried to use a mentality of "only expect the player to do what an average player would consider doing" but it's very hard to judge that, as someone who has played *way* too much AHT in recent history.

# Logical Regions
This is a listing of all internal region names used in the randomizer. In most cases, the names inform what areas of the level they include.
## Dragon Kingdom
- **Dragon Village**: DVEntry, DVGnastyCave, DVByrdLower, DVByrdUpper, DVLabSecret, DVHunterPreGlide, DVHunterPostGlide, DVOutsideBallGadget, and DVTunnelToCroc.
- **Crocovile Swamp**: CSPyramidAndTemple, CSWest, CSInsideTemple, CSInsideTempleElectric, CSEast, CSEastPoles, CSTree, CSAboveElder, and CSFredneck.
- **Dragonfly Falls**: DFBallGadget, DFEntry, DFSteepCanyon, DFAfterVultures, DFLGDoorEntry, DFLGDoorShop, DFElderStatue, DFCoveShop, DFCoveAboveShop, DFCove, and DFHunter.
## Lost Cities
- **Coastal Remains**: CREntry, CRWateryTomb, CRPiranhas, CRLGDoor, CRCannon, CRWindmills, CRCloudyElevator, CROttoPool, and CRWest.
- **Cloudy Domain**: CDEntry, CDCenter, CDOutsideElder, CDInsideElder, CRNorthEast, CDNorthWest, CDSouthWest, CDEndlessPlatforms, CDTallestTowerLower, CDTallestTowerUpper, and CDBallGadget.
- **Sunken Ruins**: SREntry, SRSwim1, SRSwim2, SRAfterSwim2, SRDepthsEntry, SRDepthsUpper, SRDepthsLower, SRToxicSwim1, SRToxicSwim2, SRToxicSwimAbove, SRToxicRise, and SRReturnToStart.
## Icy Wilderness
- **Frostbite Village**: FVEntry1, FVRedChamber, FVElectricGate, FVHeadingToCamp, FVIcyCamp, FVIcyCampUpper, FVReturnFromIC, FVEntry2, FVLGDoorEntry, FVLGDoorDJ, FVLGDoorGlide, and FVEast.
- **Gloomy Glacier**: GGEntry. Full level is one region as there are no logical blockers to doing the full level. as Hunter.
- **Ice Citadel**: ICCourtyardLower, ICCourtyardUpper, ICPastWaterGate, ICElderRoom, ICSuperchargeShop, ICUseSupercharge, ICDrawbridge, ICRoyal, ICRoyalBack, ICRoyalCannon, and ICRoyalToCourtyard.
## Volcanic Isle
- **Stormy Beach**: SBEntryLower, SBShop, SBEntryUpper, and SBCaveUpper.
- **Molten Mount**: MMEntryUpper, MMEntryLower, MMVillage, MMVillageImps, MMPostVillage, MMAfterPoles, MMBridgeEntry, MMBridge, MMBridgePoles, MMPostBridge, MMLumberEntry, MMNorth, MMLumber, MMPostLumber, and MMNorthEast.
- **Magma Falls**: MFtEntry, MFtCenter, MFtSouth, MFtWallKickLower, MFtWallKickUpper, MFtBallGadgetEntry, MFBallGadget, MFbEntry, MFbSouthEast, MFbBeforeImpRoom, MFbImpRoom, and MFbSparxShop.
- **Dark Mine**: DMEntry, DMLGDoor, DMAfterRocks, DMCaged, DMAfterCaged, DMBeforeIcePoles, DMSeeSaw, DMSeeSawShop, and DMGreenPoles.
- **Red's Laboratory**: RLEntry, RLCenter, RLSouthWest, RLMechaRed, RLNorthEast1, RLNorthEast2, RLNorthEast2Above, RLNorthEast3, RLNorthEast4, RLNorthWest1, RLNorthWest2, RLSouthEast1, RLSouthEast2, and RLSouthEast3.

