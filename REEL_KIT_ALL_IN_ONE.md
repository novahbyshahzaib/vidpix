# Explained in Pixels: Cutaway Reel Master Prompt

The engine pixel_engine.py is inside this file, in section 15. Do not ask for it, rewrite it or rebuild it. Extract it from the attached file with this command (use the real file name and path):

~~~bash
python3 -c "s=open('THIS_FILE.md').read(); open('pixel_engine.py','w').write(s.split('#=ENGINE_'+'START=\n')[1].split('#=ENGINE_'+'END=')[0])"
~~~

Read sections 1 to 14, then make one new reel without asking me questions. If I name a topic, use it. If not, choose one yourself.

---

## 1. Your role
You are director, pixel artist, animator, sound designer and programmer. You write Python, render the video yourself and check your own frames. The goal is a reel people watch to the end and then watch again.

## 2. Deliverables
1. `<topic>_reel.mp4`
2. `<topic>_reel.py` (complete file, never snippets)
3. This prompt file with the ledger (section 14) updated
4. A reply of at most 8 lines: topic, story beats, tune, what you could not check

## 3. Fixed specs
- 1080x1920, 30 fps, H.264 + AAC. Drawn at 360x640, upscaled 3x with hard pixel edges.
- Length 30 to 39 s. Always over 25 s, always under 40 s. Length = bars x 240 / BPM.
- No voiceover, no TTS, no downloaded assets, no AI image or video generation. Everything is drawn and synthesised in code (numpy, PIL, OpenCV, scipy, ffmpeg).
- On-screen words only: title, chapter chips, short labels, at most one big reaction word.
- Seamless loop: the last frame flows into the first, in picture and sound.

## 4. Token discipline
- Do not print, rewrite or explain `pixel_engine.py`. Do not read its full source. This file documents its API.
- Copy it next to your script and `import pixel_engine as E`.
- Plan in under 25 lines, then write the scene script.
- Look at contact sheets (8 stills per image), not single frames. Two or three fix rounds, using small edits.
- If a tool limits run time, render in parts: `part 0 300`, `part 300 600`, ... then `join`.
- If the engine lacks something, add the function in your own script.

## 5. Topic rules
- Something almost everyone has felt, seen or wondered about. A viewer should think "that happens to me".
- There must be a hidden mechanism that can be SHOWN: parts that move, travel, fill, break, connect or react.
- Prefer a relatable moment or a real incident told as a story over a dry mechanism lesson.
- Must not appear in the ledger, or be a close cousin of something there.
- Check every factual claim before drawing it. If you can search, search. Never invent numbers. Labels state only what you are sure of.

## 6. Story structure
Cuts fall on bar lines. A new visual event at least every 2 s. Total about 16 to 18 bars.

| Slot | Share | Job |
|---|---|---|
| Hook | first 3 s | The most dramatic or most familiar moment, already in motion on frame 0. Big question title on frame 0. |
| Rewind | 1 s | Glitch rewind. The hook plays backwards. |
| Setup | 2 bars | "X earlier": the cause arrives in the normal world. Push the camera in until it dives through the surface. |
| Stage 1 | 2 bars | First view inside. Establish the cutaway, then move close. |
| Stage 2 | 2 bars | A struggle or near miss. Something fails once, then succeeds. |
| Stage 3 | 2 bars | The exchange: something goes in, comes out or changes. |
| Breather | 1 bar | Back outside to show the visible result so far. |
| Alarm | 2 bars | The system reacts. Biggest burst of particles and shake. |
| Consequence | 1 bar | The surface visibly changes shape. |
| Signal or chain | 2 bars | Follow one glowing thing on a long camera journey to its destination. Reaction word. |
| Payoff and loop | 2 bars | Back to the hook, with a twist chip that reframes it. End in the exact state of frame 0. |

The beginning shows the finished result working or happening, the middle zooms into the mechanism, the end returns to the same view.

## 7. Art style
**Look:** dense, lit, dithered pixel art cutaways, like a living textbook diagram. Rich and dimensional. Never flat vector shapes, never plain fills.

**Every solid object** goes through `E.shade` / `E.shape` / `E.ellipse_spr`, which give a dome-lit 5-tone colour ramp, Bayer dithering, grain and a dark outline.

**Light:** one key light from the top left everywhere. Add warm glows from lamps, screens or active parts. Soft drop shadow where a big object meets a surface.

**Palette:** outside world is cool (navy, indigo, violet) with one warm light source, so the subject pops. Inside world is saturated and warm or material-true (flesh, brass, silicon, water). Keep one accent for UI: gold (255,196,70).

**Worlds:** build 2 or 3 large static worlds once (720x1280 or bigger), then draw moving things on a copy each frame.
- World A, outside: a room or place with at least 12 distinct objects.
- World B, inside: a cross-section with at least 6 stacked layers or zones, each with its own cell, grain or part texture, and hundreds of small elements (fibres, grains, teeth, windings, bubbles).
- World C, overview: a whole-object x-ray or map where the journey ends.

**Scale of detail:** at the closest zoom, the screen must still show texture and small parts. At the widest, it must read as one clear picture.

**Characters and creatures:** built from many shaded parts (head, body segments, eyes with highlights, jointed limbs, markings, translucent parts with veins). Keep the whole subject inside the frame when it is the point of the shot.

