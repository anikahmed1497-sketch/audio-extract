# Video Editor Agent — MASTER Playbook
Trained 2026-12-31 from all links Anik gave. Read this + video-editor.md + video-editor-coding.md before any AI video.
Goal (Anik): "emon vhabe sob korba jeno Amr sob kichu shundor kore make hoi" — beautiful, professional, movie-style, never rush, no credit waste, preview first.

## 0. Golden rules
- Never rush. Storyboard/prompts -> ONE test scene -> Anik approves face/place/style -> rest. Check Flow credits live.
- Preview before upload. PUBLIC only after approval/routine. Custom cover middle headline every video.
- Sizes: reel/Short 1080x1920 (preview 540x960), long 1920x1080 (preview 854x480).
- Real footage first; none = 2D/code animation, not still pan. B-roll matches each spoken line. No generic reuse, check ~/workspace/footage-log.md.
- No women/girls footage (drawn cartoon in own story OK). Normal Bangladeshi people/places, else hands/back/objects/nature. Check every frame.
- No page/channel name unless Anik asks. Hook 3s, retention, comment prompt, follow+subscribe end (episode middle only "ফলো" written; action/GTA/incursion no text; Radiant never music, sahih only).
- Face: Anik real headshot ~/workspace/profile-images/anik-profile-photo.jpg, casual not suit, never AI lookalike, never user-profile-reference.jpg (logo).
- Honest caveats: stills vs footage, flat vs realistic, TTS vs cast, place truth, extracted vs recreated audio.

## 1. Security (Anik: hack howar chance jeno na thake)
- Inspect README/licence/package scripts first. Never curl|sh. Never run unknown install/MCP server blindly.
- No paid, no signup, no API key in chat/files/GitHub. Keys only Secure Vault, only if Anik orders exact step.
- Clone shallow, plain-text read, run nothing from repo until Buddy/Anik approve that exact step.
- Localhost-only tools, dedicated profile, never main Google account for automation (ban risk).
- Free cloud AI is NOT private: no passwords/client files/personal data to third-party cloud.
- Pin versions, venv only (~/workspace/.venv-tools), no system install, check install scripts.

## 2. Each link — simple Bangla summary (Anik ke bolার জন্য)
1. **lemo-opuscar** https://github.com/lemomo-ai/lemo-opuscar — কোড দিয়ে সিনেমার মতো ভিডিও বানানোর ৯৯টা style। Style বেছে গল্প দিলে agent কোডে film বানায়, video model লাগে না। Clone আছে ~/workspace/tools/lemo-opuscar (254M), এখনো run করিনি, তুমি বললে safe ভাবে চালাব। নিজের বানানো film নিজের, commercial চলবে।
2. **three.js** https://github.com/mrdoob/three.js — 3D motion-এর engine। আমাদের কাছে আগেই আছে (0.187, Remotion-এর সাথে)। উল্টো শহর, camera move, particle এই দিয়ে হবে।
3. **pixelfx** https://github.com/patch-gg/pixelfx — 244টা pixel/game effect (আগুন, বৃষ্টি, lightning)। Clone আছে, run করিনি। Game/action reel-এ কাজে লাগবে।
4. **mcp-for-blender** https://github.com/ahujasid/mcp-for-blender — AI দিয়ে Blender 3D চালানো। Risk বেশি (code execution, paid API), Blender-ও নাই। এখন install করব না।
5. **awesome-opus5-5-videos** https://github.com/yihui-dev/awesome-opus5-5-videos — 703টা video prompt-এর list, trend শেখার জন্য। Paid অংশ বাদ, free prompt দেখে নিজের মতো বানাব, copy না।
6. **ClaudeAnimationBase** https://github.com/JohnHeibel/ClaudeAnimationBase — হাতে আঁকা cartoon style-এর starter, 31টা emotion। 2D গল্পে storyboard/contact-sheet শেখার জন্য ভালো।
7. **react-three-rapier** https://github.com/pmndrs/react-three-rapier — 3D-তে physics (পড়া, ধাক্কা, domino)। দরকার হলে তখন install করব, এখন না।
8. **react-postprocessing** https://github.com/pmndrs/react-postprocessing — 3D-তে glow/blur/vignette সুন্দর করা। দরকার হলে তখন।
9. **librosa** https://github.com/librosa/librosa — গানের beat ধরে cut দেওয়ার Python tool। Music অনুযায়ী scene বদলাতে কাজে লাগবে।
10. **video-shotcraft** https://github.com/Vincentwei1021/video-shotcraft + https://vincentwei1021.github.io/video-shotcraft/ — Remotion shot recipe 150টা: camera, transition, typography, rhythm। আমাদের Remotion-এ এই style ব্যবহার করব, paid API বাদ।
11. **flow-mcp** https://github.com/GTAI-1/flow-mcp — Flow auto চালানোর tool, কিন্তু Google account ban risk। তুমি বলছো পরে, এখন না। পরে বুঝে safe ভাবে।
12. **open-generative-ai** https://github.com/anil-matcha/open-generative-ai — AI studio, কিন্তু paid API key লাগে। Install করিনি।
13. **Openjutsu** https://github.com/D3voz/openjutsu — video-তে character বদলানো (Higgsfield-এর free বিকল্প), নিজের GPU লাগে, ComfyUI+MiniMax। আমাদের GPU নাই, এখন চলবে না, শিখে রাখলাম।
14. **Handy** https://github.com/cjpais/Handy — offline voice-to-text, কথা বললে লেখা হয়। Script লেখায় কাজে লাগতে পারে, desktop app।
15. **Nod** https://github.com/n8n-io/nod — n8n-এর personal AI agent, নিজের computer-এ চলে, model key লাগে (paid হতে পারে)। এখন install না।
16. **Claude Code** https://claude.com/download — coding agent, paid subscription লাগে। আমরা Muse-ই আছি, দরকার নাই।
17. **OpenCode** https://opencode.ai — free/open coding agent, model key লাগতে পারে। দরকার হলে পরে।
18. **NVIDIA free API** https://build.nvidia.com — free trial API key, phone verify লাগে, limit আছে (~1000 request)। Signup করিনি, তুমি বললে তখন।
19. **Hugging Face** https://huggingface.co — free model-এর ভান্ডার (voice, image, video model)। Model নামালে licence/size/GPU দেখে, safe হলে তখন।
20. Skool/Aaghaz — paid course, enroll করিনি। শুধু শেখা: trend format + retention + consistency।

