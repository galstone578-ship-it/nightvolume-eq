# NightVolume EQ - free low volume / night listening EQ preset

music sounds thin and dull when you turn it down at night. thats normal, your ears hear less bass and treble at low volume (fletcher munson / equal loudness thing). this preset compensates a bit so quiet listening still sounds full.

if you were looking for an equalizer apo preset or a peace gui preset for low volume listening, or an easyeffects preset for linux, thats basically what these are. made for night listening so stuff still sounds ok when its quiet.

free presets here:
- `LowVol-50dB.txt` + `LowVol-50dB-EasyEffects.json` for about 50 dB listening level, low volume listening at night
- `Footsteps-Clear.txt` + `Footsteps-Clear-EasyEffects.json` footsteps eq for gaming, less boom, more footstep range
- `Vocal-Clear.txt` + `Vocal-Clear-EasyEffects.json` for podcasts and voices, less mud, clearer speech
- `Movie-Dialogue.txt` + `Movie-Dialogue-EasyEffects.json` movie dialogue eq for movies, dialogue louder, explosions less stupid loud
- `Mic-Clear.txt` + `Mic-Clear-EasyEffects.json` mic eq for stream/discord mic, less boom, clearer voice
- `Apartment-Night.txt` + `Apartment-Night-EasyEffects.json` for speakers at night, less bass through walls, voices still clear
- `low-volume-eq-curves.png` shows the low volume curve

txt is for Equalizer APO + Peace GUI (windows), json is for EasyEffects (linux)

## install

peace: open peace gui, import the txt file, select it. preamp is already in the file so it shouldnt clip, dont stack extra bass boost on top.

easyeffects: presets menu, import the json preset, load it.

## tips
- low volume preset is made for quiet listening. at normal/loud volume it will sound too bassy, turn it off then
- if vocals get buried, lower the 60-120 hz bands a couple dB
- keep the volume low, thats the whole point

## full packs

paid ones:
- LOW VOLUME LISTENING EQ - 40/50/60 DB PACK + VOCAL/KICK VARIANTS, full low volume pack with 40/50/60 dB levels plus vocal and kick variants: https://nightvolumeeq.gumroad.com/l/vynnzi
- CS2 / VALORANT FOOTSTEPS EQ - HEAR STEPS, CUT BOOM: https://nightvolumeeq.gumroad.com/l/vclnrd
- EQ BUNDLE - ALL PACKS (LOW VOLUME + GAMING + VOCAL + MOVIE + MIC), bundle, all packs: https://nightvolumeeq.gumroad.com/l/zyjon

free ones on gumroad too:
- LOW VOLUME EQ, FREE 50 DB PRESET: https://nightvolumeeq.gumroad.com/l/iviah
- GAMING FOOTSTEPS EQ - FREE: https://nightvolumeeq.gumroad.com/l/kospsd
- VOCAL CLARITY EQ - FREE: https://nightvolumeeq.gumroad.com/l/axmkpx
- MOVIE DIALOGUE EQ - FREE: https://nightvolumeeq.gumroad.com/l/yjdfy
- STREAM MIC EQ - FREE: https://nightvolumeeq.gumroad.com/l/xpniqv
- APARTMENT NIGHT EQ - FREE: https://nightvolumeeq.gumroad.com/l/bsczh

![curves](low-volume-eq-curves.png)

## linux apps

- yt-dlp gui for linux (appimage, $1.99, updates free for buyers): https://nightvolumeeq.gumroad.com/l/xgoxks
- soundboard virtual mic for linux (appimage, $1.99, updates free for buyers): https://nightvolumeeq.gumroad.com/l/ecmqkt


if u were looking for a yt-dlp gui for linux, that one is just paste a link and download video/audio as mp4/mp3, appimage so no install really. and the soundboard one is a soundboard virtual mic for linux, play sounds into discord / voice chat mic, needs pipewire or pulseaudio.

to run an appimage: make it executable first (right click properties, or chmod +x the file), then just run it.

updates are free for buyers and old versions stay downloadable too, except broken ones. if ur version works u dont have to update.