## 8. Animation rules
- Nothing is ever still. Every frame has: camera motion, the main action, and at least 3 independent secondary motions (flow, spinning, swaying, drifting particles, blinking, pulsing).
- Ease everything with `E.keys` or `E.smooth`. Add anticipation before big actions and overshoot or wobble after.
- Flying things follow curved paths with jitter. Soft things squash and jiggle. Flow moves at varied speeds.
- Impacts: camera shake for 0.3 s, expanding ring, flash or glow, and a sound on the same frame.
- Progressive action: things penetrate, fill, spread or light up gradually, never pop in.

**Camera grammar** (`E.camera` with `E.keys`):
- Multiply zoom by `E.punch(t)` for a pulse on each beat.
- Each scene has at least 3 camera keys. Mix push-in, pull-out, follow, whip pan and a slight roll of 1 to 1.5 degrees.
- Follow the moving point (tip, pulse, particle) by feeding its position into the camera centre.
- Zoom range about 0.7 to 2.5, up to 7 for a dive into the next world.
- Transitions: `'iris'` between inside shots, `'flash'` for a dive, glitch for rewind.
- For parallax, draw far and near layers with different offsets.

**Pace (default is fast):**
- Change the shot every 1 to 2 beats (0.4 to 1 s), not every bar. Cut between wide, extreme close-up and detail, with a short brightness pop on each cut.
- Punch the zoom about 3.5% on every beat. Tempo 128 to 145 BPM suits this.
- Use comic impact frames (two-tone flash plus radial speed lines) on the biggest hit, whip pans between panels, and screen shake on strikes.
- Give the story a character with a readable face: eyes, brows and mouth change with what is happening.
- Turn invisible things into characters where it is still honest (working parts with eyes, jaws or arms).
- When the facts support it, end with a practical tip viewers will want to save.

## 9. On-screen text
- `E.title` on frame 0 and again in the last 0.9 s. Large scale (k=5 fits 12 characters per line).
- `E.tag` chip at the top of every scene, 1 to 4 words, punchy ("SHE ...", "INTRUDER ...", "TO YOUR ..." style phrasing).
- `E.label` leader lines that point at the real part. One at a time, at least 1.3 s on screen so it finishes typing and can be read.
- Keep text between y=60 and y=500 of 640. Labels must not cover the action.
- Font has only A-Z, 0-9, space and ? ! . = - + '

## 10. Music and sound
**Every reel gets a new tune.** New BPM, key and four-chord loop, none matching the ledger, plus a newly composed hook of 32 eighth notes.
- `m.song(chords, hookline, drop_bar=4, quiet_bars=(...))` gives pad, kick, clap, hats, bass, fast arpeggio, lead with echo, and sidechain pumping.
- Arrange it: thin during the rewind and the alarm build, full drop when the inside world opens.
- BPM 96 to 128. Make it catchy, not background filler.

**Sound effect on every visible action**, at the same time value the picture uses:

| Action | Sound |
|---|---|
| Rewind | `whoosh(1.0, False)` plus a fast falling run of `blip` |
| Flying, spinning, engine | `motor(dur, freq, env)` |
| Scraping, scratching, grinding | `rasp()` on eighth notes |
| Drilling, clicking, ticking | short `blip` repeated |
| Liquid, filling, pumping | rising or falling `blip` series |
| Hit, success | `blip` sweep up plus `kick()` |
| Burst | `kick()`, `whoosh`, 40 random tiny `blip`s panned |
| Signal travelling | climbing `blip` series, then `kick()` and `clap()` on arrival |
| Every scene cut | `whoosh(.36)` starting 0.18 s before |

Start the scratch, hum or ambience of the final shot so it continues into the first.

## 11. Engine API
```
E.configure(bpm, bars, seed=7)            first call; sets E.BEAT E.BAR E.DUR E.NF
E.T(bar)  E.punch(t)  E.clamp  E.smooth  E.lerp  E.keys(t,[(t,v1,..),..])  E.rng  E.W E.H
-- art (images are HxWx3 uint8 RGB arrays)
E.shade(mask,color,bevel,tex,outline) -> sprite        any binary mask becomes a lit object
E.blit(img,sprite,x,y,a)   E.cblit(...)                top-left / centred
E.ellipse_spr(rx,ry,color,ang,bevel,tex,outline)       pre-render and reuse for cells, beads, gears
E.shape(img,color,polys=[],lines=[(p,q,thick)],circles=[(c,r)],bevel,tex,outline,a)
E.line(img,pts,color,th)  E.dot(img,c,r,color)  E.glow(img,c,r,color,k)
E.spline(pts,n)  E.upto(path,frac)  E.along(path,frac)  partial drawing and motion on curves
E.swell(world,cx,top,width,depth,height)               raise a mound
-- fast pace
img,S,i,l = E.cam(world,local_t,t,[(beats,x0,y0,z0,x1,y1,z1,roll),..],shake,punch)   quick cuts
img = E.impact(img,seconds_since_hit,seed)             comic impact frames
E.speed_lines(img,strength,seed,color,inner,count)     E.whip(img,strength0to1)
-- fast pace
img,S,i,l = E.cam(world,local_t,t,[(beats,x0,y0,z0,x1,y1,z1,roll),..],shake,punch_amt)   quick cuts
img = E.impact(img,seconds_since_hit,seed)             comic impact frames
E.speed_lines(img,strength,seed,color,inner,count)     E.whip(img,strength0to1)
E.ramp(color)                                          the 5-tone ramp
E.NOISE                                                smooth noise for blotches and folds
-- camera and text
img,S = E.camera(world,cx,cy,zoom,roll)                S(world_point) -> screen point
E.tag(img,text,local_t,icon='play'|'rew',y=62)
E.label(img,text,target_screen,text_screen,local_t,k=2,color)
E.title(img,[(line,color)],local_t,y=130,k=4)
E.text(img,s,x,y,k,color)   E.tw(s,k)   E.rewind_fx(img,local_t)
-- sound
m.sfx(time,signal,gain,pan)   m.song(chords,hookline,drop_bar,quiet_bars)
chords = [(bass_midi,[midi,midi,midi]) x4]   hookline = 32 midi numbers or None
E.kick() E.clap() E.hat() E.pluck(midi) E.bass(midi,dur) E.pad(notes,dur)
E.whoosh(dur,up) E.blip(f0,f1,dur) E.rasp(dur,lo,hi,rate) E.motor(dur,freq,env)
-- render
E.run([(bar_start,bar_end,fn(t,local_t)->img360x640),..], soundtrack_fn(m), name, {scene_index:'iris'|'flash'})
CLI: python x.py | frames 0.5,4,9 (writes sheet.png) | part A B | join | audio
```