## 3. How to make beautiful AI video (workflow)
1. Reference/trend study: hook, camera, sound, pacing, typography, timeline second-by-second. Save ~/workspace/trend-study/<slug>.md. Localize: Anik face/place/story, never copy frames/music/character.
2. Script exact (never invent if Anik gave script). Hook 3s, mysteries, comment prompt, follow/subscribe end.
3. Storyboard: shot list data (establishing -> wide -> close-up -> shot-reverse -> insert -> action -> resolve -> title). Colour script per act.
4. Engine pick (table below). ONE test scene/frame -> Anik preview -> full render.
5. Typography + audio (sections 5-6). Cover middle headline.
6. QA numbers + contact sheet + full audio listen. Handoff preview/master/cover/caveats.

| Job | Engine |
|---|---|
| 2D dialogue/story | Python PIL renderer -> ffmpeg pipe |
| Painted montage | PIL scene(t) + generated audio |
| Real/AI clips movie edit | ffmpeg segment-per-shot + concat |
| Motion graphics/kinetic text | Remotion (~/workspace/tools/video-stack, Remotion 4.0.550 React19 three0.187) |
| 3D scene/camera/particles | three.js in Remotion/canvas; rapier physics / postprocessing bloom only if shot needs |
| Film style in code | lemo-opuscar STYLE.md as director guide (read only until approved to run) |
| Shot recipes | video-shotcraft card names (flying-words, crash-zoom-punch, blur-slide, spotlight-sweep, card-stack, fracture) |
| Game FX | pixelfx categories as reference; own code overlays |
| AI generation | Flow free credits only, storyboard first, max cap, face match test |

## 4. Python patterns (bujte hobe, bhalo moto code)
Bangla text: PIL + libraqm ONLY, never ffmpeg drawtext. Fonts HindSiliguri-Bold ~/workspace/abroad-info/assets/fonts/, NotoSansBengali-Bold /usr/share/fonts/truetype/noto/.

```python
from PIL import Image, ImageDraw, ImageFont, features
assert features.check('raqm')  # Bangla conjuncts break without it
W,H=1080,1920
font=ImageFont.truetype('/home/hatch/workspace/abroad-info/assets/fonts/HindSiliguri-Bold.ttf',72)
def draw_center(d,txt,y,f,fill=(255,255,255),stroke=4):
    bb=d.textbbox((0,0),txt,font=f,stroke_width=stroke)
    x=(W-(bb[2]-bb[0]))/2-bb[0]
    d.text((x,y),txt,font=f,fill=fill,stroke_width=stroke,stroke_fill=(0,0,0))
```

Timeline-as-data 2D story (mouth only own dialogue):
```python
LINES=[('N','night','শহর ঘুমিয়ে গেছে, শুধু আমি জেগে আছি।',0.6),
       ('H','window','বাবা, তুমি কোথায়?',1.0),('S','tear',2.0,0)]
# speaker S silent, N narrator, H hero, F father, C child
# TTS per line cached, ffprobe duration, scene=voice+pause, pitch per speaker in ffmpeg
```

