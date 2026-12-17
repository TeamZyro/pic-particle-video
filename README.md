# Pic Particle Video 🎬

Code se video banti hai — particles udte hue aakar pic banate hain,
neeli titli udti hai, aur neeche code type hota hua dikhta hai.

## GitHub par video kaise banegi
1. Is repo me `pic.jpg` ko apni pic se badal do (ya waisi hi rehne do)
2. **Actions** tab me jao → **Render Video** → **Run workflow**
3. Khatm hone par wahi run kholo, neeche **Artifacts** me
   `pic-particle-video` milega — usi me `output.mp4` hai

Push karne par bhi video apne aap ban jati hai.

## Apne computer par
```bash
pip install -r requirements.txt   # ffmpeg bhi chahiye
python render.py pic.jpg output.mp4
```
