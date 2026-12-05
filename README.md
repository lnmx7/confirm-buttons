# Kick Command with Confirm and Cancel Buttons

> A /kick slash command that asks for a button confirmation before kicking, with a 30 second timeout, permission checks and a check that the member can be kicked. A ready pattern for any dangerous command (ban, purge, reset).

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/confirm-buttons)

**Language:** JavaScript  
`Discord` `Discord.js` `Slash Commands` `Moderation` `Buttons` `Confirmation` `Kick` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `kick.js` file inside the `commands` folder
2. Give the bot the Kick Members permission and make sure its role is higher than the members you want to kick
3. Start the bot with the {{Run command}} and use `/kick user:@member reason:reason`
4. You will see Confirm and Cancel buttons, and if you do not press within 30 seconds it is cancelled automatically

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `kick.js` داخل مجلد `commands`
2. أعطِ البوت صلاحية طرد الأعضاء (Kick Members) ورتبته أعلى من الأعضاء المراد طردهم
3. شغّل البوت عن طريق {{أمر التشغيل}} واستخدم `/kick user:@عضو reason:السبب`
4. يظهر لك زرّا تأكيد وإلغاء، وإذا ما ضغطت خلال 30 ثانية يُلغى تلقائياً

## 💻 Code

See [`kick.js`](kick.js).

## 📝 بالعربي

**كود أمر طرد مع أزرار تأكيد وإلغاء**

أمر سلاش /kick يطلب تأكيد بزر قبل تنفيذ الطرد، مع مهلة 30 ثانية وفحص الصلاحيات وأن العضو قابل للطرد. نمط جاهز لأي أمر خطير (حظر، مسح، إعادة ضبط).

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/confirm-buttons/releases)
