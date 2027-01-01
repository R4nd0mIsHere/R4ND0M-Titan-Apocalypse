# Installation · التثبيت

## English

### You need

| Item | Needed |
|---|---|
| System | Windows x64. Tested on Windows 11 |
| Runtimes | [.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/download/dotnet/10.0) and [Node.js 24 x64](https://nodejs.org/en/download) |
| Emulator | [PCSX2](https://pcsx2.net/downloads) for Windows. Tested with 2.8.2 |
| Game | Your own US disc of Crash of the Titans for PS2 (SLUS-21583) as an unmodified ISO file of 3,280,273,408 bytes |
| BIOS | From your own PS2 |
| Free space | 4 GiB for each campaign |
| Memory, measured | Up to 1.1 GB while a campaign is built, 0.8 to 1.2 GB for the emulator |

The download contains no game, BIOS or emulator. No minimum processor or graphics card has been established.

### Steps

1. Download the player ZIP from the [official release page](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/releases). Open PowerShell in the download folder and run `Get-FileHash .\R4ND0M-1.1.0-beta.2-win-x64-player.zip -Algorithm SHA256`. The result must match the value on the release page. If it does not, delete the file.
2. Extract the whole ZIP into a short folder that you can write to, such as `D:\R4`. Do not use a temporary folder, because Windows cleans it by itself. A long folder name can stop PCSX2 from saving its resume state.
3. Install the two runtimes. On the .NET page take the x64 installer under ".NET Desktop Runtime". On the Node.js page choose v24 in the version list, then the Windows Installer for x64. Newer versions are accepted but have not been tested.
4. Open `Start R4ND0M.cmd`. It lists everything that is missing with the official link.
5. Select your ISO file, PCSX2 and your BIOS. The app checks the ISO before it accepts it. It never changes the file.
6. Open **Settings**. Set up your controllers in the PCSX2 window that opens, and choose the graphics. Start with 2× resolution. Use 1× on a slower PC. Vulkan and Direct3D 12 are available from 1× to 8×. The last button creates a desktop shortcut.
7. Go back to **Play** and press **Generate New Campaign**. The first time, the app also measures places for enemies from your disc. This took about 20 seconds on our test PC and happens only once. Without it, the game opened about 25 seconds after the click. A slower PC or drive needs longer.
8. If the game asks to format the new, empty memory card, choose YES. If the card could hold progress, choose NO.

The program has no Windows publisher certificate, so Windows may warn about an unknown publisher. Compare the checksum first and keep your antivirus on. If it blocks a file, stop and [report it](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/issues).

To move or remove the app, close it and PCSX2. Everything belongs to the folder that you extracted, and your campaigns and saves are in its `private` folder. Back that folder up before you delete anything. If you chose another place for the campaigns, they are in the folder `TitanApocalypseData` there.

## العربية

### تحتاج إلى

| العنصر | المطلوب |
|---|---|
| النظام | Windows x64، وجُرّب على Windows 11 |
| بيئات التشغيل | [‎.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/download/dotnet/10.0) و[Node.js 24 x64](https://nodejs.org/en/download) |
| المحاكي | [PCSX2](https://pcsx2.net/downloads) لويندوز، وجُرّب الإصدار 2.8.2 |
| اللعبة | قرصك الأمريكي من Crash of the Titans على PS2 (رقمه SLUS-21583) بصيغة ISO غير معدّلة وحجمها 3,280,273,408 بايت |
| BIOS | من جهاز PS2 الخاص بك |
| المساحة الفارغة | 4 جيجابايت لكل حملة |
| الذاكرة المقيسة | حتى 1.1 جيجابايت أثناء إنشاء الحملة، ومن 0.8 إلى 1.2 جيجابايت للمحاكي |

لا يحتوي التنزيل على اللعبة أو BIOS أو المحاكي. لم يُحدَّد حد أدنى للمعالج أو بطاقة الرسومات.

### الخطوات

1. نزّل ملف ZIP الخاص باللاعب من [صفحة الإصدار الرسمية](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/releases). افتح PowerShell في مجلد التنزيل واكتب `Get-FileHash .\R4ND0M-1.1.0-beta.2-win-x64-player.zip -Algorithm SHA256`. يجب أن تطابق النتيجة القيمة المكتوبة في صفحة الإصدار. إذا اختلفت فاحذف الملف.
2. استخرج ملف ZIP كاملًا في مجلد قصير تستطيع الكتابة فيه، مثل `D:\R4`. لا تستخدم مجلدًا مؤقتًا، لأن Windows ينظّفه وحده. قد يمنع اسم المجلد الطويل المحاكي من حفظ حالة الاستئناف.
3. ثبّت بيئتي التشغيل. في صفحة ‎.NET اختر مثبّت x64 تحت عنوان ‎.NET Desktop Runtime. في صفحة Node.js اختر v24 من قائمة الإصدارات، ثم مثبّت Windows بنسخة x64. تُقبل الإصدارات الأحدث، لكنها لم تُجرَّب.
4. افتح `Start R4ND0M.cmd`. يعرض لك كل ما ينقص مع رابطه الرسمي.
5. اختر ملف ISO ثم PCSX2 ثم ملف BIOS. يفحص التطبيق ملف ISO قبل قبوله، ولا يغيّره أبدًا.
6. افتح **الإعدادات**. اضبط يد التحكم في نافذة PCSX2 التي تفتح، واختر الرسومات. ابدأ بدقة ‎2×‎، واستخدم ‎1×‎ على جهاز أضعف. يتوفر Vulkan وDirect3D 12 من ‎1×‎ إلى ‎8×‎. آخر زر ينشئ اختصارًا على سطح المكتب.
7. ارجع إلى **اللعب** واضغط **إنشاء حملة جديدة**. في أول مرة يقيس التطبيق أيضًا أماكن الأعداء من قرصك. استغرق ذلك نحو 20 ثانية على جهاز الاختبار، ولا يتكرر. من دونه فتحت اللعبة بعد نحو 25 ثانية من الضغط. يحتاج الجهاز أو القرص الأبطأ إلى وقت أطول.
8. إذا طلبت اللعبة تهيئة بطاقة الذاكرة الجديدة الفارغة فاختر YES. إذا كان من الممكن أن تحتوي البطاقة على تقدّم فاختر NO.

لا يحمل البرنامج شهادة ناشر من Windows، فقد يحذّرك ويندوز من ناشر غير معروف. قارن البصمة أولًا واترك برنامج الحماية يعمل. إذا حظر ملفًا فتوقف و[أبلغنا](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/issues).

لنقل التطبيق أو إزالته أغلقه وأغلق PCSX2. كل شيء داخل المجلد الذي استخرجته، وحملاتك وملفات حفظك في مجلد `private` داخله. انسخ هذا المجلد احتياطيًا قبل أن تحذف أي شيء. إذا اخترت مكانًا آخر للحملات فستجدها هناك في المجلد `TitanApocalypseData`.

---

**Created by R4ND0M** · [Official Creator Profile](https://solo.to/r4nd0m) · Copyright © 2027 R4ND0M · All rights reserved. · Unofficial fan-made modification.

**تطوير R4ND0M** · [الحساب الرسمي للمطور](https://solo.to/r4nd0m) · جميع الحقوق محفوظة · تعديل غير رسمي من تطوير المعجبين
