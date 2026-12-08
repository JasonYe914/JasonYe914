<img src="assets/hello-light.svg" width="100%" alt="Hi, I'm Jason." />

<p align="center">
  Third-year engineering student at Queen's University.<br />
  I grew up doing math contests and now I'm getting into machine learning.
</p>

<p align="center">
  <a href="https://jasonye.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/jasonyequeens/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:jason.ye914@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/featured-dark.svg" />
  <img src="assets/featured-light.svg" height="30" alt="Featured" />
</picture>

<a href="https://github.com/JasonYe914/FlappyBirdGame">
  <img src="assets/flappy-bird.gif" width="100%" alt="Generation 1 of the Flappy Bird simulation: fifty birds start at the first pipe, most crash, and the last one keeps going while its neural network is drawn in the top-left corner" />
</a>

A Flappy Bird clone where the bird teaches itself to play. Everything is plain Java with no libraries, including the neural network and backpropagation.

The GIF shows the evolution mode: 50 birds play at once and the best ones get copied into the next generation. The main mode uses reinforcement learning, where one bird learns from its own mistakes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/headings/how-it-decides-dark.svg" />
  <img src="assets/headings/how-it-decides-light.svg" height="22" alt="How a bird decides" />
</picture>

Every 3 frames the bird looks at three numbers and runs them through a small network. It gets back two scores, one for flapping and one for waiting, and does whichever is higher.

<img src="assets/flappy-brain.webp" width="100%" alt="The bird measures its distance to the next pipe, its height relative to the gap, and its speed. These go into a network with 32 hidden neurons, which outputs a score for flap and a score for wait, and the higher score wins. Stats: 3 inputs, 32 neurons, about 10 seconds to train, 0 libraries." />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/headings/how-it-learns-dark.svg" />
  <img src="assets/headings/how-it-learns-light.svg" height="22" alt="How it learns" />
</picture>

Trial and error. Staying alive is worth +0.1 a frame, a pipe is worth +1 and crashing is -1. Each score is the network's guess of how much reward that move leads to, and after every move the guess gets nudged toward

$$Q(s, a) \leftarrow r + 0.99 \cdot Q(s', a')$$

which is the reward it just got plus the value of its best next move $a'$. It's a Double DQN: one network picks $a'$ and a slower-updating copy scores it, which keeps training steady.

<details>
<summary><b>Run it yourself</b> (needs JDK 16 or newer)</summary>
<br />

```bash
cd FlappyBirdSimulation
javac -d out/production/FlappyBirdSimulation src/*.java
cp images/*.png out/production/FlappyBirdSimulation/
java -cp out/production/FlappyBirdSimulation Main train   # then: watch, or evolve
```

Press <kbd>F</kbd> to speed the game up 20x.

</details>

<a href="https://github.com/JasonYe914/FlappyBirdGame"><img src="https://img.shields.io/badge/Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>

<br />
<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/more-dark.svg" />
  <img src="assets/more-light.svg" height="30" alt="More projects" />
</picture>

