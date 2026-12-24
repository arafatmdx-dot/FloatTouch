# FloatTouch — Created by Arafat

AssistiveTouch-এর মতো ফ্লোটিং বাটন অ্যাপ (Android 8 বা তার পরের ভার্সন)।

## APK বানানো (GitHub দিয়ে)
1. GitHub-এ নতুন repo খুলুন (যেমন `FloatTouch`)।
2. এই zip-এর ভেতরের সব ফাইল আর ফোল্ডার repo-তে আপলোড করুন। `.github` ফোল্ডারটাও যেন যায়।
3. **Actions** ট্যাবে গিয়ে **Build APK** খুলুন। ৩–৫ মিনিট পর সবুজ ✅ চিহ্ন এলে নিচের **Artifacts** থেকে `FloatTouch-APK` নামিয়ে নিন।
4. zip খুলে `FloatTouch.apk` ফোনে ইনস্টল করুন।

## প্রথমবার চালানোর সময়
- অ্যাপ খুলে প্রতিটা ❌ অনুমতির পাশে **দিন** চাপুন।
- Accessibility চালু করতে না দিলে: App info → ⋮ → **Allow restricted settings** → আবার চালু করুন।
- তারপর **চালু করুন** চাপুন।

সাইনিং কী নিরাপত্তার জন্য রিপোতে রাখা হয়নি। `KEYSTORE_BASE64` ও `KEYSTORE_PASSWORD` secret দিলে আগের কী দিয়েই সাইন হবে, না দিলে debug কী ব্যবহার হবে।
