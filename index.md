<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#0b1020">
  <meta name="description" content="A beginner's first notes on learning Git, making mistakes, and getting comfortable with the command line.">
  <title>My First Git Commit — pingcli</title>
  <style>
    :root {
      --bg: #0b1020;
      --panel: #111a2e;
      --panel-soft: #151f35;
      --text: #e8edf7;
      --muted: #9aa8bf;
      --line: rgba(160,180,215,.16);
      --green: #a3e635;
      --cyan: #67e8f9;
      --orange: #fdba74;
      --mono: "SFMono-Regular", Consolas, "Liberation Mono", monospace;
      --sans: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0; background:
        radial-gradient(ellipse at 80% 0%, rgba(103,232,249,.08), transparent 34rem),
        radial-gradient(ellipse at 0% 20%, rgba(163,230,53,.06), transparent 28rem),
        var(--bg);
      color: var(--text); font-family: var(--sans); line-height: 1.7;
    }
    a { color: inherit; text-decoration: none; }
    .wrap { width: min(1080px, calc(100% - 40px)); margin: auto; }
    header { border-bottom: 1px solid var(--line); }
    .nav { min-height: 76px; display: flex; align-items: center; justify-content: space-between; gap: 20px; }
    .brand { display: flex; align-items: center; gap: 11px; font-family: var(--mono); font-weight: 700; letter-spacing: -.04em; }
    .brand-mark { width: 34px; height: 34px; display: grid; place-items: center; border: 1px solid rgba(163,230,53,.45); border-radius: 10px; color: var(--green); background: rgba(163,230,53,.08); }
    .brand-name { font-size: 17px; }
    .brand-name span { color: var(--green); }
    .nav-note { color: var(--muted); font: 12px var(--mono); }
    .hero { padding: 78px 0 48px; max-width: 790px; }
    .eyebrow { color: var(--green); text-transform: uppercase; letter-spacing: .15em; font: 700 11px var(--mono); }
    h1 { font-size: clamp(2.5rem, 7vw, 4.8rem); line-height: 1.04; letter-spacing: -.065em; margin: 19px 0 20px; }
    h1 .accent { color: var(--green); }
    .dek { color: #b5c1d4; font-size: clamp(1.05rem, 2vw, 1.2rem); max-width: 650px; margin: 0; }
    .meta { display: flex; flex-wrap: wrap; align-items: center; gap: 13px; margin-top: 28px; color: var(--muted); font: 12px var(--mono); }
    .dot { width: 4px; height: 4px; background: var(--green); border-radius: 50%; }
    .terminal { margin: 12px 0 58px; border: 1px solid var(--line); border-radius: 14px; overflow: hidden; background: rgba(9,14,27,.8); box-shadow: 0 24px 70px rgba(0,0,0,.25); }
    .term-bar { height: 42px; display: flex; align-items: center; gap: 7px; padding: 0 15px; border-bottom: 1px solid var(--line); color: var(--muted); font: 11px var(--mono); }
    .traffic { width: 8px; height: 8px; border-radius: 50%; background: #fb7185; }
    .traffic:nth-child(2) { background: #fbbf24; } .traffic:nth-child(3) { background: #86efac; }
    .term-title { margin-left: 7px; }
    .term-body { padding: 22px 24px 25px; font: 13px/2 var(--mono); overflow-x: auto; }
    .prompt { color: var(--green); } .command { color: var(--cyan); } .output { color: #9aa8bf; }
    .layout { display: grid; grid-template-columns: minmax(0, 1fr) 245px; gap: 64px; align-items: start; padding-bottom: 90px; }
    article { min-width: 0; }
    article h2 { font-size: 1.55rem; letter-spacing: -.035em; margin: 43px 0 13px; line-height: 1.25; }
    article h2:first-child { margin-top: 0; }
    article p { color: #bdc8d9; margin: 0 0 18px; }
    article strong { color: var(--text); }
    .callout { border-left: 2px solid var(--green); background: rgba(163,230,53,.055); padding: 15px 18px; margin: 26px 0; border-radius: 0 9px 9px 0; color: #cbd5e1; }
    .callout strong { color: var(--green); }
    .code { background: #080d19; border: 1px solid var(--line); border-radius: 10px; margin: 20px 0 24px; overflow: hidden; }
    .code-head { padding: 9px 14px; color: var(--muted); border-bottom: 1px solid var(--line); font: 11px var(--mono); display: flex; justify-content: space-between; }
    pre { margin: 0; padding: 17px; overflow-x: auto; color: #d7e1f1; font: 12px/1.9 var(--mono); }
    .comment { color: #72839e; } .kw { color: var(--orange); } .str { color: var(--green); }
    .side { position: sticky; top: 28px; }
    .side-card { border: 1px solid var(--line); background: rgba(17,26,46,.7); border-radius: 12px; padding: 18px; margin-bottom: 14px; }
    .side-title { font: 700 11px var(--mono); color: var(--muted); text-transform: uppercase; letter-spacing: .12em; margin-bottom: 12px; }
    .toc a { display: block; padding: 6px 0; color: #b5c1d4; font-size: 13px; }
    .toc a:hover { color: var(--green); }
    .profile { display: flex; align-items: center; gap: 12px; }
    .avatar { width: 39px; height: 39px; display: grid; place-items: center; border-radius: 12px; background: rgba(103,232,249,.1); color: var(--cyan); font: 700 15px var(--mono); }
    .profile b { display: block; font: 700 13px var(--mono); }
    .profile small { display: block; color: var(--muted); font-size: 11px; margin-top: 2px; }
    .tag { display: inline-block; margin: 4px 4px 0 0; padding: 4px 8px; border: 1px solid var(--line); border-radius: 20px; color: #aebbd0; font: 10px var(--mono); }
    .end-note { margin-top: 44px; padding: 22px; border: 1px solid rgba(103,232,249,.2); background: rgba(103,232,249,.045); border-radius: 12px; }
    .end-note h3 { margin: 0 0 7px; font: 700 13px var(--mono); color: var(--cyan); }
    .end-note p { margin: 0; font-size: 14px; }
    footer { border-top: 1px solid var(--line); padding: 26px 0; color: var(--muted); font: 11px var(--mono); }
    .foot { display: flex; justify-content: space-between; gap: 15px; flex-wrap: wrap; }
    @media (max-width: 760px) {
      .hero { padding-top: 58px; }
      .layout { grid-template-columns: 1fr; gap: 35px; }
      .side { position: static; grid-row: 1; }
      .side .toc { display: grid; grid-template-columns: 1fr 1fr; column-gap: 12px; }
      .side-card.profile-card { display: none; }
      .terminal { margin-bottom: 42px; }
    }
    @media (max-width: 440px) {
      .wrap { width: min(100% - 28px, 1080px); }
      .nav-note { display: none; }
      .term-body { padding: 17px; font-size: 11px; }
      .side .toc { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap nav">
      <a class="brand" href="#" aria-label="pingcli home">
        <span class="brand-mark">&gt;_</span>
        <span class="brand-name">ping<span>cli</span></span>
      </a>
      <span class="nav-note">notes from a beginner's terminal</span>
    </div>
  </header>

  <main class="wrap">
    <section class="hero">
      <div class="eyebrow">Learning in public · #001</div>
      <h1>Okay, so… I made my first <span class="accent">Git commit.</span></h1>
      <p class="dek">I'm a code noob, Git is new to me, and the terminal still looks a little intimidating. Here's what finally started to make sense.</p>
      <div class="meta">
        <span>BY PINGCLI</span><span class="dot"></span><span>5 MIN READ</span><span class="dot"></span><span>GIT / BEGINNER NOTES</span>
      </div>
    </section>

    <section class="terminal" aria-label="Terminal example">
      <div class="term-bar"><span class="traffic"></span><span class="traffic"></span><span class="traffic"></span><span class="term-title">pingcli — ~/my-first-project</span></div>
      <div class="term-body">
        <div><span class="prompt">pingcli@machine</span>:<span class="command">~/my-first-project</span>$ git status</div>
        <div class="output">On branch main</div>
        <div class="output">nothing to commit, working tree clean</div>
        <div><span class="prompt">pingcli@machine</span>:<span class="command">~/my-first-project</span>$ <span class="command">_</span></div>
      </div>
    </section>

    <div class="layout">
      <article>
        <h2 id="why-git">First things first: what is Git?</h2>
        <p>Before today, I thought Git was just something developers used because every tutorial told them to. Turns out, it's a pretty useful safety net.</p>
        <p><strong>Git keeps a history of changes in a project.</strong> Think of it like save points in a game. You can record a working version, try something risky, and go back if you break everything. Which, as a beginner, is a very real possibility.</p>

        <div class="callout"><strong>My current understanding:</strong> Git tracks changes on my computer. GitHub is a website where I can store and share Git repositories. They work together, but they aren't the same thing.</div>

        <h2 id="first-steps">The tiny workflow I learned</h2>
        <p>I started with a folder, opened a terminal inside it, and ran these commands one at a time.</p>
        <div class="code">
          <div class="code-head"><span>TERMINAL</span><span>first setup</span></div>
          <pre><span class="comment"># Start tracking this folder</span>
git init

<span class="comment"># See what Git notices</span>
git status

<span class="comment"># Choose a file to include</span>
git add index.html

<span class="comment"># Save a snapshot with a message</span>
git commit -m <span class="str">"My first commit"</span></pre>
        </div>
        <p>That's the basic loop: make a change, check what's changed, stage the file, then commit it. I don't need to memorise every Git command on day one. I just need to understand what each step is doing.</p>

        <h2 id="three-words">Three words that confused me</h2>
        <p><strong>Working directory</strong> is the project folder where I'm editing files. <strong>Staging</strong> is selecting the changes I want in the next save point. A <strong>commit</strong> is that save point, with a message explaining what I did.</p>
        <p>One thing that helped: <code>git status</code> is my best friend. When I'm unsure what's happening, I can run it. It tells me which branch I'm on and whether files are modified, staged, or untracked.</p>

        <h2 id="mistakes">Things I got wrong (already)</h2>
        <p>I initially expected <code>git add .</code> to save my work. It doesn't. It only stages changes; I still need to commit them.</p>
        <p>I also learned not to write commit messages like <code>"stuff"</code> or <code>"update"</code>. A message such as <code>"Add homepage layout"</code> will make much more sense when I look back later.</p>
        <div class="code">
          <div class="code-head"><span>QUICK REMINDER</span><span>the difference</span></div>
          <pre>git add .                   <span class="comment"># stage changes</span>
git commit -m "message"    <span class="comment"># record staged changes</span>
git log --oneline           <span class="comment"># view commit history</span></pre>
        </div>

        <h2 id="next">What's next?</h2>
        <p>Next, I want to learn how to connect a local repository to GitHub, push my code online, and understand branches without getting lost in a maze of commands.</p>
        <p>For now, one small commit is progress. I'm going to keep learning by building tiny things, breaking them, and figuring out how to fix them.</p>

        <div class="end-note">
          <h3>小 // NOTE TO FUTURE ME</h3>
          <p>You don't have to understand the whole tool to start using it. Learn one command, use it, and keep going. — pingcli</p>
        </div>
      </article>

      <aside class="side">
        <div class="side-card">
          <div class="side-title">In this post</div>
          <nav class="toc">
            <a href="#why-git">01 / Why Git?</a>
            <a href="#first-steps">02 / First steps</a>
            <a href="#three-words">03 / The vocabulary</a>
            <a href="#mistakes">04 / My mistakes</a>
            <a href="#next">05 / What's next?</a>
          </nav>
        </div>
        <div class="side-card profile-card">
          <div class="side-title">The human behind the CLI</div>
          <div class="profile">
            <div class="avatar">p_</div>
            <div><b>pingcli</b><small>Beginner. Curious. Learning.</small></div>
          </div>
          <p style="color:var(--muted);font-size:12px;margin:14px 0 12px;">Documenting the journey from “what does this command do?” to building things that actually work.</p>
          <span class="tag">#CodeNoob</span><span class="tag">#GitBeginner</span><span class="tag">#LearningInPublic</span>
        </div>
      </aside>
    </div>
  </main>

  <footer>
    <div class="wrap foot">
      <span>© 2026 pingcli · built while learning</span>
      <span>LESS PANIC. MORE COMMITS. &lt;3</span>
    </div>
  </footer>
</body>
</html>
