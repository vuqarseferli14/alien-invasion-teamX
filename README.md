# Alien Invasion — Fəsil 12: Atəş Açan Gəmi

"Python Crash Course" kitabının 12-ci fəsli əsasında Pygame ilə yazılmış oyunun ilk hissəsi.
Gəmi ekranın alt mərkəzindədir, sağa-sola hamar hərəkət edir və yuxarı güllə atır.

## Quraşdırma

```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Linux / macOS
pip install -r requirements.txt
```

## İşə salma

Layihə qovluğunun daxilindən (şəkil `images/ship.bmp` nisbi yolla yüklənir):

```bash
python alien_invasion.py
```

## İdarəetmə

| Düymə | Əməl |
| --- | --- |
| Sağ ox | Gəmi sağa hərəkət edir (basılı saxlayın) |
| Sol ox | Gəmi sola hərəkət edir (basılı saxlayın) |
| Space | Atəş (ekranda eyni anda maksimum 3 güllə) |
| Q və ya pəncərənin X düyməsi | Oyundan çıxış |

## Fayl strukturu

```
alien_invasion/
├── alien_invasion.py   # Əsas fayl: pəncərə, obyektlər və əsas while dövrəsi
├── settings.py         # Settings sinfi: bütün parametrlər bir yerdə
├── ship.py             # Ship sinfi: şəkil, hamar hərəkət, sərhəd nəzarəti
├── bullet.py           # Bullet sinfi (Sprite-dan irsiyyət alır)
├── game_functions.py   # check_events, fire_bullet, update_bullets, update_screen
├── images/ship.bmp     # Gəminin şəkli
├── requirements.txt
└── .gitignore
```

## Komanda üzvləri

- 1-ci rol (Sistem Memarı): `settings.py`, `alien_invasion.py`, `requirements.txt` — _ad daxil edin_
- 2-ci rol (Gəmi Mühəndisi): `ship.py`, `images/` — _ad daxil edin_
- 3-cü rol (Silah Mühəndisi): `bullet.py` — _ad daxil edin_
- 4-cü rol (İdarəetmə Mühəndisi): `game_functions.py`, `README.md` — _ad daxil edin_