<br />
<br />

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://banking-ruby-tau.vercel.app">
        <img src="assets/projects/bankview.webp" width="100%" alt="BankView's sign-in page beside its dashboard of balances and recent transactions" />
      </a>
      <br />
      <br />
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/headings/bankview-dark.svg" />
        <img src="assets/headings/bankview-light.svg" height="18" alt="BankView" />
      </picture>
      <br />
      <sub>Sep 2026 · Personal project</sub>
      <p>A dashboard that puts accounts from different banks in one place. You can see balances and transactions, link new banks, and transfer money to other users. It runs on sandbox data, so no real money is involved.</p>
      <p>
        <img src="https://img.shields.io/badge/Next.js-4C7BD9?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
        <img src="https://img.shields.io/badge/TypeScript-4C7BD9?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
        <img src="https://img.shields.io/badge/Appwrite-4C7BD9?style=flat-square&logo=appwrite&logoColor=white" alt="Appwrite" />
        <img src="https://img.shields.io/badge/Dwolla-4C7BD9?style=flat-square" alt="Dwolla" />
      </p>
      <a href="https://banking-ruby-tau.vercel.app"><img src="https://img.shields.io/badge/Live_demo-4C7BD9?style=for-the-badge" alt="Live demo" /></a>
      <a href="https://github.com/JasonYe914/banking"><img src="https://img.shields.io/badge/Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/JasonYe914/QHacks2026">
        <img src="assets/projects/wayfinder.webp" width="100%" alt="The Wayfinder logo: a winding road leading up to an arrow" />
      </a>
      <br />
      <br />
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/headings/wayfinder-dark.svg" />
        <img src="assets/headings/wayfinder-light.svg" height="18" alt="Wayfinder" />
      </picture>
      <br />
      <sub>Feb 2026 · QHacks 2026</sub>
      <p>You enter a big goal, like becoming a software engineer, and it builds a roadmap of milestones. A step unlocks once the steps before it are done, and you finish a step by uploading a photo, file or link as proof.</p>
      <p>
        <img src="https://img.shields.io/badge/React-8B6CDB?style=flat-square&logo=react&logoColor=white" alt="React" />
        <img src="https://img.shields.io/badge/Flask-8B6CDB?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
        <img src="https://img.shields.io/badge/Gemini_API-8B6CDB?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API" />
      </p>
      <a href="https://github.com/JasonYe914/QHacks2026"><img src="https://img.shields.io/badge/Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Jayadeep-Sayani/uottahack8">
        <img src="assets/projects/getinto.webp" width="100%" alt="The Get-Into.Tech app icon: a white target on a violet square" />
      </a>
      <br />
      <br />
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/headings/getinto-dark.svg" />
        <img src="assets/headings/getinto-light.svg" height="18" alt="Get-Into.Tech" />
      </picture>
      <br />
      <sub>Jan 2026 · uOttaHack 8 · Team of four</sub>
      <p>Interview practice with AI feedback. You answer questions on camera, it analyzes your speech, eye contact and word choice, and then it gives you spoken feedback.</p>
      <p>
        <img src="https://img.shields.io/badge/React-D0624C?style=flat-square&logo=react&logoColor=white" alt="React" />
        <img src="https://img.shields.io/badge/Flask-D0624C?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
        <img src="https://img.shields.io/badge/Gemini_API-D0624C?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API" />
        <img src="https://img.shields.io/badge/OpenCV-D0624C?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV" />
        <img src="https://img.shields.io/badge/ElevenLabs-D0624C?style=flat-square" alt="ElevenLabs" />
      </p>
      <a href="https://github.com/Jayadeep-Sayani/uottahack8"><img src="https://img.shields.io/badge/Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/JasonYe914/ValorantTeamSelect">
        <img src="assets/projects/valorant.webp" width="100%" alt="The home page: VCT Champions 2025 in large gold lettering on black" />
      </a>
      <br />
      <br />
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/headings/valorant-dark.svg" />
        <img src="assets/headings/valorant-light.svg" height="18" alt="Valorant Team Select" />
      </picture>
      <br />
      <sub>Sep 2025 · Personal project</sub>
      <p>A team builder for Valorant pros, like the one in FIFA. You search players by name, team, agent or stats and pick five for your team.</p>
      <p>
        <img src="https://img.shields.io/badge/React-C98A22?style=flat-square&logo=react&logoColor=white" alt="React" />
        <img src="https://img.shields.io/badge/Spring_Boot-C98A22?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
        <img src="https://img.shields.io/badge/PostgreSQL-C98A22?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
      </p>
      <a href="https://github.com/JasonYe914/ValorantTeamSelect"><img src="https://img.shields.io/badge/Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>
    </td>
  </tr>
</table>

<br />

<a href="https://jasonye.vercel.app">
  <img src="assets/world.webp" width="100%" alt="My portfolio: my name in big blocks on an isometric floor, with a landmark for each place I've studied and worked, and a chicken to walk around as" />
</a>

<p align="center">
  <a href="https://jasonye.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/JasonYe914/jasonye"><img src="https://img.shields.io/badge/Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>
</p>

<br />

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,java,html,css,react,nextjs,nodejs,express,flask,spring,redux,git,github,docker,redis,supabase&perline=9" width="80%" alt="Python, TypeScript, JavaScript, Java, HTML, CSS, React, Next.js, Node.js, Express, Flask, Spring Boot, Redux Toolkit, Git, GitHub, Docker, Redis, Supabase" />
</p>
