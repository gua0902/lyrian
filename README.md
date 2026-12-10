# Lyrian

用英文歌詞練單字的 Android App。輸入歌手和歌名，把歌詞挖成空格，填完看正確率，答錯的字收進字庫複習。

還在開發中。AI 功能的介面先做好了，底層還沒接通，現在填金鑰也不會真的呼叫服務。

## 功能

- **歌曲搜尋**：填歌手與歌名，歌詞來自 LRCLIB，封面來自 iTunes。
- **歌詞填空**：一句挖兩個空。太常見的字（冠詞、代名詞、助動詞這類）和專有名詞先濾掉，不拿來考；一首歌挖不滿題數時會直接跟你說，不硬湊。
- **即時批改**：每題送出就有對錯，練習結束顯示得分與正確率。
- **字庫**：結果頁按「＋」收藏單字，分成待複習與已掌握。單字詳情有字義和它在歌詞裡的原句。
- **學習紀錄**：連續學習天數、累積總分、今天要複習幾個字。
- **離線詞典**：ECDICT 的資料打包在 App 裡，查字不用連網。
- **播放**：內嵌 YouTube 播放器，歌詞時間軸跟著音樂走。切到別的 App 會暫停，不做背景播放。
- **AI 設定**：可以填自己的 LLM API 金鑰，金鑰加密存在裝置上，多把會輪替。底層服務目前還是停用實作，介面先做起來。

## 使用方式

1. 輸入歌手和歌名，選一首歌。
2. 跟著歌詞把空格填完，每題送出馬上知道對錯。
3. 練習結束看得分和正確率，把想記的字按「＋」收進字庫。
4. 之後在字庫裡複習，待複習和已掌握分開看。

## 隱私

沒有帳號。字庫和學習紀錄只存在這台裝置。會連外的情況只有三種：

- 搜尋歌詞：LRCLIB
- 抓專輯封面：iTunes
- 使用 AI 功能：你自己的金鑰

## 需求

- Android 8.0（API 26）以上
- 開發用 JDK 17，compileSdk 36

## 建置

用 Android Studio 打開專案會自動產生 `local.properties`。手動建的話，在專案根目錄建立 `local.properties` 指向本機的 Android SDK：

```properties
# Windows
sdk.dir=C\:\\Users\\<帳號>\\AppData\\Local\\Android\\Sdk
# macOS / Linux
# sdk.dir=/path/to/Android/Sdk
```

常用指令：

```bat
gradlew.bat :app:compileDebugKotlin    :: 只編譯，回饋最快
gradlew.bat :app:testDebugUnitTest     :: JVM 單元測試，不需要裝置
gradlew.bat :app:assembleDebug         :: 產出 APK
```

APK 在 `app/build/outputs/apk/debug/`。`gradlew.bat :app:connectedDebugAndroidTest` 要接實機才能跑。

## 專案結構

```text
app/src/main/java/com/antigravity/lyrian/
  ui/screens/<feature>/    畫面與 ViewModel
  domain/                  純 Kotlin 邏輯，直接寫 JVM 測試
  data/local/              Room
  data/remote/             Retrofit（LRCLIB、iTunes）
  data/lexicon/            離線詞典
app/src/main/assets/data   詞典、CEFR 等級、詞形還原資料
tools/                     整理詞典資料的 Python 腳本
```

`docs/` 裡是開發過程留下的紀錄，有幾份是舊架構時期的文件，內容跟現在的原生 Kotlin 版本對不上。現況以 `AGENTS.md` 和程式碼為準，舊文件就當歷史紀錄看。

## 授權

- 程式碼：MIT，見 [LICENSE](LICENSE)
- 詞典資料：[ECDICT](https://github.com/skywind3000/ECDICT)
- 字體：假粉圓體，OFL，見 [docs/licenses/FakePearl-OFL.txt](docs/licenses/FakePearl-OFL.txt)
