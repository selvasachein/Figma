# Ex08 Event Registration Web Application
## Date:19/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Hacker’s Crimathon · Saveetha Engineering College</title>
  <style>
    * { box-sizing: border-box; }
    :root {
      color-scheme: dark;
      --red: #ff5464;
      --white: #fff7f7;
      --muted: #d9c5ca;
    }
    body {
      margin: 0;
      padding: 24px 12px;
      background: #100b0d;
      color: var(--white);
      font-family: Inter, Arial, sans-serif;
    }
    main {
      display: grid;
      gap: 24px;
      width: min(100%, 1100px);
      margin: auto;
    }
    h1, h2, h3, p, ol { margin: 0; }

    .slide {
      position: relative;
      overflow: hidden;
      aspect-ratio: 2835 / 2402;
      container-type: inline-size;
      background: #0b0709;
      break-inside: avoid;
    }
    .logo { display: block; height: auto; }

    /* Slide 1: Event announcement */
    .cover {
      background: #120609 url("images (2).jpg") center / cover no-repeat;
      text-align: center;
      font-weight: 900;
      font-style: italic;
    }
    .cover > * { position: absolute; }
    .cover .logo { left: 5.6%; top: 6.5%; width: 88.8%; }
    .cover h1 {
      inset: 35% 9% auto;
      color: #ff888f;
      font-size: 4.8cqw;
      line-height: 1.08;
      text-shadow: 0 .25cqw 1cqw #000;
    }
    .cover .portrait {
      left: 28.6%;
      top: 50.5%;
      width: 40.3%;
      height: 26%;
      object-fit: cover;
    }
    .event-name, .event-date {
      top: 55%;
      font-size: 3.4cqw;
      line-height: 1.12;
      text-shadow: 0 .2cqw .9cqw #000;
    }
    .event-name { left: 2.5%; }
    .event-date { right: 4%; }
    .chant, .callout {
      bottom: 4%;
      font-size: 4.4cqw;
      line-height: 1.05;
      text-shadow: 0 .2cqw .9cqw #000;
    }
    .chant { left: 5.2%; text-align: left; }
    .callout { right: 3.5%; }

    /* Slides 2 and 3: Shared registration layout */
    .registration {
      background:
        linear-gradient(180deg, #0b0709e6, transparent 40%,
          transparent 70%, #0b0709f2),
        linear-gradient(90deg, #0b0709 8%, #0b0709ec 31%,
          #0b0709c9 48%, #0b070933 68%, #0b07091a),
        url("images (2).jpg") 11cqw center / auto 100% no-repeat,
        #0b0709;
    }
    .brand {
      position: absolute;
      top: 6%;
      left: 5.6%;
      width: 72.6%;
      padding: .7cqw 1.2cqw;
      border-radius: .8cqw;
      background: #fff;
    }
    .brand .logo { width: 100%; }
    .guide { position: absolute; top: 36%; left: 5.6%; width: 59%; }
    .phase {
      display: flex;
      align-items: center;
      gap: .9cqw;
      color: var(--red);
      font-size: 1.52cqw;
      font-weight: 700;
      letter-spacing: .14cqw;
    }
    .phase::before {
      content: "";
      width: 2.9cqw;
      height: .28cqw;
      background: currentColor;
    }
    .guide h2 {
      margin: .85cqw 0 2.35cqw;
      font-size: 6.35cqw;
      line-height: .97;
      letter-spacing: -.2cqw;
      font-style: italic;
      font-weight: 900;
    }
    .guide h2 span { display: block; color: var(--red); }
    .steps { display: grid; gap: .85cqw; padding: 0; list-style: none; }
    .step {
      display: grid;
      grid-template-columns: 4.5cqw 1fr;
      align-items: start;
      gap: 1.2cqw;
      padding: 1.2cqw 1.4cqw;
      background: #190f13f5;
      border: max(1px, .07cqw) solid #6d2c37;
      border-radius: .85cqw;
    }
    .step-number {
      display: grid;
      place-items: center;
      height: 3.74cqw;
      border-radius: .42cqw;
      background: #401721;
      color: var(--red);
      font-size: 1.84cqw;
      font-weight: 700;
    }
    .step h3 { font-size: 2.33cqw; line-height: 1.14; }
    .step p {
      margin-top: .28cqw;
      color: var(--muted);
      font-size: 1.83cqw;
      line-height: 1.2;
    }
    .footer {
      position: absolute;
      inset: auto 5.6% 5.25%;
      display: flex;
      justify-content: space-between;
      gap: 1cqw;
      padding-top: 1.3cqw;
      border-top: 1px solid #86515a;
      font-size: 1.59cqw;
      font-weight: 700;
      letter-spacing: .14cqw;
    }

    @media print {
      body { padding: 0; }
      main { width: 100%; gap: 0; }
      .slide {
        print-color-adjust: exact;
        -webkit-print-color-adjust: exact;
      }
      .slide:not(:last-child) { break-after: page; }
    }
  </style>
</head>
<body>
  <main>
    <!-- Slide 1 -->
    <section class="slide cover" aria-labelledby="cover-title">
      <img class="logo" src="logo.png" alt="Saveetha Engineering College">
      <h1 id="cover-title">SAVEETHA ENGINEERING<br>COLLEGE PRESENTS</h1>
      <img class="portrait" src="hacker.png" alt="Hooded figure wearing a glowing mask">
      <p class="event-name">HACKER’S<br>CRIMATHON</p>
      <p class="event-date">ON:<br><time datetime="2027-03-29">29-03-2027</time></p>
      <p class="chant" aria-hidden="true">HACK HACK<br>HACK<br>HACK...........</p>
      <p class="callout">REGISTER<br>IF YOU READY</p>
    </section>

    <!-- Slide 2 -->
    <section class="slide registration" aria-labelledby="prep-title">
      <div class="brand">
        <img class="logo" src="logo.png" alt="Saveetha Engineering College">
      </div>
      <div class="guide">
        <p class="phase">PART 01 / BEFORE YOU REGISTER</p>
        <h2 id="prep-title">GET READY <span>TO REGISTER</span></h2>
        <ol class="steps">
          <li class="step">
            <span class="step-number" aria-hidden="true">01</span>
            <div>
              <h3>Gather your details</h3>
              <p>Have your name, college, and contact details ready.</p>
            </div>
          </li>
          <li class="step">
            <span class="step-number" aria-hidden="true">02</span>
            <div>
              <h3>Check the entry rules</h3>
              <p>Check whether you can enter solo or need a team.</p>
            </div>
          </li>
        </ol>
      </div>
      <footer class="footer">
        <span>HACKER’S CRIMATHON</span>
        <span><time datetime="2027-03-29">29-03-2027</time> / 02</span>
      </footer>
    </section>

    <!-- Slide 3 -->
    <section class="slide registration" aria-labelledby="submit-title">
      <div class="brand">
        <img class="logo" src="logo.png" alt="Saveetha Engineering College">
      </div>
      <div class="guide">
        <p class="phase">PART 02 / COMPLETE REGISTRATION</p>
        <h2 id="submit-title">SUBMIT YOUR <span>REGISTRATION</span></h2>
        <ol class="steps" start="3">
          <li class="step">
            <span class="step-number" aria-hidden="true">03</span>
            <div>
              <h3>Open the official form</h3>
              <p>Use the registration link shared by the event organizers.</p>
            </div>
          </li>
          <li class="step">
            <span class="step-number" aria-hidden="true">04</span>
            <div>
              <h3>Review and submit</h3>
              <p>Check your details, submit, and save any confirmation.</p>
            </div>
          </li>
        </ol>
      </div>
      <footer class="footer">
        <span>HACKER’S CRIMATHON</span>
        <span><time datetime="2027-03-29">29-03-2027</time> / 03</span>
      </footer>
    </section>
  </main>
</body>
</html>

```

## OUTPUT:
<img width="1044" height="444" alt="Screenshot 2026-12-20 130637" src="https://github.com/user-attachments/assets/47056d3e-96ce-47db-b8a6-6fb0d7fb48a3" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
