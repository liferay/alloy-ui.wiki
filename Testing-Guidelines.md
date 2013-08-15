No single commit should go to AlloyUI source tree without tests. Exceptions are allowed for some source formatting (like renaming variables or converting spaces to tabs, etc.), but for each bugfix or for each feature added, **tests must be present**.

Tests in Alloy are done using [YUI tests](http://yuilibrary.com/yui/docs/test/), so if you want to contribute to the library, but you are not familiar with YUI tests, you may take a look [here](http://yuilibrary.com/yui/docs/test/). It is quite easy, interesting, and it does not take much time. In fact, every single minute spent on making tests will repay you and our community double. In addition to YUI tests, [Yeti](https://github.com/yui/yeti) can be used to execute the tests on multiple browsers simultaneously.

* **1) Bugfixes need annotations;**

	When tests are added (especially as part of a bug fix), in the beginning of the function there must be an annotation, pointing to the corresponding ticket, published here. For example:
 
	```
	/**
	 * Ensure all event listeners are destroyed properly.
	 *
	 * @tests AUI-1234
	 */
	```