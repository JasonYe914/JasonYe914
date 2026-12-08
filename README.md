<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hello-dark.svg" />
  <img src="assets/hello-light.svg" width="100%" alt="Hi, I'm Jason." />
</picture>

<p align="center">
  A Mechanical Engineering student at Queen's who ended up writing more code than CAD.<br />
  I like building things people actually use, and teaching computers to do things on their own.
</p>

<p align="center">
  <b><a href="https://jasonye.vercel.app">Portfolio ↗</a></b>
  &nbsp;·&nbsp;
  <b><a href="https://www.linkedin.com/in/jasonyequeens/">LinkedIn ↗</a></b>
  &nbsp;·&nbsp;
  <b><a href="mailto:jason.ye914@gmail.com">Email ↗</a></b>
</p>

<p align="center"><sub>● &nbsp;Right now: interning at GoFleet and ZenduIT in Mississauga, ON.</sub></p>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/featured-dark.svg" />
  <img src="assets/featured-light.svg" height="30" alt="Featured" />
</picture>

## [Flappy Bird, played by birds that teach themselves](https://github.com/JasonYe914/FlappyBirdGame)

<p align="center">
  <a href="https://github.com/JasonYe914/FlappyBirdGame">
    <img src="assets/flappy-bird.gif" width="100%" alt="Generation 1 of the simulation: fifty birds start at the first pipe, most crash within seconds, and the last one left keeps clearing pipes while its neural network lights up in the top-left corner" />
  </a>
  <br />
  <sub>Generation 1, recorded live. Fifty birds start out flapping at random and most crash in seconds. The one left standing keeps clearing pipes. Top left is its brain, deciding in real time.</sub>
</p>

Nobody tells these birds how to play. Each one has a small neural network for a brain, and it has to work out when to flap by trial and error. I wrote everything from scratch in plain Java: the game, the network, and the maths that trains it, including backpropagation. There are no libraries.

The birds learn two different ways, and both use the same game and the same network:

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🧬&nbsp; Evolution</h4>
      Fifty birds fly the same course. The two that get furthest fly again unchanged, and the rest of the next generation are slightly mutated copies of the top ten. No bird is ever told what it did wrong. The better ones just get to have children.
    </td>
    <td width="50%" valign="top">
      <h4>🎯&nbsp; Reinforcement learning</h4>
      One bird plays thousands of times and learns from every single decision. It is rewarded for staying alive and passing pipes, and punished for crashing. Over time it learns how much each move is worth (a Double DQN). It trains in about 10 seconds.
    </td>
  </tr>
</table>

**How a bird decides**

1. **It sees** three numbers: how far it is above or below the next gap, how far away the next pipe is, and how fast it is falling.
2. **It thinks:** those numbers pass through one layer of hidden neurons.
3. **It acts:** two scores come out, one for *flap* and one for *wait*. It does whichever is higher.

<table>
  <tr>
    <td align="center"><h3>50</h3><sub>birds per generation</sub></td>
    <td align="center"><h3>3</h3><sub>things each bird sees</sub></td>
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

Press <kbd>F</kbd> to run the game at 20x speed.

</details>

<p><a href="https://github.com/JasonYe914/FlappyBirdGame"><b>See the code →</b></a></p>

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
      <p>One dashboard for accounts at several banks. See your balances and transactions side by side, link new banks, and send money to other users. It runs on sandbox data, so no real money moves.</p>
      <p><code>Next.js</code> <code>TypeScript</code> <code>Appwrite</code> <code>Dwolla</code></p>
      <b><a href="https://banking-ruby-tau.vercel.app">Live demo ↗</a></b> &nbsp;·&nbsp; <b><a href="https://github.com/JasonYe914/banking">Code →</a></b>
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
      <p>Type in a big goal, like "become a software engineer", and get a roadmap of milestones. Each step stays locked until you finish the steps it depends on, and you prove you've done one by uploading a photo, file or link.</p>
      <p><code>React</code> <code>Flask</code> <code>Gemini API</code></p>
      <b><a href="https://github.com/JasonYe914/QHacks2026">Code →</a></b>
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
      <p>An AI interview coach. You answer practice questions on camera, it looks at your speech, eye contact and word choice, and then it talks you through the feedback out loud.</p>
      <p><code>React</code> <code>Flask</code> <code>Gemini API</code> <code>OpenCV</code> <code>ElevenLabs</code></p>
      <b><a href="https://github.com/Jayadeep-Sayani/uottahack8">Code →</a></b>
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
      <p>FIFA's team builder, for Valorant. Search a database of pro players by name, team, agent or stats, then pick five for your "perfect" team.</p>
      <p><code>React</code> <code>Spring Boot</code> <code>PostgreSQL</code></p>
      <b><a href="https://github.com/JasonYe914/ValorantTeamSelect">Code →</a></b>
    </td>
  </tr>
</table>

<br />

<a href="https://jasonye.vercel.app">
  <img src="assets/world.webp" width="100%" alt="My portfolio: my name in big blocks on an isometric floor, with a landmark for each place I've studied and worked, and a chicken to walk around as" />
</a>

<p align="center">
  <b>The rest is in <a href="https://jasonye.vercel.app">my portfolio</a></b>, an isometric world you walk around as a chicken.<br />
  <sub>Every internship, team and project gets its own landmark. <a href="https://github.com/JasonYe914/jasonye">Built with Next.js and a canvas →</a></sub>
</p>
