# Features to be Tested

3. FEATURES TO BE TESTED
_(Identify all software features and combinations of software features to be tested. Identify the test design specifications associated with each feature and each combination of features.)_

***

Upon usage of JDepend, we determined that the following classes were both the most deviant from desirable Abstractness/Instability ratios, and were the most responsible for functionality used by other classes. That means these classes should be looked at:

* common.model
* common.util
* common.io

***

Upon usage of Codecity, we determined that the following classes were both overly complex and impact the performance of the program most:

* Player - Contains 215 duplicate lines of code and 253 methods
![](https://github.com/scott789/FreeCol/blob/master/TestingMetrics/codecityplayer.png)

* Unit - Contains 317 duplicate lines of code and 242 methods![](https://github.com/scott789/FreeCol/blob/master/TestingMetrics/codecityunit.png)

Issue trackers have been opened for these packages.

***

Upon using SourceForge Metrics, we determines that the following package/class combos contain methods with exceptionally large volumes of code:

**server.model**
* ServerPlayer
* ServerColony
* ServerRegion

**server.generator**
* SimpleMapGenerator
* TerrainGenerator
* FreeColMapLoader

**tools**
* TranslationReport
* ForestMaker
* GenerateDocumentation
* RiverMaker

***

Using SonarLint, we were able to determine potential new bugs and quality issues in our code.

![](https://github.com/scott789/FreeCol/blob/master/TestingMetrics/sonarlint.png)


***
