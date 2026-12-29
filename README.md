<div dir="rtl">

# سياسة خصوصية لعبة «طيارات زمان»

آخر تحديث: 29 ديسمبر 2026

السياسة دي خاصة بلعبة «طيارات زمان» على أندرويد (`com.tayaratzaman.game`) وبنسخة الويب اللي بتفتح من المتصفح، وبتوضح إزاي بنتعامل مع بياناتك.

## إحنا بنجمع إيه
اللعبة مش بتطلب اسمك الحقيقي ولا إيميلك ولا رقمك، ومفيهاش إعلانات ولا أدوات تتبع. لو حبيت تستخدم ميزة الأصحاب، بتختار اسم مستعار. اللعب الفردي ولعب اتنين على نفس الموبايل مش بيبعتوا أي حاجة لسيرفر اللعبة. اللعب الأونلاين بس هو اللي بيستخدم الإنترنت، وده تفصيله.

## اللعب الأونلاين
لما تلعب أونلاين، اللعبة بتبعت لسيرفر الغرف: كود الغرفة ووقت عملها، ورقم الطيارة اللي اخترتها، ومكان طيارتك في السباق، والنقط والمحاولات والمرحلة والبنزين. اللاعب التاني بيشوف البيانات دي.

السيرفر هو خدمة Firebase Realtime Database من جوجل، والبيانات محفوظة في بلجيكا. بيانات الغرفة بتتمسح لما آخر لاعب يخرج منها. لو الاتصال اتقطع فجأة، ممكن تفضل بيانات غرفة قديمة على السيرفر، ومفيهاش حاجة تدل على هويتك.

