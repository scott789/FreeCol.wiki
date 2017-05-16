# 3. Features to be Tested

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

Using JArchitect, we were able to view various code metrics for FreeCol, some of which uncovered potential quality issues affecting how the game runs. 

![](https://github.com/scott789/FreeCol/blob/master/TestingMetrics/JArchitect.png)

Some of these code metrics included rules that were broken by the code style. Some of these violations were:
* Types too big
* Methods too complex
* Methods with too many parameters
* Methods too complex
* Methods too big
* Methods with too many local variables

Issues related to these violations are noted in the issue tracker.

***

Using JaCoCo tests, we were able to run automated tests in the ANT build file. Most of these tests failed, but the ones that did pass were successful. A screenshot of the summary output for these tests is below.

![](https://github.com/scott789/FreeCol/blob/master/TestingMetrics/JaCoCo.png)

No issues to report from these tests.

***

Potentially memory leaks were to be found using the Eclipse Memory Analyzer. This tool evaluates the code and identifies packages that might cause memory leaks and hurt performance of the game.

![](https://github.com/scott789/FreeCol/blob/master/TestingMetrics/Eclipse-Memory-Analysis/pages/chart11.png)

As seen here, the sun.misc.Launcher$AppClassLoader classloader was the number 1 suspect for memory leakage.

***

General Java coding style conventions were to be tested using the CheckStyle eclipse plugin. This tool evaluates the code and returns suggestions to keep the coding style up to date with current conventions.

**Conventions to be tested**
* Correct indention
* No useless whitespace
* Correct usage of new lines for the code if it is too long

***

The FreeCol.java class was noted to be excessively large and have some very complex methods. These methods surely have high Cyclomatic Complexities. The Cyclomatic Complexity of the handleArgs was too be tested using the PMD eclipse plugin.

* Cyclomatic complexity of handleArgs() method noted to be 60 before refactor.