# DarijaDev — Quiz Programmation (APK) v11.0

Application Android **DarijaDev** b intro animée b logo chaîne YouTube. **Kolchi b Darija** — ktaba bsita, bla prefixes b7al n-natija w ch-chacha. Intro fiha **«Marhba bikom fi DarijaDev»** b audio (4.3s: whoosh/pop mtzamen m3a logo + sawt + chime) b nafs sawt TTS dyal vidéos YouTube, bouton **Dkhol >>** bach tskipi. Men be3d intro **bla sawt akhor** w **bla char7 bsit**.

- Khtar logha: **Python, HTML, CSS, JavaScript, PHP, SQL, C**
- Kol logha: **30 série** b tadrij (sahl → motawassit → s3ib), kol série **30 sou2al**, kol jawab s7i7 b **no9ta wa7da**, natija **/30**. Total **6300 sou2al**, offline.
- **Ikhtiyarat b A / B / C / D** wadhين w mlawwnin.
- **Feedback 9sir ghir**: ila jawabok s7i7 kayban **«✅ A7sant! Jawabok s7i7.»**; ila khata2 kayban **«❌ Jawabok khata2. Jawab s7i7 howa X: ...»** — bla char7, bla justification.
- 💾 **Hifd kamel**: progression, série/sou2al 7ali, ajwiba, no9at w a7san natayij kayt7afdou (localStorage + SharedPreferences). Sadd w 3awed 7ell, ghadi trje3 l nafs blassa. Progression dyal versions 9dam katba9a.
- Icône = logo DarijaDev dyal YouTube

## Installer
1. Télécharge `DarijaDev-Quiz.apk` (wla ZIP w kharrej APK mennou).
2. Fta7 milaf w autoriser installation men had source ila Android talabha.
3. Ila kan 3ndek version 9dima, v11 ghadi tbeddelha (nafs package) w progression ghadi tb9a.

- Package: `com.darijadev.quiz`, versionCode 11, versionName 11.0
- Android minimum 7.0 (API 24), target API 34
- Signée clé debug (installation directe, machi Play Store)

## Source
`source/`: AndroidManifest.xml, MainActivity.java (WebView + SharedPreferences bridge l hifd, bla TTS), assets/quiz.txt (app HTML/JS kamla, bla char7), assets/intro.mp3 (audio intro), res/mipmap-*/ic_launcher.png, build.sh.