بحسب جوجل، الخدمة دي بتسجل عنوان الإنترنت (IP) ونوع المتصفح أو الجهاز وبتحتفظ بيهم كام يوم، والبيانات بتتشفّر وهي بتتنقل. التفاصيل في [صفحة الخصوصية في Firebase](https://firebase.google.com/support/privacy).

## الأصحاب والرسايل الجاهزة (اختياري)
الميزة دي مش بتشتغل غير لما تدوس على Friends وتختار اسم. ساعتها بنحفظ على نفس السيرفر:
- الاسم المستعار اللي كتبته، وكود اللاعب، ووقت عمل الحساب، ورقم داخلي بيعمله Firebase للحساب من غير إيميل.
- قايمة أصحابك، وطلبات الصداقة، واللي حظرتهم، والبلاغات.
- إنك فاتح اللعبة دلوقتي وبتعمل إيه: في القايمة، أو بتلعب، أو في سباق. ده بيظهر لأصحابك بس، وبيتمسح لما تقفل. باقي اللاعبين بيشوفوا عدد الموجودين بس.
- آخر رسالة جاهزة أو دعوة مبعوتة، لحد ما صاحبك يستلمها وبعدها تتمسح. مفيش كتابة حرة.

اللي معاه كود اللاعب بتاعك يقدر يشوف اسمك المستعار ويبعتلك طلب. ما تكتبش اسمك الكامل ولا رقمك في الاسم. ممنوع الأسماء المسيئة، وأي لاعب يقدر يحظر ويبلغ عن اسم، والمطوّر يقدر يمسح الحساب المخالف.

**مسح الحساب:** من Friends ثم Edit ثم Delete my player and friends. ده بيمسح الاسم والكود والأصحاب من السيرفر. البلاغات اللي اتعملت ممكن تفضل محفوظة برقم داخلي من غير اسم. مسح اللعبة من الموبايل لوحده مش بيمسح الحساب من السيرفر، فامسحه من جوه اللعبة الأول.

## المايك (اختياري)
تقدر تتكلم مع صديق وإنتوا في سباق أونلاين. المايك مش بيشتغل غير لما تدوس على زراره وتوافق على إذن المايك، وبيقف لما تقفل المكالمة أو تخرج من السباق، وبيتكتم لو سبت اللعبة في الخلفية.
- الصوت بيروح مباشرة ومتشفر بين الجهازين. إحنا مش بنسمعه ولا بنسجله ولا بيتخزن على السيرفر.
- عشان الجهازين يلاقوا بعض، كل جهاز بيبعت للتاني بيانات اتصال فيها عنوان الإنترنت (IP) بتاعه عن طريق سيرفر اللعبة، وبتتمسح أول ما تتقري. وبنستخدم خدمة من جوجل وCloudflare بتعرّف الجهاز على عنوانه.
- المكالمة متاحة بين الأصحاب بس، وتقدر تحظر أي صديق في أي وقت.

## نسخة الويب
نسخة الويب مستضافة على GitHub Pages، وGitHub ممكن تسجل عنوان الإنترنت بتاع الزوار لأسباب أمنية، حسب [سياسة خصوصية GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## التحديثات من جوجل بلاي
عشان نعرّفك إن فيه إصدار جديد، اللعبة بتستخدم خدمة التحديثات بتاعة جوجل بلاي (Play In-App Updates). بحسب جوجل، الخدمة دي بتجمع معلومات عن الجهاز، ورقم إصدار اللعبة، وقائمة أجزاء اللعبة المثبتة، عشان تعرف لو فيه تحديث وحجمه. وبحسب جوجل برضه، البيانات دي بتتشفّر، ومش بتتنقل لأي طرف تالت، وبتتمسح بعد مدة محددة. إحنا مش بنشوف البيانات دي. جوجل بتتعامل معاها حسب [شروط خدمة Google Play](https://play.google.com/about/play-terms/index.html) و[سياسة خصوصية جوجل](https://policies.google.com/privacy).

## البيانات اللي بتتحفظ على جهازك
اللعبة بتحفظ على جهازك أعلى نتيجة، وأبعد مرحلة وصلتلها، وعدد البيوت اللي بنيتها، والطيارة اللي اخترتها، واختياراتك في القايمة. لو مفعّل النسخ الاحتياطي في أندرويد، ممكن نظام التشغيل يحفظ نسخة منها في حساب جوجل بتاعك. إحنا مش بنقدر نوصل للنسخة دي.

## الأذونات
نسخة أندرويد بتستخدم إذن الإنترنت عشان اللعب الأونلاين، وده إذن أندرويد بيديه لوحده من غير ما يسألك. وبتطلب إذن المايك لو دوست على زرار المايك بس، وتقدر ترفض وتكمل لعب. مفيش أي أذونات تانية بتتطلب منك.

## مسح البيانات
تقدر تمسح البيانات المحفوظة على جهازك في أي وقت من إعدادات التطبيق أو المتصفح، أو بحذف اللعبة.

## الأطفال
إحنا مش بنطلب بيانات شخصية من أي حد، بما في ذلك الأطفال، والأصحاب بس يقدروا يبعتوا لبعض رسايل جاهزة أو يتكلموا بالمايك لو الاتنين وافقوا. مفيش كتابة حرة.

## التغييرات والتواصل
لو اتغيرت السياسة هننشر النسخة الجديدة هنا. لأي سؤال، ابعت على إيميل المطوّر المكتوب في صفحة اللعبة على جوجل بلاي، أو افتح Issue في الصفحة دي.

</div>

---

# Privacy policy: Tayarat Zaman (طيارات زمان)

Last updated: 29 December 2026

This policy covers the Android game Tayarat Zaman (`com.tayaratzaman.game`) and its web version, which opens in a browser.

**What we collect.** The game never asks for your real name, email or phone number, and has no ads or trackers. If you choose to use Friends, you pick a nickname. Playing alone, or two on one phone, sends nothing to the game's server. Only online play does, as described next.

**Online play.** During an online race the game sends the room server: the room code and when it was made, the number of the plane you chose, your plane's position, and your score, lives, stage and fuel. The other player sees this. The server is Google's Firebase Realtime Database, with data stored in Belgium. A room's data is deleted when the last player leaves it. If a connection drops suddenly, an old room may remain on the server; it holds nothing that identifies you. According to Google, the service logs IP addresses and user agents and keeps them for a few days, and data is encrypted in transit. See [Privacy and Security in Firebase](https://firebase.google.com/support/privacy).

**Friends and ready-made messages (optional).** This starts only when you tap Friends and choose a name. We then store on the same server: your nickname, your player code, when the account was made, and an internal account number that Firebase creates without an email; your friends, friend requests, blocks and reports; whether you have the game open and whether you are in the menu, playing or racing, which only your friends see and which is removed when you close the game (other players see only how many people are online); and the latest ready-made message or invite sent to a friend, which is deleted once they receive it. There is no free typing. Anyone who has your player code can see your nickname and send you a request, so do not use your full name or phone number. Insulting names are not allowed; players can block and report a name, and the developer can remove an account that breaks this rule. To delete your account, open Friends, then Edit, then Delete my player and friends. This removes your name, code and friends from the server; reports already made may remain under an internal number without a name. Uninstalling the game does not delete the account from the server, so delete it in the game first.

**Microphone (optional).** You can talk to a friend during an online race. The microphone is used only after you tap its button and allow the permission. It stops when you end the call or leave the race, and is muted while the game is in the background. Sound travels encrypted and directly between the two devices; we do not hear, record or store it. To find each other, the devices exchange connection details, which include their IP addresses, through the game's server; these are deleted as soon as they are read. Services from Google and Cloudflare tell each device its own public address. Calls are possible only between friends, and you can block a friend at any time.

**Web version.** The web version is hosted on GitHub Pages. GitHub may log visitors' IP addresses for security, as set out in the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

**Google Play updates.** To tell you about new versions, the game uses Google's Play In-App Updates service. According to Google, it collects device metadata, the app version and the list of installed app modules to check whether an update exists and how large it is. Google states that this data is encrypted, is not transferred to third parties and is deleted after a fixed period. We do not see it. Google handles it under the [Google Play Terms of Service](https://play.google.com/about/play-terms/index.html) and the [Google Privacy Policy](https://policies.google.com/privacy).

**Data kept on your device.** Your best score, the furthest stage you reached, the number of houses you built, your chosen plane and your menu settings. If Android backup is turned on, the system may keep a copy in your own Google account, which we cannot access.

**Permissions.** The Android version uses the internet permission for online play, which Android grants without asking. It asks for the microphone permission only if you tap the microphone button, and you can refuse and keep playing. It asks you for no other permissions.

**Deleting data.** Clear the app's data in Android settings, or the site's data in your browser, or uninstall the game.

**Children.** We ask no one for personal data, including children, and only friends can send each other ready-made messages or, if both agree, talk by microphone. There is no free typing.

**Changes and contact.** Updates to this policy are posted on this page. For questions, use the developer email shown on the game's Google Play page, or open an issue here.
