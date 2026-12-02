<div align="center">

![Header](https://capsule-render.vercel.app/api?type=waving&color=0D1117&height=170&section=header&text=Luiz%20Blum&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36)

**Software Engineer**

Computer Engineering (Systems Programming) + Computer Science minor at UC Santa Cruz<br>
Graduating March 2027 · Seeking full-time roles starting March 2027

[![Portfolio](https://img.shields.io/badge/Portfolio-luizblum.com-7C3AED?style=for-the-badge&logo=google-chrome&logoColor=white)](https://luizblum.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-luizcauet-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/luizcauet)
[![Resume](https://img.shields.io/badge/Resume-PDF-16A34A?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://luizblum.com/assets/Luiz%20Cauet%20Castilla%20Ruy%20Blum%20Resume%202027.pdf)

</div>

I build backend services and tools for musicians.

<div align="center">

[![Core tools](https://skillicons.dev/icons?i=py,cpp,c,ts,pytorch,tensorflow,fastapi,postgres,docker,linux,git,godot&perline=12)](https://skillicons.dev)

</div>

## 🧠 Selected work

### [Slug Collective](https://github.com/LuizCauet/slug-collective)

I built a Cloudflare Workers app for the music club I founded. Musicians scan a QR code at check-in, and hosts review groups matched by shared taste. For chat, a SQLite uniqueness constraint lets the client safely retry a send. An integration test sends the same message four times concurrently and checks that only one copy is stored.

[Source and screenshots](https://github.com/LuizCauet/slug-collective) · [CI run with 123 passing tests](https://github.com/LuizCauet/slug-collective/actions/runs/41967058543/job/127046389319)

**JavaScript · Cloudflare Workers · D1 / SQLite**

### [The Audition](https://luizblum.com/#project/audition)

I led a 13-person student team that shipped a playable Windows demo in Godot. I also built a voting site that collected 768 comparisons across 100 guitar solos. A PyTorch model trained on listener-derived Elo scores reached 0.81 Spearman rank correlation on 20 held-out solos.

[Windows demo](https://bhranthrok.itch.io/the-audition-v0) · [Engineering case study](https://luizblum.com/#project/audition)

**Godot · Python · PyTorch**

### [Resonance](https://luizblum.com/#project/resonance)

Describe a sound, choose one of five matching synthesizer presets and ask for an edit. I co-designed the retrieval-augmented generation pipeline, connected the Next.js interface to CLAP search in PostgreSQL/pgvector, and built the FastAPI endpoint that applies parameter edits and returns a fresh WAV preview.

[Search integration](https://github.com/andrewweckwerth/Resonance/commit/7d3e2218643b98ad07ae96076f7cc3f922b64f2a) · [Edit and preview endpoint](https://github.com/andrewweckwerth/Resonance/commit/9af9adb88251ac3942925e0ba5e977f3ec203d0d) · [Recorded demo](https://youtu.be/h_kILWrje5k)

**Next.js · Python · FastAPI · PostgreSQL / pgvector**

## ⚙️ More engineering work

- **C and POSIX sockets.** On a two-person HTTP/1.1 server project, I wrote the request parser and fixed truncated uploads by buffering partial reads. The server passed eight text and binary transfer cases and Valgrind checks for GET and PUT.
- **Computer vision.** Adding a convolutional layer raised validation accuracy from 62.6% to 71.5% on 1,000 images under matched single-seed training conditions. I integrated the model into an OpenCV webcam controller. [Experiment report](https://github.com/LuizCauet/P6-CMPM146/blob/main/docs/EXPERIMENT_REPORT.md)

<div align="center">

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0D1117&height=110&section=footer)

</div>
