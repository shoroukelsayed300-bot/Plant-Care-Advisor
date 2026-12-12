# Plant Care Advisor

**Course:** Fundamentals of Artificial Intelligence (CF321)  
**Project:** Project 2 – Knowledge Representation and Reasoning

## 1. Problem and Intended Users

Plant owners or beginners may need quick guidance about a plant's modeled water, sunlight, and soil requirements. The ontology represents a small sample knowledge base and classifies plants from their asserted care facts.

The data is illustrative and is not professional horticultural advice.

## 2. Questions the System Answers

- Which plants have low, moderate, or high water requirements?
- Which plants require indirect or direct sunlight?
- Which plants grow in well-drained or moist soil?
- Which modeled plants are indoor or outdoor plants?

## 3. Files

- `PlantCareOntology.owl` – Main OWL ontology in RDF/XML; open this in Protégé.
- `PlantCareOntology.ttl` – Equivalent Turtle serialization for inspection.
- `data/plant_sample_data.csv` – Human-readable sample data.
- `queries/DL_Queries.txt` – DL Query expressions and their purpose.
- `tests/test_cases.md` – Expected tests, actual results, and change-test procedure.
- `tests/structural_verification.txt` – Automated syntax and structure checks performed on the generated OWL file.

## 4. Ontology Model

### Main Classes

`Plant` has subclasses `IndoorPlant` and `OutdoorPlant`.

Specific plant classes:

- Indoor: `SnakePlant`, `AloeVera`, `PeaceLily`
- Outdoor: `Rose`, `Cactus`

### Requirement Classes

**Water:**
- `LowWater`
- `ModerateWater`
- `HighWater`

**Sunlight:**
- `LowLight`
- `IndirectLight`
- `DirectLight`

**Soil:**
- `WellDrainedSoil`
- `MoistSoil`

### Object Properties

- `hasWaterRequirement`: Plant → WaterRequirement
- `hasSunlightRequirement`: Plant → SunlightRequirement
- `growsIn`: Plant → SoilType

### Data Properties

- `wateringIntervalDays`: integer
- `scientificName`: string
- `careNote`: string

### Reasoning Definitions

The ontology defines equivalent classes such as:

`LowWaterPlant ≡ Plant and (hasWaterRequirement some LowWater)`

This means any individual known to be a Plant and linked through `hasWaterRequirement` to an individual belonging to `LowWater` can be classified by a reasoner as a member of `LowWaterPlant`.

Similar definitions are included for moderate/high water, indirect/direct sunlight, and soil categories.

## 5. Open in Protégé and Run the Reasoner

1. Open Protégé Desktop 5.6.9.
2. Select File → Open.
3. Choose `PlantCareOntology.owl` from the project folder.
4. Check that the ontology loads and that the class hierarchy is visible.
5. Select Reasoner → HermiT.
6. Select Reasoner → Start reasoner.
7. Check the inferred classifications in the class hierarchy and individual descriptions.
8. Open Window → Tabs → DL Query.
9. Enter a query from `queries/DL_Queries.txt` and click Execute.
10. Select Instances when you want to display matching individuals.

## 6. Demonstrate an Inferred Conclusion

**Example:**

Asserted facts:
- `SnakePlant1` is a `SnakePlant`.
- `SnakePlant` is a subclass of `IndoorPlant`, which is a subclass of `Plant`.
- `SnakePlant1 hasWaterRequirement LowWater1`.
- `LowWater1` is a `LowWater`.

Logical definition:

`LowWaterPlant ≡ Plant and (hasWaterRequirement some LowWater)`

Expected inference:

HermiT classifies `SnakePlant1` as a `LowWaterPlant`.

Also, `SnakePlant1` is an `IndoorPlant` and a `Plant` through the subclass hierarchy.

## 7. Change-One-Fact Demonstration

Follow Test T5 in `tests/test_cases.md`:

1. Remove the old low-water assertion for `SnakePlant1`.
2. Add a moderate-water assertion.
3. Run HermiT again.
4. Check the `ModerateWaterPlant` classification.
5. Repeat the water-category queries.
6. Record screenshots and actual outputs.

The test was performed in Protégé. After changing the water requirement, `SnakePlant1` appeared as a `ModerateWaterPlant`.

The original water assertion was then restored.

## 8. Important Modeling Note

OWL follows an open-world assumption and does not assume that missing facts are false.

The change test explicitly removes the old assertion before adding a new one. This avoids leaving both requirement facts asserted.

## 9. Verification Status

- The generated RDF/XML file was parsed successfully.
- Automated structural checks confirmed the presence of the main classes, properties, sample individual assertions, and defined inference classes.
- HermiT was started successfully in Protégé.
- DL Query was executed successfully for `Plant`, `LowWaterPlant`, `HighWaterPlant`, and `IndirectSunlightPlant`.
- The `LowWaterPlant` query returned `SnakePlant1`, `AloeVera1`, and `Cactus1`.
- The changed-fact test successfully classified `SnakePlant1` as a `ModerateWaterPlant`.
- The original water assertion was restored after the test.
- The `WellDrainedSoilPlant` test for `AloeVera1` still needs direct verification in Protégé.

## 10. Suggested Live-Demo Sequence

1. Open the ontology in Protégé.
2. Show the `Plant` class hierarchy.
3. Show `hasWaterRequirement` and its domain and range.
4. Show `SnakePlant1` and its water assertion.
5. Show the `LowWaterPlant` equivalent-class definition.
6. Start HermiT and query `LowWaterPlant`.
7. Explain the inferred membership.
8. Change `SnakePlant1`'s water assertion as described above.
9. Rerun HermiT and show the changed classification.
10. Restore the original assertion.

## 11. Scope and Limitations

This is a compact academic knowledge-representation demonstration with five plant examples.

Care intervals and notes are sample values, not universal recommendations. The ontology does not diagnose plant health or account for climate, season, pot size, or local growing conditions.