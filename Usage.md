**Usage**

Download and Install the android emulator base on the guidance [Genymotion](https://www.genymotion.com/download/) or [Android Emulator](https://developer.android.com/studio/run/emulator).

Make sure the emulator is available by checking with `adb devices`, for more detail info please check the adb command on ADB Shell guidance.

Make sure Robot Framework is able to run by execute `robot --version` and it will get the Robot Framework version as a result.

Create a file (sample.robot).
Import __Mykonos__ Library on the Robot Framework Test Suite.

Write test case base on Robot Framework guidance.

**Selector Support:**

text, textContains, textMatches, textStartsWith

className, classNameMatches

description, descriptionContains, descriptionMatches, descriptionStartsWith

checkable, checked, clickable, longClickable

scrollable, enabled,focusable, focused, selected

packageName, packageNameMatches

resourceId, resourceIdMatches

index, instance