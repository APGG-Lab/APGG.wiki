[![Logo](https://mirko.dev/apgg_logo_full.png)](Home)

* [**Home**](Home)
- [Getting Started](Getting-Started)
- [How to run APGG](Run-APGG)
- [Build from Scratch](Build-From-Scratch)
- [Config Values](ConfigValues)
- [Configuring and Running APGG](CSV-Batch-Experiments)
- [Plotting Data](https://github.com/APGG-Lab/APGG/wiki/Plotting-Data)
- [Class Structure](Class-Structure)
- [Proof of Concept Replication](https://github.com/APGG-Lab/APGG/wiki/Proof-of-Concept-Replication)
- [FAQ](FAQ)

<details>
  <summary>Class Structure & C++ Code</summary>

* Classes
  * **Archivers**
    * [Archiver](Archiver)
      * [ConfigArchiver](ConfigArchiver)
      * [LODArchiver](LODArchiver)
      * [SimpleArchiver](SimpleArchiver)

  * **Grids**
    * [Grid](Grid)
      * [DefaultGrid](DefaultGrid)
      * [SpatialGrid](SpatialGrid) 

  * **Mutators**
    * [Mutator](Mutator)
      * [RandomMutator](RandomMutator)
      * [ThresholdMutator](ThresholdMutator) 

  * **PayoffCalculators**
    * [PayoffCalculator](PayoffCalculator)
      * [AsymmetricPayoffCalculator](AsymmetricPayoffCalculator)
      * [DefaultPayoffCalculator](DefaultPayoffCalculator)
      * [GroupLevelPayoffCalculator](GroupLevelPayoffCalculator)

  * **Repopulators**
    * [Repopulator](Repopulator)
      * [ProportionateRepopulator](ProportionateRepopulator)
      * [RandomRepopulator](RandomRepopulator)
      * [SpatialRepopulator](SpatialRepopulator)

  * **Selectors**
    * [Selector](Selector)
      * [EliteSelector](EliteSelector)
      * [RandomSelector](RandomSelector)  

  * **World**
    * [World Class](World-Class)
</details>
