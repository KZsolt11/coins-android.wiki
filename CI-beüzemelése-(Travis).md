# Travis beüzemelése:
Hogy megfelelően lefordítsa és tesztelje a projektünket a Travis létre kell hozni egy configurációs fájlt.

### **.travis.yml:**
* language: android
* android:
*   components:
*     - build-tools-21.0.0
*     - android-19
* script:
* - chmod +x ./gradlew

a gradlew fájlhoz kellett egy futtatási jogot adni, mert erre hibát kaptunk 