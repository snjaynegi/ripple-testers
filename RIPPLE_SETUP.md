# Ripple (`snjaynegi/Ripple`) — Quick Setup Guide

यह फ़ोल्डर `pierridotite/mobile-agent-testers` का लोकल क्लोन है, जिसे आपके Android ऐप **`snjaynegi/Ripple` (`com.ripple.player`)** के लिए तैयार किया गया है। आपकी असली `snjaynegi/Ripple` रिपॉजिटरी में **कोई भी बदलाव नहीं** किया गया है।

## इस फ़ोल्डर में जो नई फ़ाइलें जोड़ी गई हैं
- `briefs/ripple.md` — Ripple के लिए कस्टम AI QA टेस्टिंग brief (Listen screen, Now Playing, Visualizers, Equalizer, Accessibility)।
- `maestro/ripple-smoke.yaml` — USB से जुड़े असली Android फ़ोन पर चलाने के लिए बेसिक Maestro smoke flow।

---

## 1. Maestro को सीधे अपने सिस्टम पर चलाने के लिए (बिना एम्युलेटर के)
1. अपने Android फ़ोन में **Developer Options → USB Debugging** ऑन करें और USB केबल से PC से जोड़ें।
2. Ripple ऐप फ़ोन में इंस्टॉल रखें।
3. इस फ़ोल्डर में टर्मिनल खोलकर चलाएँ:
   ```powershell
   maestro test maestro/ripple-smoke.yaml
   ```

---

## 2. GitHub Actions पर AI Testers चलाने के लिए (क्लाउड में — नो Xcode, नो लोकल एम्युलेटर)

> **ध्यान दें:** `Ripple` एक Android-only ऐप है (`minSdk 26`, `targetSdk 36`, `Java 17`), इसलिए `ios_personas=none` रखा है ताकि सिर्फ़ **Linux runners** इस्तेमाल हों (तेज़ और सस्ता)।

### Step A: GitHub पर अपनी अलग Testers Repo बनाएँ
```powershell
gh repo create ripple-testers --public --template pierridotite/mobile-agent-testers --clone
cd ripple-testers
```
(या इस फ़ोल्डर से `briefs/ripple.md` और `maestro/ripple-smoke.yaml` को अपनी `ripple-testers` repo में कॉपी कर लें।)

### Step B: Secrets सेट करें (Windows PowerShell)
```powershell
.\setup.ps1
```
यह key pair बनाएगा, GitHub Secrets सेट करेगा और आपका Claude token कॉन्फ़िगर करेगा।

### Step C: Ripple पर AI टेस्टर्स चलाएँ
```powershell
gh workflow run agent-testers.yml `
  -f source_repo=snjaynegi/Ripple `
  -f app_dir=. `
  -f app_id=com.ripple.player `
  -f framework=native `
  -f brief=briefs/ripple.md `
  -f android_personas=malik,anna,grace `
  -f ios_personas=none `
  -f replay_path=true
```
- `malik` — Pixel 7, Android 14, dark mode
- `anna` — Small phone (Nexus 5), Android 11, font scale 1.3x, light mode
- `grace` — Pixel 7, Android 14, **200% font scale** (accessibility check के लिए)
- `replay_path=true` — Android एजेंट के रास्ते को बिना मॉडल के ECR/Maestro trace के रूप में री-प्ले करके सेव करेगा

### Step D: रिपोर्ट डाउनलोड और डिक्रिप्ट करें
```powershell
bash scripts/collect.sh <run_id>
```
इसके बाद `runs/<run_id>/SUMMARY.md` में सारे बग्स और स्क्रीनशॉट्स मिल जाएँगे।
डैशबोर्ड पर देखने के लिए:
```powershell
python scripts/dashboard.py runs/<run_id>
```

---

## नोट (Media files के लिए)
चूँकि Ripple एक music/video player है, खाली क्लाउड emulator में गाने नहीं होते। पहली बार `briefs/ripple.md` के साथ रन करने पर यह empty state, permissions और UI चेक कर लेगा। अगर आप चाहते हैं कि क्लाउड emulator में गाने भी प्ले हों, तो बाद में `agent-testers.yml` में ऐप लॉन्च से पहले `adb push` से 1–2 छोटे सैंपल `.mp3`/`.mp4` फ़ाइलें डालने का स्टेप जोड़ सकते हैं।
