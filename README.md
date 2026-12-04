# SleepGuard — Auto Sleep Net-Off & MB Saver Controller

এই জিপ প্যাকেজে **SleepGuard** সফটওয়্যারটির ওয়েব ভার্সন (`index.html`) এবং Android-এ সত্যিকার অর্থে অটোমেটিক Wi-Fi / Mobile Data বন্ধ করার গাইড রয়েছে।

## ফাইলের তালিকা
- `index.html` — সম্পূর্ণ স্বয়ংসম্পূর্ণ স্লিপ টাইমার, অ্যালার্ট এবং আনুমানিক MB সাশ্রয় ড্যাশবোর্ড।
- `README.md` — ব্যবহার ও সেটআপ নির্দেশিকা।

## Android-এ সত্যিকার অর্থে অটোমেটিক Wi-Fi / Mobile Data বন্ধ করার উপায়
ব্রাউজারে চলা ওয়েবসাইট সরাসরি Android সিস্টেমের Wi-Fi বা Mobile Data সুইচ বন্ধ করতে পারে না। বাস্তবে ফোনে অটোমেশন করতে:
1. **MacroDroid** অ্যাপ ব্যবহার করুন।
2. **Trigger:** নির্দিষ্ট সময় (যেমন রাত ১২:৩০) অথবা Screen Off + নিষ্ক্রিয়তা।
3. **Actions:** Wi-Fi Off, Mobile Data Off (প্রয়োজনে Helper/ADB পারমিশনসহ) এবং Sound Silent সেট করুন।