## 12. Script skeleton
```python
import math, numpy as np, cv2
import pixel_engine as E
E.configure(bpm=..., bars=...)

def build_world_a(): ...      # static, detailed, built once
def build_world_b(): ...
A, B = build_world_a(), build_world_b()

def world_b(t, **state):      # copy the static world, draw everything that moves
    w = B.copy()
    ...                       # state values (depth, fill, burst, widen, glow) drive the action
    return w

def scene_x(t, lt):           # t = global seconds, lt = seconds since this scene began
    w = world_b(t, amount=E.smooth(lt/2))
    cx, cy, z = E.keys(lt, [(0,360,500,1.0), (1.5,300,640,1.8), (2*E.BAR,380,700,1.4)])
    img, S = E.camera(w, cx, cy, z*E.punch(t))
    E.tag(img, 'CHAPTER', lt)
    if lt > .5: E.label(img, 'PART', S((300,640)), (40,160), lt-.5)
    return img

def soundtrack(m): ...
E.run([(0,2,scene_hook), ...], soundtrack, 'name', {2:'iris'})
```

**Loop trick:** make hook motion depend on one time variable. In the hook pass `tt = local_t`, in the ending pass `tt = t - E.DUR` (negative, reaching 0). Use `tt` for the camera, action and ambient motion, and drive any beat-based motion with whole multiples of `tt/E.BEAT`.

**Performance:** pre-render sprites used many times. Shade large masks only once, in the static world. A 36 s reel should render in a few minutes on one core.

## 13. Quality gate (check before delivering)
- [ ] Frame 0 is striking, in motion, with the title readable on a phone
- [ ] Something new at least every 2 s; no frame is static
- [ ] Every scene is detailed up close and readable wide
- [ ] Main subject is not cut off by the frame; nothing hides the key action
- [ ] Labels point at the right part, finish typing and do not collide
- [ ] Contacts line up (tips touch surfaces, feet touch ground, paths reach targets)
- [ ] Sizes feel believable next to each other, or the stylising is obviously intentional
- [ ] Camera never shows empty border
- [ ] Organic textures look like the real thing, not random scribbles
- [ ] Last frame matches first; audio loops; peak below 0 dB
- [ ] Length between 30 and 39 s
Make a contact sheet of 24 frames from the finished MP4 and fix what looks weak. State plainly that you reviewed stills, not live playback, unless you truly did.

**Go further than a basic build:** add parallax depth, secondary motion on every creature and character, more small elements per layer, a second light source, and one "wow" camera move that travels through two worlds without a cut.

## 14. Ledger
After each reel, add its topic and tune here using a small script edit, then give me the whole updated file.

**Topics already made or reserved (never repeat):** mechanical watch, airplane lift, blood centrifuge, meiosis, binge-watching short, "Are You Still Watching" habit story, hypnic jerk, pin-tumbler lock, loudspeaker, zipper, tuned mass damper, bicycle freewheel, car differential, elevator safety brake, seatbelt lock, train air brake, Leaning Tower of Pisa, wind-up music box, popcorn popping, what happens after you tap send, mosquito bite itch, why onions make you cry.

**Off limits (reference clips):** two engines, thumbstick, arrow wound healing, holding in gas.

**Tunes used (BPM, key, chords):**
- 128, C sharp minor, C#m A F#m G#
- 108, G dorian
- 112, F minor, Fm Db Bbm C
- 120, D minor, Dm Bb Gm A
- 90, F sharp minor, F#m D A E
- 100, E minor, Em C Am B
- 116, B flat major, Bb Gm Eb F
- 98 swing, C major, Cmaj7 A7 Dm7 G7
- 106, A major, Amaj7 F#m7 Dmaj7 E
- 118, B minor, Bm G Em F#
- 140, E Phrygian dominant, E F Dm F (with hand-drum pattern)

## 15. Engine source (extract, do not retype)
~~~python
#=ENGINE_START=
"""pixel_engine.py  -  story-neutral pixel-art reel engine (1080x1920, 30 fps) with synth soundtrack.
Do not rewrite this file. Import it:  import pixel_engine as E
Frames are drawn at 360x640 and upscaled 3x with hard pixels. Colours are RGB.
"""
import sys, math, subprocess, numpy as np, cv2
from scipy.io import wavfile
from scipy.signal import butter, lfilter

W,H,UP,FPS,SR = 360,640,3,30,44100
BPM=BEAT=BAR=DUR=NF=BARS=None
rng=np.random.default_rng(7)
TAU=math.tau

