# Travis beüzemelése:
Hogy megfelelően lefordítsa és tesztelje a projektünket a Travis létre kell hozni egy configurációs fájlt.

### **.travis.yml:**
* * _language: android_
* * _android:_
* *   _components:_
* *     _- build-tools-21.0.0_
* *     _- android-19_
* * _script:_
* * _- chmod +x ./gradlew_

a gradlew fájlhoz kellett egy futtatási jogot adni, mert erre hibát kaptunk 