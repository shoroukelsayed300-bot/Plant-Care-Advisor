# Plant Care Advisor – Test Cases

## T1 – Low Water Plant Classification
**Input:** SnakePlant1 hasWaterRequirement LowWater1.  
**Expected Result:** SnakePlant1 is classified as LowWaterPlant.  
**Actual Result:** SnakePlant1 appeared under LowWaterPlant after running HermiT.  
**Status:** PASS

## T2 – Indirect Sunlight Classification
**Input:** SnakePlant1 hasSunlightRequirement IndirectLight1.  
**Expected Result:** SnakePlant1 is classified as IndirectSunlightPlant.  
**Actual Result:** SnakePlant1 appeared under IndirectSunlightPlant.  
**Status:** PASS

## T3 – Well-Drained Soil Classification
**Input:** Plants assigned to WellDrainedSoil1.  
**Expected Result:** SnakePlant1, AloeVera1, Rose1, and Cactus1 are classified as WellDrainedSoilPlant.  
**Actual Result:** DL Query returned all four expected individuals.  
**Status:** PASS

## T4 – Low Water Plant Query
**Input:** DL Query: `:LowWaterPlant`  
**Expected Result:** SnakePlant1, AloeVera1, and Cactus1.  
**Actual Result:** DL Query returned the three expected individuals.  
**Status:** PASS

## T5 – Changed Fact Test
**Original Fact:** SnakePlant1 hasWaterRequirement LowWater1.  
**Changed Fact:** SnakePlant1 hasWaterRequirement ModerateWater1.  
**Expected Result:** After removing the original assertion and adding the new assertion, HermiT should classify SnakePlant1 as ModerateWaterPlant.  
**Actual Result:** After changing the assertion and running HermiT, SnakePlant1 appeared under ModerateWaterPlant.  
**Status:** PASS

## Additional DL Query Tests

### T6 – Indoor Plant Query
**Query:** `:IndoorPlant`  
**Expected Result:** AloeVera1, PeaceLily1, and SnakePlant1.  
**Actual Result:** DL Query returned all three expected individuals.  
**Status:** PASS

### T7 – Moderate Water Plant Query
**Query:** `:ModerateWaterPlant`  
**Expected Result:** Rose1.  
**Actual Result:** DL Query returned Rose1.  
**Status:** PASS

## Test Summary

- T1: PASS
- T2: PASS
- T3: PASS
- T4: PASS
- T5: PASS
- T6: PASS
- T7: PASS

The ontology was tested using the HermiT reasoner and DL Query in Protégé.