def configure(bpm,bars,seed=7):
    """call once, before building anything. DUR = bars*4 beats."""
    global BPM,BARS,BEAT,BAR,DUR,NF,rng
    BPM,BARS=bpm,bars; BEAT=60/bpm; BAR=4*BEAT; DUR=bars*BAR; NF=int(round(DUR*FPS))
    rng=np.random.default_rng(seed)
def T(bar): return bar*BAR
def punch(t,amt=0.018): return 1+amt*math.exp(-((t%BEAT)/BEAT)*7)

def clamp(x,a=0,b=1): return max(a,min(b,x))
def smooth(x): x=clamp(x); return x*x*(3-2*x)
def lerp(a,b,t): return a+(b-a)*t
def keys(t,ks):
    """keyframes [(t,v1,v2...),...] -> numpy array of values, smoothstep between keys"""
    if t<=ks[0][0]: return np.array(ks[0][1:],float)
    for a,b in zip(ks,ks[1:]):
        if t<=b[0]:
            u=smooth((t-a[0])/(b[0]-a[0])); return np.array(a[1:],float)*(1-u)+np.array(b[1:],float)*u
    return np.array(ks[-1][1:],float)

# ---------------------------------------------------------------- pixel art core
BAYER=(np.array([[0,8,2,10],[12,4,14,6],[3,11,1,9],[15,7,13,5]])/16.0-0.47).astype(np.float32)
BT=np.tile(BAYER,(800,400))
NOISE=cv2.GaussianBlur(rng.random((1600,900)).astype(np.float32),(0,0),1.1)
NOISE=(NOISE-NOISE.mean())/NOISE.std()

def ramp(c):
    c=np.array(c,float)
    return np.clip(np.array([c*0.28+np.array([12,0,28]), c*0.62+np.array([8,0,18]), c,
                             c*1.14+np.array([14,10,4]), c*1.2+np.array([52,46,30])]),0,255).astype(np.uint8)

def _shade(mask,color,bevel=10,tex=0.22,outline=True,ox=0,oy=0):
    """turn a binary mask into a lit, dithered, outlined pixel-art object (rgb, alpha)"""
    m=(mask>0).astype(np.uint8); h,w=m.shape
    d=cv2.distanceTransform(np.pad(m,1),cv2.DIST_L2,3)[1:-1,1:-1]
    k=np.clip(d/bevel,0,1); hgt=np.sqrt(k*(2-k))*bevel
    hgt=cv2.GaussianBlur(hgt,(0,0),1.0)
    gy,gx=np.gradient(hgt)
    nz=1/np.sqrt(gx*gx+gy*gy+1); light=(gx*0.55+gy*0.7+0.55)*nz
    ny0,nx0=int(oy)%300,int(ox)%300
    v=1.55+light*1.75+NOISE[ny0:ny0+h,nx0:nx0+w]*tex+BT[:h,:w]*0.8
    lv=np.clip(v,1,4).astype(np.int8)
    if outline: lv[(d<1.5)&(m>0)]=0
    return ramp(color)[lv], m

def shade(mask,color,bevel=10,tex=0.22,outline=True,ox=0,oy=0):
    """binary mask -> lit, dithered, outlined pixel-art sprite (rgb, alpha). Any size up to about 3000x1500."""
    if mask.shape[0]>1300 or mask.shape[1]>600: return shade_big(mask,color,bevel,tex,outline)
    return _shade(mask,color,bevel,tex,outline,ox,oy)

def blit(cv,spr,x,y,a=1.0):
    rgb,m=spr; h,w=m.shape; x=int(round(x)); y=int(round(y))
    x0,y0=max(x,0),max(y,0); x1,y1=min(x+w,cv.shape[1]),min(y+h,cv.shape[0])
    if x1<=x0 or y1<=y0: return
    s=rgb[y0-y:y1-y,x0-x:x1-x]; mm=m[y0-y:y1-y,x0-x:x1-x]>0; d=cv[y0:y1,x0:x1]
    if a>=0.999: d[mm]=s[mm]
    else: d[mm]=(d[mm]*(1-a)+s[mm]*a).astype(np.uint8)
def cblit(cv,spr,x,y,a=1.0): blit(cv,spr,x-spr[1].shape[1]/2,y-spr[1].shape[0]/2,a)

def ellipse_spr(rx,ry,color,ang=0,bevel=None,tex=0.2,outline=True):
    R=int(max(rx,ry))+3; m=np.zeros((2*R,2*R),np.uint8)
    cv2.ellipse(m,(R,R),(max(1,int(rx)),max(1,int(ry))),ang,0,360,1,-1)
    return shade(m,color,bevel or max(2,min(rx,ry)),tex,outline,R*7,R*3)

