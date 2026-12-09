TASKORA - আপডেট করা ফাইল
==========================

ফোল্ডার:
  mini-app/   -> ইউজার মিনি-অ্যাপ (index.html, config.js, keepalive.js)
  admin/      -> অ্যাডমিন প্যানেল (index.html, config.js, keepalive.js)
  database_rules.json -> Firebase rules (পরিবর্তন নেই)

কী বদলানো হয়েছে:
  1. config.js-এ API_URL = https://taskora0.onrender.com (ইউজার সার্ভার)
  2. mini-app/index.html-এ API_URL না থাকলে বা Telegram-এর বাইরে খুললে
     স্পষ্ট বার্তা দেখায়। আগের মতো অনন্ত "সার্ভার জেগে উঠছে" লুপ হয় না।

বটের টোকেন (BOT_TOKEN) এই ফাইলগুলোতে দেবেন না।
টোকেন Render-এ taskora0 সার্ভিসের Environment-এ BOT_TOKEN নামে যোগ করুন।

আপলোড:
  mini-app/ ফোল্ডারের ৩টি ফাইল -> ইউজার অ্যাপের হোস্টিং
  admin/ ফোল্ডারের ৩টি ফাইল     -> অ্যাডমিন প্যানেলের হোস্টিং

পরীক্ষা:
  ১. https://taskora0.onrender.com/health খুলুন (প্রথমবার ১ মিনিট লাগতে পারে)
  ২. Telegram-এ @TaskoraIncomeBot খুলে Web App চালান
