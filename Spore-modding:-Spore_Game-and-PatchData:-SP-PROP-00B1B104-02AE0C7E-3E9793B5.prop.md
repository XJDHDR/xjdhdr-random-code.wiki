##  Table of Contents
- [description (string16)](#description--string16-)
- [universeSimulatorNewEventFrequency (float)](#universesimulatorneweventfrequency--float-)
- [universeSimulatorMaxEventCount (float)](#universesimulatormaxeventcount--float-)
- [universeSimulatorArtifactFrequency (float)](#universesimulatorartifactfrequency--float-)
- [universeSimulatorArtifactMinTime (float)](#universesimulatorartifactmintime--float-)
- [universeSimulatorMaxArtifactsPerPlanet (int32)](#universesimulatormaxartifactsperplanet--int32-)
- [universeSimulatorGenericPressureFrequency (float)](#universesimulatorgenericpressurefrequency--float-)
- [universeSimulatorPirateRaidMinTime (float)](#universesimulatorpirateraidmintime--float-)
- [universeSimulatorPirateRaidFrequency (float)](#universesimulatorpirateraidfrequency--float-)
- [universeSimulatorPirateRaidDefendedRatio (int32)](#universesimulatorpirateraiddefendedratio--int32-)
- [universeSimulatorWarAttackMinTime (float)](#universesimulatorwarattackmintime--float-)
- [universeSimulatorWarAttackFrequency (float)](#universesimulatorwarattackfrequency--float-)
- [universeSimulatorgrobTeaseAttackFrequency (float)](#universesimulatorgrobteaseattackfrequency--float-)
- [universeSimulatorgrobTeaseAttackMinTime (float)](#universesimulatorgrobteaseattackmintime--float-)
- [universeSimulatorgrobWarAttackFreqExtremelyAware (float)](#universesimulatorgrobwarattackfreqextremelyaware--float-)
- [universeSimulatorgrobWarAttackFreqVeryAware (float)](#universesimulatorgrobwarattackfreqveryaware--float-)
- [universeSimulatorgrobWarAttackFreqAware (float)](#universesimulatorgrobwarattackfreqaware--float-)
- [universeSimulatorgrobWarAttackMinTime (float)](#universesimulatorgrobwarattackmintime--float-)
- [universeSimulatorPirateRaidAllyFrequency (float)](#universesimulatorpirateraidallyfrequency--float-)
- [universeSimulatorPirateRaidAllyMinTime (float)](#universesimulatorpirateraidallymintime--float-)
- [universeSimulatorPirateRaidPlunderFrequency (float)](#universesimulatorpirateraidplunderfrequency--float-)
- [universeSimulatorPirateRaidPlunderMinTime (float)](#universesimulatorpirateraidplundermintime--float-)
- [nearbyEmpiresSearchRadius (float)](#nearbyempiressearchradius--float-)
- [universeSimulatorBiosphereCollapseTime (float)](#universesimulatorbiospherecollapsetime--float-)
- [universeSimulatorBiosphereCollapseFrequency (float)](#universesimulatorbiospherecollapsefrequency--float-)
- [universeSimulatorMinTimeBetweenDisasters (int32)](#universesimulatormintimebetweendisasters--int32-)
- [universeSimulatorMinTimeAfterColonyPlacement (int32)](#universesimulatormintimeaftercolonyplacement--int32-)
- [grobShockDuration (float)](#grobshockduration--float-)
- [grobThresholdNotAware (float)](#grobthresholdnotaware--float-)
- [grobThresholdAware (float)](#grobthresholdaware--float-)
- [grobThresholdVeryAware (float)](#grobthresholdveryaware--float-)
- [grobThresholdExtremelyAware (float)](#grobthresholdextremelyaware--float-)
- [grobAwarenessDecayRate (float)](#grobawarenessdecayrate--float-)
- [grobAwarenessAdjustmentAngeredgrob (float)](#grobawarenessadjustmentangeredgrob--float-)
- [grobAwarenessAdjustmentVisitedgrobPlanet (float)](#grobawarenessadjustmentvisitedgrobplanet--float-)
- [grobAwarenessAdjustmentVisitedgrobStar (float)](#grobawarenessadjustmentvisitedgrobstar--float-)
- [grobAwarenessAdjustmentVisitedStarNeargrob (float)](#grobawarenessadjustmentvisitedstarneargrob--float-)
- [grobAwarenessAdjustmentEnteredgrobStar (float)](#grobawarenessadjustmententeredgrobstar--float-)
- [grobAwarenessAdjustmentAttackedgrobUFO (float)](#grobawarenessadjustmentattackedgrobufo--float-)
- [grobAwarenessCap (float)](#grobawarenesscap--float-)
- [grobDetectionRadius (float)](#grobdetectionradius--float-)
- [grobDelayBetweenHighAwarenessUpdates (float)](#grobdelaybetweenhighawarenessupdates--float-)
- [universeSimulatorHappinessDisasterMinTime (float)](#universesimulatorhappinessdisastermintime--float-)
- [universeSimulatorHappinessDisasterFrequency (float)](#universesimulatorhappinessdisasterfrequency--float-)
- [loyaltyBoosterTimeBonusFactor (float)](#loyaltyboostertimebonusfactor--float-)
- [bioStabilizerInfectionTimeBonusFactor (float)](#biostabilizerinfectiontimebonusfactor--float-)
- [bioStabilizerCollapseTimeBonusFactor (float)](#biostabilizercollapsetimebonusfactor--float-)
- [uberTurretProtectionFactor (float)](#uberturretprotectionfactor--float-)
- [universeSimBuildingsForTargetingHomePlanet (int32)](#universesimbuildingsfortargetinghomeplanet--int32-)
- [empireDetectionRadius (float)](#empiredetectionradius--float-)
- [empireAwarenessDecayRate (float)](#empireawarenessdecayrate--float-)
- [empireAwarenessCap (float)](#empireawarenesscap--float-)
- [empireThresholdExtremelyAware (float)](#empirethresholdextremelyaware--float-)
- [empireThresholdVeryAware (float)](#empirethresholdveryaware--float-)
- [empireThresholdAware (float)](#empirethresholdaware--float-)
- [empireThresholdNotAware (float)](#empirethresholdnotaware--float-)
- [empireAwarenessAdjustmentVisitedStarNearEmpire (float)](#empireawarenessadjustmentvisitedstarnearempire--float-)
- [empireAwarenessAdjustmentAttackedEmpireUFO (float)](#empireawarenessadjustmentattackedempireufo--float-)
- [empireAwarenessAdjustmentEnteredEmpireStar (float)](#empireawarenessadjustmententeredempirestar--float-)
- [empireAwarenessAdjustmentVisitedEmpireStar (float)](#empireawarenessadjustmentvisitedempirestar--float-)
- [empireAwarenessAdjustmentVisitedEmpirePlanet (float)](#empireawarenessadjustmentvisitedempireplanet--float-)
- [empireAwarenessAdjustmentAngeredEmpire (float)](#empireawarenessadjustmentangeredempire--float-)
- [empireAwarenessAdjustmentPlacedColony (float)](#empireawarenessadjustmentplacedcolony--float-)
- [galaxyInterceptRange (float)](#galaxyinterceptrange--float-)
- [galaxyInterceptFireRange (float)](#galaxyinterceptfirerange--float-)
- [galaxyInterceptDamage (float)](#galaxyinterceptdamage--float-)
- [recentDeathConversationDuration (float)](#recentdeathconversationduration--float-)
<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>
***

### description (string16)
* Default = Universe Simulator Tuning
* --add description--

### universeSimulatorNewEventFrequency (float)
* Default = 120
* --add description--

### universeSimulatorMaxEventCount (float)
* Default = 100
* --add description--

### universeSimulatorArtifactFrequency (float)
* Default = 180
* --add description--

### universeSimulatorArtifactMinTime (float)
* Default = 60
* --add description--

### universeSimulatorMaxArtifactsPerPlanet (int32)
* Default = 1
* --add description--

### universeSimulatorGenericPressureFrequency (float)
* Default = -1
* --add description--

### universeSimulatorPirateRaidMinTime (float)
* Default = 600
* --add description--

### universeSimulatorPirateRaidFrequency (float)
* Default = 1200
* --add description--

### universeSimulatorPirateRaidDefendedRatio (int32)
* Default = 501
* --add description--

### universeSimulatorWarAttackMinTime (float)
* Default = 300
* --add description--

### universeSimulatorWarAttackFrequency (float)
* Default = 900
* --add description--

### universeSimulatorgrobTeaseAttackFrequency (float)
* Default = 900
* --add description--

### universeSimulatorgrobTeaseAttackMinTime (float)
* Default = 300
* --add description--

### universeSimulatorgrobWarAttackFreqExtremelyAware (float)
* Default = 120
* --add description--

### universeSimulatorgrobWarAttackFreqVeryAware (float)
* Default = 240
* --add description--

### universeSimulatorgrobWarAttackFreqAware (float)
* Default = 240
* --add description--

### universeSimulatorgrobWarAttackMinTime (float)
* Default = 240
* --add description--

### universeSimulatorPirateRaidAllyFrequency (float)
* Default = 900
* --add description--

### universeSimulatorPirateRaidAllyMinTime (float)
* Default = 300
* --add description--

### universeSimulatorPirateRaidPlunderFrequency (float)
* Default = 1200
* --add description--

### universeSimulatorPirateRaidPlunderMinTime (float)
* Default = 600
* --add description--

### nearbyEmpiresSearchRadius (float)
* Default = 30
* --add description--

### universeSimulatorBiosphereCollapseTime (float)
* Default = 1200
* --add description--

### universeSimulatorBiosphereCollapseFrequency (float)
* Default = 600
* --add description--

### universeSimulatorMinTimeBetweenDisasters (int32)
* Default = 120
* --add description--

### universeSimulatorMinTimeAfterColonyPlacement (int32)
* Default = 300
* --add description--

### grobShockDuration (float)
* Default = 100
* --add description--

### grobThresholdNotAware (float)
* Default = 0
* --add description--

### grobThresholdAware (float)
* Default = 1
* --add description--

### grobThresholdVeryAware (float)
* Default = 5
* --add description--

### grobThresholdExtremelyAware (float)
* Default = 10
* --add description--

### grobAwarenessDecayRate (float)
* Default = 0.001
* --add description--

### grobAwarenessAdjustmentAngeredgrob (float)
* Default = 5
* --add description--

### grobAwarenessAdjustmentVisitedgrobPlanet (float)
* Default = 0
* --add description--

### grobAwarenessAdjustmentVisitedgrobStar (float)
* Default = 1
* --add description--

### grobAwarenessAdjustmentVisitedStarNeargrob (float)
* Default = 1
* --add description--

### grobAwarenessAdjustmentEnteredgrobStar (float)
* Default = 0
* --add description--

### grobAwarenessAdjustmentAttackedgrobUFO (float)
* Default = 1
* --add description--

### grobAwarenessCap (float)
* Default = 50
* --add description--

### grobDetectionRadius (float)
* Default = 8
* --add description--

### grobDelayBetweenHighAwarenessUpdates (float)
* Default = 300
* --add description--

### universeSimulatorHappinessDisasterMinTime (float)
* Default = 90
* --add description--

### universeSimulatorHappinessDisasterFrequency (float)
* Default = 90
* --add description--

### loyaltyBoosterTimeBonusFactor (float)
* Default = 3
* --add description--

### bioStabilizerInfectionTimeBonusFactor (float)
* Default = 3
* --add description--

### bioStabilizerCollapseTimeBonusFactor (float)
* Default = 3
* --add description--

### uberTurretProtectionFactor (float)
* Default = 0.85
* --add description--

### universeSimBuildingsForTargetingHomePlanet (int32)
* Default = 40
* --add description--

### empireDetectionRadius (float)
* Default = 5
* --add description--

### empireAwarenessDecayRate (float)
* Default = 0
* --add description--

### empireAwarenessCap (float)
* Default = 50
* --add description--

### empireThresholdExtremelyAware (float)
* Default = 10
* --add description--

### empireThresholdVeryAware (float)
* Default = 5
* --add description--

### empireThresholdAware (float)
* Default = 1
* --add description--

### empireThresholdNotAware (float)
* Default = 0
* --add description--

### empireAwarenessAdjustmentVisitedStarNearEmpire (float)
* Default = 1
* --add description--

### empireAwarenessAdjustmentAttackedEmpireUFO (float)
* Default = 1
* --add description--

### empireAwarenessAdjustmentEnteredEmpireStar (float)
* Default = 0
* --add description--

### empireAwarenessAdjustmentVisitedEmpireStar (float)
* Default = 1
* --add description--

### empireAwarenessAdjustmentVisitedEmpirePlanet (float)
* Default = 0
* --add description--

### empireAwarenessAdjustmentAngeredEmpire (float)
* Default = 5
* --add description--

### empireAwarenessAdjustmentPlacedColony (float)
* Default = 1
* --add description--

### galaxyInterceptRange (float)
* Default = 3
* --add description--

### galaxyInterceptFireRange (float)
* Default = 3
* --add description--

### galaxyInterceptDamage (float)
* Default = 30
* --add description--

### recentDeathConversationDuration (float)
* Default = 120
* --add description--