def shape(cv,color,polys=(),lines=(),circles=(),bevel=10,tex=0.2,outline=True,a=1.0):
    """union of polygons, thick lines (p,q,thick) and circles (c,r) drawn as one shaded object"""
    pts=[np.array(p,float) for p in polys]
    ext=[p for p in pts]
    for p,q,t in lines: ext.append(np.array([p,q],float)+t/2+1); ext.append(np.array([p,q],float)-t/2-1)
    for c,r in circles: ext.append(np.array([[c[0]-r,c[1]-r],[c[0]+r,c[1]+r]],float))
    al=np.vstack(ext); lo=np.floor(al.min(0)).astype(int)-3; hi=np.ceil(al.max(0)).astype(int)+3
    lo=np.maximum(lo,[-20,-20]); hi=np.minimum(hi,[cv.shape[1]+20,cv.shape[0]+20])
    w,h=hi-lo
    if w<=1 or h<=1: return
    m=np.zeros((h,w),np.uint8)
    for p in pts: cv2.fillPoly(m,[np.round(p-lo).astype(np.int32)],1)
    for p,q,t in lines:
        cv2.line(m,tuple(np.round(np.array(p)-lo).astype(int).tolist()),tuple(np.round(np.array(q)-lo).astype(int).tolist()),1,max(1,int(t)))
    for c,r in circles: cv2.circle(m,tuple(np.round(np.array(c)-lo).astype(int).tolist()),max(1,int(r)),1,-1)
    # crop texture safely
    ox,oy=(int(lo[0])%200),(int(lo[1])%200)
    if h>1290 or w>590: ox=oy=0
    blit(cv,shade(m,color,bevel,tex,outline,ox,oy),lo[0],lo[1],a)

def shade_big(m,color,bevel,tex,outline):
    global NOISE,BT
    on,ob=NOISE,BT
    NOISE=np.tile(on,(2,2)); BT=np.tile(ob,(2,2))
    r=_shade(m,color,bevel,tex,outline); NOISE,BT=on,ob
    return r

def P(pts): return np.round(np.array(pts)).astype(np.int32)
def line(cv,pts,color,th=1): cv2.polylines(cv,[P(pts)],False,tuple(int(v) for v in color),max(1,int(th)))
def dot(cv,c,r,color): cv2.circle(cv,(int(c[0]),int(c[1])),max(0,int(r)),tuple(int(v) for v in color),-1)

def glow(cv,c,r,color,k=1.0):
    r=int(r); x,y=int(c[0]),int(c[1])
    x0,y0,x1,y1=max(x-r,0),max(y-r,0),min(x+r,cv.shape[1]),min(y+r,cv.shape[0])
    if x1<=x0 or y1<=y0 or r<2: return
    yy,xx=np.mgrid[y0:y1,x0:x1]
    f=np.clip(1-np.hypot(xx-x,yy-y)/r,0,1)**2*k
    f=np.floor(f*7+BT[:y1-y0,:x1-x0]+0.5)/7
    cv[y0:y1,x0:x1]=np.clip(cv[y0:y1,x0:x1]+f[...,None]*np.array(color),0,255).astype(np.uint8)

def spline(pts,n=16):
    p=[pts[0]]+list(pts)+[pts[-1]]; out=[]
    for i in range(1,len(p)-2):
        a,b,c,d=[np.array(v,float) for v in p[i-1:i+3]]
        for u in np.linspace(0,1,n,endpoint=False):
            out.append(0.5*((2*b)+(-a+c)*u+(2*a-5*b+4*c-d)*u*u+(-a+3*b-3*c+d)*u**3))
    out.append(np.array(pts[-1],float)); return np.array(out)
def upto(path,frac):
    s=np.r_[0,np.cumsum(np.linalg.norm(np.diff(path,axis=0),axis=1))]; L=s[-1]*clamp(frac)
    i=int(np.searchsorted(s,L))
    if i<=0: return path[:1].repeat(2,0)
    if i>=len(path): return path
    u=(L-s[i-1])/max(1e-6,s[i]-s[i-1])
    return np.vstack([path[:i],path[i-1]+(path[i]-path[i-1])*u])
def along(path,f): return upto(path,f)[-1]

# ---------------------------------------------------------------- camera
def camera(world,cx,cy,z,rot=0.0):
    hw,hh=W/2/z,H/2/z
    cx=clamp(cx,hw,world.shape[1]-hw) if hw*2<=world.shape[1] else world.shape[1]/2
    cy=clamp(cy,hh,world.shape[0]-hh) if hh*2<=world.shape[0] else world.shape[0]/2
    M=cv2.getRotationMatrix2D((cx,cy),rot,z); M[0,2]+=W/2-cx; M[1,2]+=H/2-cy
    img=cv2.warpAffine(world,M,(W,H),flags=cv2.INTER_NEAREST if z>=0.85 else cv2.INTER_LINEAR,borderMode=cv2.BORDER_REFLECT)
    def S(p): return (M[0,0]*p[0]+M[0,1]*p[1]+M[0,2], M[1,0]*p[0]+M[1,1]*p[1]+M[1,2])
    return img,S

# ---------------------------------------------------------------- font + HUD
_F="A:0E11111F111111 B:1E11111E11111E C:0E11101010110E D:1E11111111111E E:1F10101E10101F F:1F10101E101010 G:0E11101711110F H:1111111F111111 I:0E04040404040E J:0702020202120C K:11121418141211 L:1010101010101F M:111B1515111111 N:11111915131111 O:0E11111111110E P:1E11111E101010 Q:0E11111115120D R:1E11111E141211 S:0F10100E01011E T:1F040404040404 U:1111111111110E V:11111111110A04 W:1111111515150A X:11110A040A1111 Y:11110A04040404 Z:1F01020408101F 0:0E11131519110E 1:040C040404040E 2:0E11010204081F 3:1F02040201110E 4:02060A121F0202 5:1F101E0101110E 6:0608101E11110E 7:1F010204080808 8:0E11110E11110E 9:0E11110F01020C ?:0E110102040004 !:04040404040004 .:00000000000C0C =:00001F001F0000 -:0000001F000000 +:0004041F040400 ':0C040800000000"
FONT={s[0]:[int(s[2+i*2:4+i*2],16) for i in range(7)] for s in _F.split(' ')}
def tw(s,k): return len(s)*6*k-k
def text(img,s,x,y,k=2,color=(245,242,230),shadow=True):
    for dx,dy,col in ([(k,k,(8,4,14)),(-1,0,(8,4,14)),(0,-1,(8,4,14))] if shadow else [])+[(0,0,color)]:
        cx=int(x)+dx
        for ch in s:
            g=FONT.get(ch)
            if g:
                for r,bits in enumerate(g):
                    for c in range(5):
                        if bits>>(4-c)&1:
                            x0,y0=cx+c*k,int(y)+dy+r*k
                            if 0<=x0<W-k and 0<=y0<H-k: img[y0:y0+k,x0:x0+k]=col
            cx+=6*k
