<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hello-dark.svg" />
  <img src="assets/hello-light.svg" width="100%" alt="Hi, I'm Jason." />
</picture>

<p align="center">
  Third-year engineering student at Queen's University. I grew up doing math contests, then found out<br />
  I liked solving problems with code even more. Lately I've been getting into machine learning.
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

<p align="center">
  <a href="https://github.com/JasonYe914/FlappyBirdGame">
    <img src="assets/flappy-bird.gif" width="100%" alt="Generation 1 of the Flappy Bird simulation: fifty birds start at the first pipe, most crash, and the last one keeps going while its neural network is drawn in the top-left corner" />
  </a>
  <br />
  <sub>Generation 1. All 50 birds start out flapping at random and most crash within a few seconds. The network in the top left belongs to the bird that's still alive.</sub>
</p>

A Flappy Bird clone where neural networks learn to play the game. I wrote all of it in plain Java with no libraries: the game, the network, and the training code, including backpropagation.

The birds can learn in two ways. Both use the same game and the same network.

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Evolution</h4>
      50 birds play each generation. The best two carry over unchanged, and the rest of the next generation are mutated copies of the top ten. None of them are told what they did wrong. The ones that do better just get copied more.
    </td>
    <td width="50%" valign="top">
      <h4>Reinforcement learning</h4>
      One bird plays thousands of rounds and learns from each decision. It gets rewarded for staying alive and passing pipes and penalized for crashing, and it learns how good each move is using a Double DQN. Training takes about 10 seconds.
    </td>
  </tr>
</table>

**How a bird decides**

1. **Input:** three numbers. Its height relative to the next gap, the distance to the next pipe, and its vertical speed.
2. **Hidden layer:** the inputs go through one layer of hidden neurons.
3. **Output:** two scores, one for *flap* and one for *wait*. The bird does whichever is higher.

<table>
  <tr>
    <td align="center"><h3>50</h3><sub>birds per generation</sub></td>
    <td align="center"><h3>3</h3><sub>inputs per bird</sub></td>
    <td align="center"><h3>~10 s</h3><sub>to train the RL bird</sub></td>
    <td align="center"><h3>0</h3><sub>libraries used</sub></td>
  </tr>
</table>

<details>
<summary><b>Run it yourself</b> (needs JDK 16 or newer)</summary>
<br />

```bash
cd FlappyBirdSimulation
javac -d out/production/FlappyBirdSimulation src/*.java
cp images/*.png out/production/FlappyBirdSimulation/
java -cp out/production/FlappyBirdSimulation Main evolve   # or: train, then watch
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
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/bankview-dark.webp" />
          <img src="assets/bankview-light.webp" width="100%" alt="BankView's sign-in page beside its dashboard of balances and recent transactions" />
        </picture>
      </a>
      <h3>BankView</h3>
      <sub>Sep 2026 · Personal project</sub>
      <p>A dashboard that puts accounts from different banks in one place. You can see balances and transactions, link new banks, and transfer money to other users. It runs on sandbox data, so no real money is involved.</p>
      <p><code>Next.js</code> <code>TypeScript</code> <code>Appwrite</code> <code>Dwolla</code></p>
      <a href="https://banking-ruby-tau.vercel.app"><img src="https://img.shields.io/badge/Live_demo-4C7BD9?style=for-the-badge" alt="Live demo" /></a>
      <a href="https://github.com/JasonYe914/banking"><img src="https://img.shields.io/badge/Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/JasonYe914/QHacks2026">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/wayfinder-dark.webp" />
          <img src="assets/wayfinder-light.webp" width="100%" alt="The Wayfinder logo: a winding road leading up to an arrow" />
        </picture>
      </a>
      <h3>Wayfinder</h3>
      <sub>Feb 2026 · QHacks 2026</sub>
      <p>You enter a big goal, like becoming a software engineer, and it builds a roadmap of milestones. A step unlocks once the steps before it are done, and you finish a step by uploading a photo, file or link as proof.</p>
      <p><code>React</code> <code>Flask</code> <code>Gemini API</code></p>
      <a href="https://github.com/JasonYe914/QHacks2026"><img src="https://img.shields.io/badge/Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/Jayadeep-Sayani/uottahack8">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/getinto-dark.webp" />
          <img src="assets/getinto-light.webp" width="100%" alt="The Get-Into.Tech app icon: a white target on a violet square" />
        </picture>
      </a>
      <h3>Get-Into.Tech</h3>
      <sub>Jan 2026 · uOttaHack 8 · Team of four</sub>
      <p>Interview practice with AI feedback. You answer questions on camera, it analyzes your speech, eye contact and word choice, and then it gives you spoken feedback.</p>
      <p><code>React</code> <code>Flask</code> <code>Gemini API</code> <code>OpenCV</code> <code>ElevenLabs</code></p>
      <a href="https://github.com/Jayadeep-Sayani/uottahack8"><img src="https://img.shields.io/badge/Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/JasonYe914/ValorantTeamSelect">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/valorant-dark.webp" />
          <img src="assets/valorant-light.webp" width="100%" alt="The home page: VCT Champions 2025 in large gold lettering on black" />
        </picture>
      </a>
      <h3>Valorant Team Select</h3>
      <sub>Sep 2025 · Personal project</sub>
      <p>A team builder for Valorant pros, like the one in FIFA. You search players by name, team, agent or stats and pick five for your team.</p>
      <p><code>React</code> <code>Spring Boot</code> <code>PostgreSQL</code></p>
      <a href="https://github.com/JasonYe914/ValorantTeamSelect"><img src="https://img.shields.io/badge/Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>
    </td>
  </tr>
</table>

<br />

<a href="https://jasonye.vercel.app">
  <img src="assets/world.webp" width="100%" alt="My portfolio: my name in big blocks on an isometric floor, with a landmark for each place I've studied and worked, and a chicken to walk around as" />
</a>

<p align="center">
  My portfolio is an isometric world you walk around as a chicken, with a landmark for every place I've studied or worked.
</p>

<p align="center">
  <a href="https://jasonye.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/JasonYe914/jasonye"><img src="https://img.shields.io/badge/Code-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Code" /></a>
</p>

<br />

<p align="center">
  <sub>Tools I use</sub>
  <br />
  <img src="https://skillicons.dev/icons?i=py,ts,js,java,html,css,react,nextjs,nodejs,express,flask,spring,redux,git,github,docker,redis,supabase&perline=18" width="70%" alt="Python, TypeScript, JavaScript, Java, HTML, CSS, React, Next.js, Node.js, Express, Flask, Spring Boot, Redux Toolkit, Git, GitHub, Docker, Redis, Supabase" />
</p>