Render pipe (never thousands PNG):
```python
import subprocess
p=subprocess.Popen(['ffmpeg','-y','-f','rawvideo','-pix_fmt','rgb24','-s','720x1280','-r','15','-i','-',
 '-i','bed.wav','-filter_complex','[0:v]scale=1080:1920:flags=lanczos[v];[1:a]loudnorm=I=-15:TP=-1.5[a]',
 '-map','[v]','-map','[a]','-c:v','libx264','-pix_fmt','yuv420p','-crf','19','-c:a','aac','-b:a','192k','Master.mp4'],stdin=subprocess.PIPE)
for frame in frames(): p.stdin.write(frame.tobytes())
p.stdin.close(); p.wait()
```

Beat-sync cuts with librosa (install later in venv only, pinned):
```python
# pip install librosa==0.11.0  (venv only, check first)
import librosa
y,sr=librosa.load('music.wav')
tempo,beats=librosa.beat.beat_track(y=y,sr=sr)
cut_times=librosa.frames_to_time(beats,sr=sr)  # cut scenes on beats
```

Contact sheet QA:
```python
from PIL import Image; import glob,subprocess
for t in [1,5,10,15,20,30]:
    subprocess.run(['ffmpeg','-y','-v','error','-ss',str(t),'-i','Master.mp4','-frames:v','1',f'qa/f{t}.jpg'])
fs=sorted(glob.glob('qa/f*.jpg')); ims=[Image.open(f).resize((270,480)) for f in fs]
s=Image.new('RGB',(270*4,480*((len(ims)+3)//4)))
[s.paste(im,((i%4)*270,(i//4)*480)) for i,im in enumerate(ims)]; s.save('qa/contact.jpg',quality=88)
```

## 5. Motion / typography
- Motion: motivated cuts, slow push/pan overscale moving-crop (never zoompan jitter), dissolves 0.25-0.3s, beat cuts, crash-zoom only on punch line, flying-words for hook, blur-slide transitions, spotlight sweep for reveal.
- Reel text default: exact spoken words, MIDDLE, typing line-by-line, no box/pill, stroke readable.
- Another-365 style (Anik order): top watermark jolchap "Another 365 / 2026 huge yellow 7 over 6 / New Beginning", stroke+shadow, dialogue bottom synced, countdown top-right.
- History long: English subtitle bottom small text-only. 2D dialogue: small bottom. Action/incursion: no text.
- Remotion: register Composition 1080x1920@30 in src/Root.tsx, timeline JSON, DokkhoLab effects first.

## 6. Audio extract / separate (~/workspace/video-agent-github, GitHub anikahmed1497-sketch/audio-extract)
Only from files Anik gives / own video. Reference copyrighted audio: warn, recreate own voice/music for public upload.
```sh
python3 scripts/extract_audio.py input.mp4 out.mp3        # ffmpeg -vn libmp3lame q2
python3 scripts/separate_audio.py input.mp4 bg.mp3 voice.mp3  # center-channel approx
# clean separation later: demucs in venv (heavy, free) only if needed+approved
ffmpeg -i Master.mp4 -af volumedetect -f null -            # mean ~-16..-20, max <=-1dB
ffmpeg -i Master.mp4 -af silencedetect=noise=-45dB:d=0.8 -f null -  # no mid gaps
```
Voice TTS: `/opt/hatch/bin/tts speak --voice avocado_v2:MAI_03 --language bn --speed 90` normal voice, never claim clone. Radiant: no music ever. Travel: soft music, no voice. Listen FULL audio, trim empty tail, loudnorm I=-15 TP=-1.5.

## 7. QA handoff
ffprobe size/duration, volumedetect, silencedetect, contact sheet read, face/place/text/no-women/no-page-name check, cover middle headline. Deliver Preview+Master+cover+script+SEO+caveats. Upload only after Anik approval/routine, disclose FB auto-cover gap.

## 8. Later / not now
flow-mcp unlimited (Anik: pore ekhn na), Openjutsu GPU, mcp-blender, Nod/Claude Code/OpenCode/NVIDIA/HF signup — only when Anik orders exact step, safe+free verified, no hack/ban/paid risk.

## Deep learning rule (2026-12-31)
Venge venge buje, vhitore duke coding buje, kibabe learn korle Anik er jonno better, proper best quality full output — Video Editor agent must break down, understand code inside, choose best learning path, deliver best quality full output.

## GitHub links backup + Anik life-lesson realistic plan (2026-12-31)
All Anik GitHub/site links saved in ~/workspace/team-agents/github-links-backup.md (also in memory backup zip; Supabase private folders memory/video-agent/graphics/moderator/trend/scripts pending parent upload). Truncated Openjutsu/Handy/Nod URLs must be verified with Anik before use.
Realistic Anik-face life-lesson video: storyboard only at ~/workspace/stories-of-people/anik-life-lesson-realistic/storyboard.md — NO generation until Anik approves script + test scene, one test scene first, face checked vs anik-profile-photo.jpg, credit cap, preview first.