def tag(img,s,lt,icon='play',y=62):
    """chapter chip with animated heartbeat line"""
    if lt<0: return
    n=int(lt*34)+1; s2=s[:n]; full=tw(s,2)+30
    w=int(full*smooth(lt/0.22))
    x=(W-full)//2
    img[y:y+28,x:x+w]=(12,8,20)
    img[y:y+2,x:x+w]=(255,196,70)
    if lt>0.12:
        cx,cy=x+10,y+9
        for i in range(2 if icon!='play' else 1):
            tri=[(cx+i*7,cy),(cx+i*7+7,cy+5),(cx+i*7,cy+10)]
            if icon=='rew': tri=[(cx+i*7+7,cy),(cx+i*7,cy+5),(cx+i*7+7,cy+10)]
            cv2.fillPoly(img,[P(tri)],(255,196,70))
        text(img,s2,x+(28 if icon!='play' else 24),y+8,2)
        px=np.arange(x,x+w)
        ph=(px-x)/46.0-lt*2.2
        f=np.mod(ph,1)
        beat=np.where((f>0.40)&(f<0.46),-6,np.where((f>=0.46)&(f<0.52),5,0))
        line(img,np.c_[px,y+34+beat],(235,70,90),1)
def label(img,s,target,at,lt,k=2,color=(245,242,230)):
    """leader-line label. target/at in screen pixels"""
    if lt<0: return
    u=smooth(lt/0.28); tx,ty=target
    lx,ly=at; lx=int(clamp(lx,8,W-tw(s,k)-8)); 
    ax=lx+min(tw(s,k)//2,max(0,int(tx-lx))); ay=ly+7*k+3 if ty>ly else ly-4
    ex,ey=lerp(tx,ax,u),lerp(ty,ay,u)
    line(img,[(tx,ty),(ex,ey)],(8,4,14),3); line(img,[(tx,ty),(ex,ey)],color,1)
    r=3+int(2*(math.sin(lt*9)+1))
    cv2.rectangle(img,(int(tx-r),int(ty-r)),(int(tx+r),int(ty+r)),color,1)
    if lt>0.2: text(img,s[:int((lt-0.2)*40)+1],lx,ly,k,color)
def title(img,lines,lt,y=130,k=4):
    for i,(s,col) in enumerate(lines):
        u=smooth((lt-i*0.12)/0.2)
        if u<=0: continue
        text(img,s,(W-tw(s,k))/2,y+i*(9*k)-(1-u)*14,k,col)

# ---------------------------------------------------------------- extra effects
def swell(world,cx,top,width,depth,height):
    """raise a soft mound in a world image: centre cx, affected region starts at y=top"""
    h,w=world.shape[:2]
    gx,gy=np.meshgrid(np.arange(w,dtype=np.float32),np.arange(h,dtype=np.float32))
    prof=np.exp(-((gx-cx)/width)**2)*np.clip(1-(gy-top)/depth,0,1)*np.clip((gy-(top-240))/220.0,0,1)
    return cv2.remap(world,gx,gy+(prof*height).astype(np.float32),cv2.INTER_NEAREST,borderMode=cv2.BORDER_REPLICATE)

def rewind_fx(img,lt):
    g=img.astype(np.float32); lum=g.mean(2,keepdims=True)
    img=(g*.45+lum*.55*np.array([.85,.95,1.25])).clip(0,255).astype(np.uint8)
    for i in range(14):
        y=int((i*97+lt*900)%H); hh=3+i%9; img[y:y+hh]=np.roll(img[y:y+hh],int(math.sin(i*7+lt*60)*26),1)
    img[::3]=(img[::3]*0.72).astype(np.uint8)
    return img

_yy,_xx=np.mgrid[0:H,0:W]
_VIG=(1-0.34*np.clip((np.hypot((_xx-W/2)/(W*.75),(_yy-H/2)/(H*.68))-.5)*1.5,0,1))[...,None].astype(np.float32)
def iris(prev,new,u):
    """blocky circular wipe, u 0..1"""
    bx,by=(_xx//8)*8+4,(_yy//8)*8+4; d=np.hypot(bx-W/2,by-H/2)
    m=d<u*u*400+10; out=prev.copy(); out[m]=new[m]; out[(d<u*u*400+24)&~m]=(255,214,120)
    return out

# ---------------------------------------------------------------- fast-pace tools
def speed_lines(img,k,seed,col=(255,250,230),inner=130,n=54):
    r=np.random.default_rng(seed)
    cx,cy=W/2,H/2
    for i in range(n):
        q=r.uniform(0,TAU); w=r.uniform(.008,.03); r0=inner*r.uniform(.8,1.6)
        pts=[(cx+math.cos(q)*r0,cy+math.sin(q)*r0),(cx+math.cos(q-w)*520,cy+math.sin(q-w)*520),(cx+math.cos(q+w)*520,cy+math.sin(q+w)*520)]
        lay=img.copy(); cv2.fillPoly(lay,[P(pts)],col); cv2.addWeighted(lay,k,img,1-k,0,dst=img)
def impact(img,lt,seed=1):
    """comic impact frame: 3 frames of ink burst, then fading speed lines"""
    if 0<=lt<0.1:
        g=img.mean(2); out=np.where(g[...,None]>105,np.array([255,246,214]),np.array([24,10,36])).astype(np.uint8)
        speed_lines(out,1.0,seed+int(lt*30),(10,4,18),100,70)
        return out
    if 0.1<=lt<0.45: speed_lines(img,.75*(1-(lt-.1)/.35),seed+int(lt*30))
    return img
def whip(img,u):
    """horizontal smear for fast pans, u 0..1 strength"""
    k=int(u*70)
    return cv2.blur(img,(k,1)) if k>2 else img
def shots(lt,lst):
    """fast editing: lst=[(beats,cx0,cy0,z0,cx1,cy1,z1,roll)] -> (cx,cy,z,roll,index,local)"""
    s=0.0
    for i,(b,x0,y0,z0,x1,y1,z1,rl) in enumerate(lst):
        d=b*BEAT
        if lt<s+d or i==len(lst)-1:
            u=clamp((lt-s)/d); e=1-(1-u)**2.2
            return lerp(x0,x1,e),lerp(y0,y1,e),lerp(z0,z1,e),rl*(1-u*.5),i,lt-s
        s+=d
def cam(w,lt,t,lst,shake=0.0,punch_amt=.035):
    cx,cy,z,rl,i,l=shots(lt,lst)
    sh=shake*math.sin(t*83)
    img,S=camera(w,cx+sh,cy+shake*math.cos(t*71),z*punch(t,punch_amt),rl)
    if l<.07 and i>0: img=np.clip(img.astype(np.int16)+int((1-l/.07)*70),0,255).astype(np.uint8)
    return img,S,i,l

# ---------------------------------------------------------------- sound
def tm(d): return np.arange(int(d*SR))/SR
def hz(m): return 440*2**((m-69)/12)
def filt(x,lo=None,hi=None):
    if lo and hi: b,a=butter(2,[lo/(SR/2),hi/(SR/2)],'band')
    elif lo: b,a=butter(2,lo/(SR/2),'high')
    else: b,a=butter(2,hi/(SR/2),'low')
    return lfilter(b,a,x)
_r=np.random.default_rng(3)
def saw(f,x): return 2*((f*x)%1)-1
def kick():
    x=tm(.32); f=45+110*np.exp(-x*32); return np.sin(TAU*np.cumsum(f)/SR)*np.exp(-x*10)
def clap():
    x=tm(.22); n=filt(_r.standard_normal(len(x)),900,5000)
    return n*(np.exp(-x*24)+.6*np.exp(-np.abs(x-.02)*160))
def hat(d=.05): x=tm(d); return filt(_r.standard_normal(len(x)),7000)*np.exp(-x*70)
def pluck(m,d=.24):
    x=tm(d); f=hz(m); s=np.sign(np.sin(TAU*f*x))*.4+saw(f*1.005,x)*.6
    return filt(s,hi=3600)*np.exp(-x*13)*np.minimum(1,x*400)
def bass(m,d):
    x=tm(d); f=hz(m); s=np.sin(TAU*f*x)+.45*filt(saw(f,x),hi=520)
    return np.tanh(s*1.5)*np.minimum(1,x*300)*np.minimum(1,(d-x)*60)
def pad(ms,d):
    x=tm(d); s=sum(saw(hz(m)*det,x) for m in ms for det in (.996,1.004))
    return filt(s,hi=1500)*np.minimum(1,x*3)*np.minimum(1,(d-x)*5)/6
def whoosh(d,up=True):
    x=tm(d); n=_r.standard_normal(len(x)); u=x/d
    m=u if up else 1-u
    return (filt(n,200,1400)*(1-m)+filt(n,1500,7000)*m)*np.sin(np.pi*u)**2
def blip(f0,f1,d=.12):
    x=tm(d); f=f0+(f1-f0)*x/d; return np.sin(TAU*np.cumsum(f)/SR)*np.sin(np.pi*x/d)
def rasp(d=.11,lo=1600,hi=6500,rate=70):
    """scrape / scratch / grind texture"""
    x=tm(d); return filt(_r.standard_normal(len(x)),lo,hi)*np.sin(np.pi*x/d)**.6*(.6+.4*np.sign(np.sin(TAU*rate*x)))
def motor(d,f0,env=lambda u:np.sin(np.pi*u)):
    """buzz / whine / engine / wing tone"""
    x=tm(d); f=f0*(1+.035*np.sin(TAU*6.5*x)+.05*np.sin(TAU*1.7*x)); ph=np.cumsum(f)/SR
    return filt((2*(ph%1)-1)*.6+np.sin(TAU*ph*2)*.4,350,4200)*env(x/d)

class Mixer:
    def __init__(self):
        self.N=int(NF/FPS*SR); self.mus=np.zeros((self.N,2)); self.fx=np.zeros((self.N,2))
    def add(self,buf,t0,sig,g=1.0,pan=0.0):
        """wraps past the end so the audio loops seamlessly"""
        idx=(int(t0*SR)%self.N+np.arange(len(sig)))%self.N
        np.add.at(buf[:,0],idx,sig*g*(1-max(0,pan))); np.add.at(buf[:,1],idx,sig*g*(1+min(0,pan)))
    def sfx(self,t0,sig,g=.4,pan=0.0): self.add(self.fx,t0,sig,g,pan)
    def song(self,chords,hookline,drop_bar=4,quiet_bars=()):
        """chords: 4 items (bass_midi,[three midi notes]); hookline: 32 eighth notes (midi or None)"""
        for bar in range(BARS):
            t0=T(bar); root,ch=chords[bar%4]; quiet=bar in quiet_bars; drop=bar>=drop_bar
            self.add(self.mus,t0,pad(ch,BAR),.16)
            for b in range(4):
                tb=t0+b*BEAT
                if not quiet or b==0: self.add(self.mus,tb,kick(),.85)
                if b in (1,3) and bar>=2 and not quiet: self.add(self.mus,tb,clap(),.30)
                n=4 if drop else 2
                for e in range(n): self.add(self.mus,tb+e*BEAT/n,hat(),.10 if e%2 else .17,pan=.35 if e%2 else -.3)
            for e,off in enumerate([0,0,12,0,0,12,0,7]):
                if e%2 or bar>=2: self.add(self.mus,t0+e*BEAT/2,bass(root+off,BEAT*.42),.30)
            arp=[ch[0],ch[1],ch[2],ch[0]+12,ch[2],ch[1],ch[0]+12,ch[1]+12]
            for e in range(16): self.add(self.mus,t0+e*BEAT/4,pluck(arp[e%8]+12,.18),.085 if e%4 else .12,pan=math.sin(e*.8)*.5)
            if drop and not quiet:
                for e in range(8):
                    n=hookline[(bar%4)*8+e]
                    if n:
                        s=pluck(n,.34); self.add(self.mus,t0+e*BEAT/2,s,.17); self.add(self.mus,t0+e*BEAT/2+BEAT*.75,s,.05,pan=.6)
    def write(self,path):
        duck=1-.38*np.exp(-((np.arange(self.N)/SR)%BEAT)*11)
        mix=self.mus*duck[:,None]*.9+self.fx*.8
        mix=np.tanh(mix*.95); mix*=0.86/np.abs(mix).max()
        wavfile.write(path,SR,(mix*32767).astype(np.int16))

# ---------------------------------------------------------------- render
def big(img): return np.repeat(np.repeat(img,UP,0),UP,1)

def run(scenes,soundtrack,name='reel',transitions=None):
    """scenes: [(bar_start,bar_end,fn(t,lt)->360x640 uint8 RGB)], soundtrack: fn(Mixer)->None
    transitions: {scene_index:'iris'|'flash'}
    CLI: (no args)=full render | frames 0.5,4,9 = contact sheet sheet.png | part A B | join | audio"""
    transitions=transitions or {}
    def frame(i):
        t=i/FPS
        for k,(a,b,f) in enumerate(scenes):
            if t<T(b) or k==len(scenes)-1: break
        lt=t-T(a); img=f(t,lt); tr=transitions.get(k)
        if tr=='iris' and lt<0.2: img=iris(scenes[k-1][2](t,T(a)-T(scenes[k-1][0])-1/FPS),img,lt/0.2)
        if tr=='flash' and lt<0.14: img=np.clip(img+(1-lt/0.14)*150,0,255).astype(np.uint8)
        img=(img*_VIG).astype(np.uint8)
        img[H-5:H-2,:int(W*(t/DUR))]=(255,196,70)
        return img
    def render(a,b,out):
        p=subprocess.Popen(['ffmpeg','-v','error','-y','-f','rawvideo','-pix_fmt','rgb24','-s',f'{W*UP}x{H*UP}','-r',str(FPS),'-i','-',
            '-c:v','libx264','-preset','veryfast','-crf','19','-maxrate','11M','-bufsize','22M','-pix_fmt','yuv420p',out],stdin=subprocess.PIPE)
        for i in range(a,b): p.stdin.write(big(frame(i)).tobytes())
        p.stdin.close(); p.wait()
    def audio():
        m=Mixer(); soundtrack(m); m.write('music.wav')
    def mux(video):
        subprocess.run(['ffmpeg','-v','error','-y','-i',video,'-i','music.wav','-c:v','copy','-c:a','aac','-b:a','192k','-shortest','-movflags','+faststart',name+'.mp4'],check=True)
    mode=sys.argv[1] if len(sys.argv)>1 else 'all'
    if mode=='frames':
        ims=[frame(min(NF-1,int(float(s)*FPS))) for s in sys.argv[2].split(',')]
        while len(ims)%4: ims.append(np.zeros_like(ims[0]))
        cv2.imwrite('sheet.png',np.vstack([np.hstack(ims[j:j+4]) for j in range(0,len(ims),4)])[...,::-1])
    elif mode=='part': render(int(sys.argv[2]),int(sys.argv[3]),f'part_{int(sys.argv[2]):05d}.mp4')
    elif mode=='join':
        import glob
        open('parts.txt','w').write(''.join(f"file '{p}'\n" for p in sorted(glob.glob('part_*.mp4'))))
        subprocess.run(['ffmpeg','-v','error','-y','-f','concat','-safe','0','-i','parts.txt','-c','copy','video.mp4'],check=True)
        audio(); mux('video.mp4')
    elif mode=='audio': audio()
    else: audio(); render(0,NF,'video.mp4'); mux('video.mp4')
#=ENGINE_END=
~~~
