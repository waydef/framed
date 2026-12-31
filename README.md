# framed

an android app that puts photos into frames and prints their exif data on the card: camera, brand logo and exposure, with the lens and the date as an option. it has no internet permission, so photos stay on the phone.

![the editor and two exported cards](docs/framed.webp)

the two cards on the right are files the app exported, from photos taken on a sony a6600.

## features

- exif parsing: make, model, lens, focal length, aperture, shutter speed, iso, capture date. sony model codes turn into readable names (`ILCE-7M4` becomes `α7 IV`).
- brand logos: sony, sony alpha, nikon, canon, fujifilm, leica, hasselblad, lumix, apple. the logo can be white, black, brand colored, or match the text.
- canvas ratios: 4:5, 9:16, 1:1, 3:4, 16:9, or the original one.
- background: blurred copy of the photo, with corner radius and shadow controls.
- text: inter, space grotesk, playfair, jetbrains mono, with separate sizes, spacing, offsets, and alignment.
- batch mode: pick several shots and one style applies to all of them. the app also accepts images from the android share menu.
- export: full resolution jpeg at quality 100, or a social media version with the long side capped at 2560 px. the exported file carries no exif, so a location never leaves with it.
- gallery of saved works.

## install

android 8.0 or newer. download `framed-1.7.apk` from the [latest release](https://github.com/waydef/framed/releases/latest) and open it on the phone, android asks once to allow installs from the browser.

the apk is signed. the sha-256 of the certificate, for `apksigner verify --print-certs`:

```
58cedae071a393a8864c05fed38b8668d5de4c72187c71c7e398c5397768d90e
```

a build you made yourself has another signature, so android wants it removed before the release goes in.

## building

kotlin and jetpack compose. needs jdk 21 and android sdk 36. the apk lands in `app/build/outputs/apk/debug/`. github runs the unit tests and this build on every push.

```sh
git clone https://github.com/waydef/framed.git
cd framed
./gradlew assembleDebug
```

## кратко на русском

приложение для android: вставляет фото в рамку и подписывает камеру, логотип бренда и экспозицию из exif, по желанию ещё объектив и дату. один стиль можно применить сразу к нескольким снимкам. сохраняет в полном разрешении или в версии для соцсетей. доступа в интернет у приложения нет, фото остаются на телефоне. готовый apk лежит в [релизах](https://github.com/waydef/framed/releases/latest).
