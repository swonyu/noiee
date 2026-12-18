# [Noiee for Mac · Public chat edition](https://github.com/swonyu/noiee-mac)

This read-only page links to the Mac app for chatting with a local model. In the [streaming tests](https://github.com/swonyu/noiee-mac/blob/main/tests/chat.test.mjs#L166-L175), two replies contain exactly the same words. Noiee saves both and marks one as an error.

The [stream reader](https://github.com/swonyu/noiee-mac/blob/main/app/completion-stream.mjs#L246-L260) flags the reply that arrived without a finish reason. [Reproduce the difference locally](https://github.com/swonyu/noiee-mac/blob/main/docs/development.md#reproduce-it-without-a-model) with a simulated server. You can leave the app closed.

<details dir="rtl" lang="ar">
<summary>بالعربية</summary>

<p dir="rtl">
هذه الصفحة للقراءة فقط. تتيح لك <a href="https://github.com/swonyu/noiee-mac">نسخة المحادثة للماك</a> التحدث مع نموذج يعمل على جهازك. في <a href="https://github.com/swonyu/noiee-mac/blob/main/tests/chat.test.mjs#L166-L175">اختبار البث</a> يصل ردّان بالنص نفسه. يحفظ التطبيق كليهما ويسجّل خطأ في أحدهما.
</p>
<p dir="rtl">
يرصد <a href="https://github.com/swonyu/noiee-mac/blob/main/app/completion-stream.mjs#L246-L260">الكود الذي يقرأ الرد</a> غياب السبب الذي يرسله النموذج عند انتهاء الرد. يمكنك <a href="https://github.com/swonyu/noiee-mac/blob/main/docs/development.md#reproduce-it-without-a-model">تجربة ذلك محليًا</a> باستخدام خادم تجريبي من دون فتح التطبيق أو تنزيل نموذج.
</p>
</details>
