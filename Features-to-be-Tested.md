# Features to be Tested

3. FEATURES TO BE TESTED
_(Identify all software features and combinations of software features to be tested. Identify the test design specifications associated with each feature and each combination of features.)_

Using JDepend we can identify the packages with the Abstractness/Instability ratios that are most deviant from ideal. The packages that are the most in need of review are:

* common.io
* common.util
* common.model.pathfinding
* common
* common.i18n
* common.option
* common.io.sza
* commoon.resources

Upon further analysis we can see that the Ca number (how responsible this package is for the functionality of other packages) is highest for common.model, common.util, and common.io. This is good reason to focus in on these three packages for optimization of class usage.

