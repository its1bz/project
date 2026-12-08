[index.html](https://github.com/user-attachments/files/36015830/index.html)
<!DOCTYPE html>
<html lang="en" data-theme="catppuccin-mocha">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TinyCode — learn to code, one line at a time</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Fira+Code:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600;700&family=Source+Code+Pro:wght@400;500;600;700&family=Space+Mono:wght@400;700&family=Roboto+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#1e1e2e;--bg-2:#181825;--bg-3:#11111b;--text:#cdd6f4;--text-dim:#6c7086;--border:#313244;--accent:#cba6f7;--error:#f38ba8;--error-bg:rgba(243,139,168,.15);--kw:#cba6f7;--str:#a6e3a1;--com:#6c7086;--num:#fab387;--fn:#89b4fa;--op:#94e2d5;--pun:#cdd6f4;--font-family:'JetBrains Mono',ui-monospace,monospace;--font-size:16px}
[data-theme="serika-dark"]{--bg:#323437;--bg-2:#2c2e31;--bg-3:#26282b;--text:#d1d0c5;--text-dim:#646669;--border:#3a3d41;--accent:#e2b714;--error:#ca4754;--error-bg:rgba(202,71,84,.15);--kw:#c678dd;--str:#98c379;--com:#5c6370;--num:#d19a66;--fn:#61afef;--op:#56b6c2;--pun:#abb2bf}
[data-theme="serika-light"]{--bg:#e1e1e3;--bg-2:#d4d4d6;--bg-3:#c8c8ca;--text:#333;--text-dim:#999;--border:#bbb;--accent:#946b00;--error:#ca4754;--kw:#a626a4;--str:#50a14f;--com:#a0a1a7;--num:#986801;--fn:#4078f2;--op:#0184bc;--pun:#383a42}
[data-theme="dracula"]{--bg:#282a36;--bg-2:#21222c;--bg-3:#191a21;--text:#f8f8f2;--text-dim:#6272a4;--border:#44475a;--accent:#bd93f9;--error:#ff5555;--kw:#ff79c6;--str:#f1fa8c;--com:#6272a4;--num:#bd93f9;--fn:#50fa7b;--op:#ff79c6;--pun:#f8f8f2}
[data-theme="nord"]{--bg:#2e3440;--bg-2:#3b4252;--bg-3:#272c36;--text:#d8dee9;--text-dim:#616e88;--border:#434c5e;--accent:#88c0d0;--error:#bf616a;--kw:#81a1c1;--str:#a3be8c;--com:#616e88;--num:#b48ead;--fn:#88c0d0;--op:#8fbcbb;--pun:#d8dee9}
[data-theme="monokai"]{--bg:#272822;--bg-2:#1e1f1c;--bg-3:#161712;--text:#f8f8f2;--text-dim:#75715e;--border:#3e3d32;--accent:#a6e22e;--error:#f92672;--kw:#f92672;--str:#e6db74;--com:#75715e;--num:#ae81ff;--fn:#a6e22e;--op:#f92672;--pun:#f8f8f2}
[data-theme="solarized-dark"]{--bg:#002b36;--bg-2:#073642;--bg-3:#001e26;--text:#93a1a1;--text-dim:#586e75;--border:#073642;--accent:#b58900;--error:#dc322f;--kw:#859900;--str:#2aa198;--com:#586e75;--num:#d33682;--fn:#268bd2;--op:#859900;--pun:#93a1a1}
[data-theme="solarized-light"]{--bg:#fdf6e3;--bg-2:#eee8d5;--bg-3:#e4ddc8;--text:#657b83;--text-dim:#93a1a1;--border:#d5cfbb;--accent:#b58900;--error:#dc322f;--kw:#859900;--str:#2aa198;--com:#93a1a1;--num:#d33682;--fn:#268bd2;--op:#859900;--pun:#586e75}
[data-theme="gruvbox-dark"]{--bg:#282828;--bg-2:#1d2021;--bg-3:#141617;--text:#ebdbb2;--text-dim:#928374;--border:#3c3836;--accent:#d79921;--error:#fb4934;--kw:#fb4934;--str:#b8bb26;--com:#928374;--num:#d3869b;--fn:#fabd2f;--op:#fe8019;--pun:#ebdbb2}
[data-theme="gruvbox-light"]{--bg:#fbf1c7;--bg-2:#ebdbb2;--bg-3:#d5c4a1;--text:#3c3836;--text-dim:#928374;--border:#bdae93;--accent:#b57614;--error:#9d0006;--kw:#9d0006;--str:#79740e;--com:#928374;--num:#8f3f71;--fn:#b57614;--op:#af3a03;--pun:#3c3836}
[data-theme="one-dark"]{--bg:#282c34;--bg-2:#21252b;--bg-3:#1a1d22;--text:#abb2bf;--text-dim:#5c6370;--border:#3a3f4b;--accent:#61afef;--error:#e06c75;--kw:#c678dd;--str:#98c379;--com:#5c6370;--num:#d19a66;--fn:#61afef;--op:#56b6c2;--pun:#abb2bf}
[data-theme="github-dark"]{--bg:#0d1117;--bg-2:#161b22;--bg-3:#21262d;--text:#c9d1d9;--text-dim:#6e7681;--border:#30363d;--accent:#58a6ff;--error:#f85149;--kw:#ff7b72;--str:#a5d6ff;--com:#8b949e;--num:#79c0ff;--fn:#d2a8ff;--op:#ff7b72;--pun:#c9d1d9}
[data-theme="tokyo-night"]{--bg:#1a1b26;--bg-2:#16161e;--bg-3:#0f0f14;--text:#c0caf5;--text-dim:#565f89;--border:#292e42;--accent:#7aa2f7;--error:#f7768e;--kw:#bb9af7;--str:#9ece6a;--com:#565f89;--num:#ff9e64;--fn:#7aa2f7;--op:#89ddff;--pun:#c0caf5}
[data-theme="rose-pine"]{--bg:#191724;--bg-2:#1f1d2e;--bg-3:#13111d;--text:#e0def4;--text-dim:#6e6a86;--border:#26233a;--accent:#ebbcba;--error:#eb6f92;--kw:#c4a7e7;--str:#f6c177;--com:#6e6a86;--num:#ebbcba;--fn:#9ccfd8;--op:#ebbcba;--pun:#e0def4}
[data-theme="synthwave"]{--bg:#241b2f;--bg-2:#1a1423;--bg-3:#120d1a;--text:#f0eff1;--text-dim:#7a6487;--border:#362b48;--accent:#ff7edb;--error:#ff5f7e;--kw:#fede5d;--str:#ff8b39;--com:#6d5c80;--num:#f97e72;--fn:#36f9f6;--op:#ff7edb;--pun:#f0eff1}
*{box-sizing:border-box;margin:0;padding:0}
html,body{background:var(--bg);color:var(--text);font-family:var(--font-family);-webkit-font-smoothing:antialiased;min-height:100vh;transition:background .25s,color .25s}
body{background:radial-gradient(ellipse at top,rgba(255,255,255,.03),transparent 60%),var(--bg)}
.app{max-width:1100px;margin:0 auto;padding:20px 24px 96px}
.hidden{display:none !important}
button{font-family:inherit}
.topbar{display:flex;align-items:center;justify-content:space-between;margin-bottom:24px;gap:16px;flex-wrap:wrap}
.brand{display:flex;align-items:center;gap:12px;cursor:pointer}
.brand-icon{width:42px;height:42px;display:grid;place-items:center;background:var(--bg-2);border-radius:11px;border:1px solid var(--border);font-size:20px;color:var(--accent)}
.brand-text h1{font-size:20px;font-weight:700;letter-spacing:-.02em;line-height:1}
.brand-text h1 span{color:var(--accent)}
.brand-text p{font-size:11px;color:var(--text-dim);margin-top:4px}
.topbar-right{display:flex;align-items:center;gap:14px;font-size:12px;color:var(--text-dim);flex-wrap:wrap}
.user-chip{display:flex;align-items:center;gap:8px;padding:4px 10px 4px 4px;background:var(--bg-2);border:1px solid var(--border);border-radius:100px;font-size:12px}
.user-avatar{width:24px;height:24px;border-radius:50%;background:var(--accent);color:#1a1a1a;display:grid;place-items:center;font-weight:700;font-size:11px}
kbd{display:inline-block;padding:2px 7px;background:var(--bg-2);border:1px solid var(--border);border-radius:5px;font-size:11px;color:var(--text);font-family:inherit;box-shadow:0 1px 0 var(--border)}
.btn{display:inline-flex;align-items:center;gap:8px;padding:12px 22px;border:none;border-radius:9px;font-family:inherit;font-size:14px;font-weight:700;cursor:pointer;transition:all .15s;letter-spacing:.01em}
.btn:active{transform:scale(.97)}
.btn-primary{background:var(--accent);color:#1a1a1a}
.btn-primary:hover{filter:brightness(1.1)}
.btn-secondary{background:var(--bg-3);color:var(--text);border:1px solid var(--border)}
.btn-secondary:hover{background:var(--bg)}
.btn-ghost{background:transparent;color:var(--text-dim);padding:8px 14px}
.btn-ghost:hover{color:var(--text);background:rgba(255,255,255,.04)}
.icon-btn{background:transparent;border:1px solid transparent;color:var(--text-dim);width:30px;height:30px;display:grid;place-items:center;border-radius:7px;cursor:pointer;transition:all .15s}
.icon-btn:hover{color:var(--text);background:rgba(255,255,255,.04);border-color:var(--border)}
.modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,.72);display:grid;place-items:center;z-index:1000;padding:20px;animation:fadeIn .2s;backdrop-filter:blur(6px)}
.modal{background:var(--bg-2);border:1px solid var(--border);border-radius:18px;padding:32px;max-width:540px;width:100%;animation:fadeUp .35s cubic-bezier(.22,1,.36,1);box-shadow:0 25px 80px rgba(0,0,0,.5);max-height:88vh;overflow-y:auto}
.modal.lg{max-width:720px}
@keyframes fadeIn{from{opacity:0}to{opacity:1}}
@keyframes fadeUp{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}
@keyframes bounce{0%,100%{transform:translateY(0)}50%{transform:translateY(-6px)}}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.5}}
@keyframes blink{0%,49%{opacity:1}50%,100%{opacity:0}}
.bot-avatar{width:64px;height:64px;border-radius:16px;background:linear-gradient(135deg,var(--accent),#ff9f43);display:grid;place-items:center;font-size:32px;margin-bottom:20px;animation:bounce 2.4s ease-in-out infinite;box-shadow:0 8px 24px rgba(203,166,247,.25)}
.bot-hello{font-size:24px;font-weight:700;margin-bottom:10px;line-height:1.2}
.bot-sub{color:var(--text-dim);margin-bottom:26px;line-height:1.65;font-size:14px}
.bot-choices{display:flex;gap:10px;flex-wrap:wrap}
.step-indicator{display:flex;gap:6px;margin-bottom:24px}
.step-dot{width:24px;height:4px;border-radius:2px;background:var(--border)}
.step-dot.active{background:var(--accent)}
.step-dot.done{background:var(--accent);opacity:.5}
.lang-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px;margin-top:8px}
.lang-card{padding:16px;background:var(--bg);border:1.5px solid var(--border);border-radius:12px;cursor:pointer;transition:all .18s;text-align:left;width:100%}
.lang-card:hover{border-color:var(--accent);background:var(--bg-2);transform:translateY(-2px)}
.lang-card h3{font-size:15px;margin-bottom:4px;color:var(--text)}
.lang-card p{font-size:12px;color:var(--text-dim);line-height:1.55;margin-top:6px}
.ai-badge{display:inline-flex;align-items:center;gap:4px;padding:2px 7px;background:rgba(203,166,247,.15);border-radius:5px;font-size:10px;color:var(--accent);font-weight:600;letter-spacing:.03em;margin-bottom:8px}
.exp-grid{display:flex;flex-direction:column;gap:10px}
.exp-card{padding:18px;background:var(--bg);border:1.5px solid var(--border);border-radius:12px;cursor:pointer;transition:all .18s;text-align:left;width:100%;display:flex;gap:14px;align-items:center}
.exp-card:hover{border-color:var(--accent);background:var(--bg-2)}
.exp-icon{width:40px;height:40px;border-radius:10px;background:var(--bg-2);display:grid;place-items:center;font-size:18px;flex-shrink:0}
.auth-form{display:flex;flex-direction:column;gap:12px}
.auth-form label{font-size:11px;text-transform:uppercase;letter-spacing:.1em;color:var(--text-dim);margin-bottom:2px;display:block}
.auth-form input{padding:12px 14px;background:var(--bg);border:1px solid var(--border);border-radius:9px;color:var(--text);font-family:inherit;font-size:14px;width:100%}
.auth-form input:focus{outline:none;border-color:var(--accent)}
.auth-error{padding:10px 14px;background:rgba(243,139,168,.15);color:var(--error);border-radius:8px;font-size:13px;border:1px solid rgba(243,139,168,.3)}
.auth-toggle{text-align:center;font-size:13px;color:var(--text-dim);margin-top:16px}
.auth-toggle button{background:none;border:none;color:var(--accent);cursor:pointer;font-weight:600;padding:0;font-size:inherit;font-family:inherit}
.tabs{display:flex;gap:4px;padding:6px;background:var(--bg-2);border-radius:10px;margin-bottom:20px;border:1px solid var(--border);width:fit-content}
.tab{padding:8px 16px;background:transparent;border:none;color:var(--text-dim);font-family:inherit;font-size:13px;border-radius:7px;cursor:pointer;transition:all .15s}
.tab:hover{color:var(--text)}
.tab.active{background:var(--bg);color:var(--accent);font-weight:600}
.lessons-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px;gap:16px;flex-wrap:wrap}
.lessons-head h2{font-size:18px}
.lessons-head .stat-line{font-size:13px;color:var(--text-dim)}
.lessons-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:10px}
.lesson-card{padding:14px;background:var(--bg-2);border:1px solid var(--border);border-radius:10px;cursor:pointer;transition:all .15s;display:flex;gap:12px;align-items:flex-start;text-align:left;width:100%}
.lesson-card:hover{border-color:var(--accent);background:var(--bg-3)}
.lesson-num{width:36px;height:36px;border-radius:9px;background:var(--bg);display:grid;place-items:center;font-weight:700;font-size:13px;color:var(--text-dim);flex-shrink:0;border:1px solid var(--border)}
.lesson-card.completed .lesson-num{background:rgba(166,227,161,.15);color:#a6e3a1;border-color:rgba(166,227,161,.3)}
.lesson-info{flex:1;min-width:0}
.lesson-info h4{font-size:13.5px;margin-bottom:3px;color:var(--text);font-weight:600}
.lesson-info p{font-size:11.5px;color:var(--text-dim);line-height:1.4}
.lesson-meta{display:flex;gap:6px;margin-top:6px}
.lesson-level{padding:2px 6px;background:rgba(255,255,255,.05);border-radius:4px;font-size:9px;text-transform:uppercase;color:var(--text-dim);letter-spacing:.05em;font-weight:600}
.lesson-code{background:var(--bg);border:1px solid var(--border);border-radius:10px;padding:18px;margin-bottom:20px;font-size:14px;line-height:1.75;overflow-x:auto;font-family:inherit}
.intro-wrap{background:var(--bg-2);border:1px solid var(--border);border-radius:14px;padding:24px}
.intro-progress{display:flex;gap:6px;margin-bottom:20px}
.intro-dot{flex:1;height:4px;border-radius:2px;background:var(--border)}
.intro-dot.active{background:var(--accent)}
.intro-dot.done{background:var(--accent);opacity:.5}
.intro-prompt{background:var(--bg);border:1px solid var(--border);border-radius:10px;padding:20px;font-size:16px;line-height:1.8;margin-bottom:16px;cursor:text;outline:none;font-family:inherit;min-height:60px}
.intro-prompt:focus{border-color:var(--accent)}
.intro-prompt .correct{color:var(--text)}
.intro-prompt .wrong{color:var(--error);text-decoration:underline;background:var(--error-bg);border-radius:2px}
.intro-prompt .untyped{opacity:.35}
.intro-prompt .cursor{position:relative;opacity:.55}
.intro-prompt .cursor::before{content:'';position:absolute;left:-1px;top:10%;bottom:10%;width:2px;background:var(--accent);animation:blink 1s steps(1) infinite}
.intro-success{padding:14px;background:rgba(166,227,161,.12);border:1px solid rgba(166,227,161,.25);border-radius:10px;color:#a6e3a1;font-size:14px;margin-bottom:16px;display:flex;align-items:center;gap:8px}
.config-main{display:flex;flex-wrap:wrap;align-items:center;gap:6px 24px;padding:10px 16px;background:var(--bg-2);border-radius:12px;border:1px solid var(--border);margin-bottom:8px}
.cfg-group{display:flex;align-items:center;gap:2px;flex-wrap:wrap}
.cfg-label{font-size:10px;text-transform:uppercase;letter-spacing:.14em;color:var(--text-dim);margin-right:10px;font-weight:500}
.pill{padding:6px 12px;background:transparent;border:1px solid transparent;color:var(--text-dim);font-family:inherit;font-size:13px;border-radius:7px;cursor:pointer;transition:all .15s;white-space:nowrap}
.pill:hover{color:var(--text);background:rgba(255,255,255,.04)}
.pill.active{color:var(--accent);background:rgba(255,255,255,.06);border-color:rgba(255,255,255,.04);font-weight:600}
.config-extra{display:flex;flex-wrap:wrap;align-items:center;gap:8px;padding:0 14px;background:var(--bg-2);border-radius:12px;border:1px solid transparent;overflow:hidden;max-height:0;opacity:0;margin-bottom:0;transition:all .3s ease}
.config-extra.open{padding:10px 14px;max-height:500px;opacity:1;border-color:var(--border);margin-bottom:8px}
.cfg-select{appearance:none;background:transparent;border:1px solid transparent;color:var(--text);font-family:inherit;font-size:13px;padding:6px 26px 6px 10px;border-radius:7px;cursor:pointer;background-image:url("data:image/svg+xml;charset=utf-8,%3Csvg xmlns='http://www.w3.org/2000/svg' width='10' height='10' viewBox='0 0 24 24' fill='none' stroke='%23888' stroke-width='3' stroke-linecap='round'%3E%3Cpath d='M6 9l6 6 6-6'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 8px center}
.cfg-select:hover{background-color:rgba(255,255,255,.04)}
.cfg-select option{background:var(--bg-2);color:var(--text)}
.stats{display:flex;flex-wrap:wrap;align-items:baseline;gap:8px 28px;margin-bottom:16px;min-height:32px;opacity:.35;transition:opacity .25s}
.stats.live{opacity:1}
.stat{display:flex;align-items:baseline;gap:6px}
.stat-label{font-size:11px;text-transform:uppercase;letter-spacing:.12em;color:var(--text-dim)}
.stat-val{font-size:20px;font-weight:700;font-variant-numeric:tabular-nums;color:var(--accent)}
.stat:nth-child(2) .stat-val{color:#a6e3a1}
.stat:nth-child(3) .stat-val{color:#89b4fa}
.stat:nth-child(4) .stat-val{color:var(--error)}
.afk-badge{display:inline-flex;align-items:center;gap:6px;padding:4px 10px;background:rgba(243,139,168,.15);border:1px solid rgba(243,139,168,.3);color:var(--error);border-radius:6px;font-size:11px;font-weight:600;margin-left:auto;animation:pulse 1.5s ease-in-out infinite}
.code-wrap{background:var(--bg-2);border:1px solid var(--border);border-radius:14px;padding:22px 26px;font-size:var(--font-size);line-height:1.7;cursor:text;outline:none;overflow-x:auto;overflow-y:auto;max-height:65vh}
.code-wrap:focus-visible{border-color:var(--accent)}
.line{display:flex;white-space:pre;min-height:calc(var(--font-size)*1.7)}
.line-num{color:var(--text-dim);opacity:.4;user-select:none;text-align:right;padding-right:20px;min-width:2.8em;flex-shrink:0;font-size:calc(var(--font-size)*.85)}
.ch{position:relative;transition:color .05s}
.ch.untyped{opacity:.35}
.ch.cursor{opacity:.55}
.ch.incorrect{color:var(--error)!important;text-decoration:underline;background:var(--error-bg);border-radius:2px}
.ch.cursor::before{content:'';position:absolute;left:-1px;top:10%;bottom:10%;width:2px;background:var(--accent);animation:blink 1s steps(1) infinite}
.no-blink .ch.cursor::before,.no-blink .intro-prompt .cursor::before{animation:none;opacity:1}
.t-plain{color:var(--text)}.t-keyword{color:var(--kw)}.t-string{color:var(--str)}.t-comment{color:var(--com);font-style:italic}.t-number{color:var(--num)}.t-function{color:var(--fn)}.t-operator{color:var(--op)}.t-punctuation{color:var(--pun)}.t-tag{color:var(--kw)}.t-property{color:var(--fn)}
.results{background:var(--bg-2);border:1px solid var(--border);border-radius:14px;padding:28px;animation:fadeUp .35s}
.results-tabs{display:flex;gap:4px;padding:5px;background:var(--bg-3);border-radius:9px;margin-bottom:24px;width:fit-content}
.rtab{padding:7px 14px;background:transparent;border:none;color:var(--text-dim);font-family:inherit;font-size:12.5px;border-radius:6px;cursor:pointer;transition:all .15s}
.rtab:hover{color:var(--text)}
.rtab.active{background:var(--bg);color:var(--accent);font-weight:600}
.res-top{display:flex;align-items:center;gap:16px;margin-bottom:24px}
.res-trophy{width:52px;height:52px;display:grid;place-items:center;background:rgba(255,255,255,.04);border:1px solid var(--border);border-radius:13px;font-size:26px}
.res-top h2{font-size:22px;font-weight:700;letter-spacing:-.01em}
.res-top p{font-size:13px;color:var(--text-dim);margin-top:4px}
.res-pb{display:inline-flex;align-items:center;gap:6px;margin-top:6px;padding:3px 9px;background:rgba(166,227,161,.12);color:#a6e3a1;border-radius:5px;font-size:11px;font-weight:600}
.res-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:16px;margin-bottom:24px}
.res-stat .big{font-size:32px;font-weight:700;font-variant-numeric:tabular-nums;line-height:1;letter-spacing:-.02em}
.res-stat .lbl{font-size:10px;text-transform:uppercase;letter-spacing:.15em;color:var(--text-dim);margin-top:8px}
.res-summary{font-size:13px;color:var(--text-dim);margin-bottom:20px;padding:14px 18px;background:var(--bg);border-radius:9px;border:1px solid var(--border)}
.res-summary .ok{color:#a6e3a1}
.res-summary .bad{color:var(--error)}
.res-actions{display:flex;gap:10px;flex-wrap:wrap}
.expl-summary{padding:18px;background:linear-gradient(135deg,rgba(203,166,247,.1),rgba(203,166,247,.02));border:1px solid rgba(203,166,247,.25);border-radius:12px;margin-bottom:20px}
.expl-summary-head{display:flex;align-items:center;gap:8px;margin-bottom:8px;color:var(--accent);font-weight:600;font-size:13px}
.expl-summary p{font-size:13.5px;line-height:1.65;color:var(--text)}
.expl-tags{display:flex;gap:6px;flex-wrap:wrap;margin-top:12px}
.expl-tag{padding:3px 8px;background:rgba(255,255,255,.06);border-radius:5px;font-size:11px;color:var(--text-dim)}
.explain-body{padding:6px 18px;background:rgba(255,255,255,.02);border-radius:12px;border:1px solid var(--border)}
.explain-line{padding:12px 0;border-bottom:1px solid var(--border);display:flex;gap:14px;font-size:13px}
.explain-line:last-child{border-bottom:none}
.explain-line-num{color:var(--text-dim);font-size:11px;min-width:22px;padding-top:3px;text-align:right}
.explain-line-content{flex:1;line-height:1.55}
.explain-line-code{font-family:inherit;background:var(--bg);padding:6px 10px;border-radius:5px;font-size:12px;margin-bottom:6px;overflow-x:auto;white-space:pre}
.explain-line-text{color:var(--text-dim);font-size:12.5px}
.footer-hint{text-align:center;font-size:12px;color:var(--text-dim);margin-top:24px;min-height:18px}
.footer-hint kbd{font-size:10px;padding:1px 5px}
.actions-row{display:flex;gap:10px;flex-wrap:wrap;margin-top:20px}
.section-title{font-size:12px;text-transform:uppercase;letter-spacing:.14em;color:var(--text-dim);margin-bottom:14px;font-weight:600}
.lb-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px;gap:16px;flex-wrap:wrap}
.lb-table{background:var(--bg-2);border:1px solid var(--border);border-radius:12px;overflow:hidden}
.lb-row{display:grid;grid-template-columns:40px 1fr 70px 70px 70px 100px;gap:8px;padding:12px 16px;border-bottom:1px solid var(--border);align-items:center;font-size:13px}
.lb-row:last-child{border-bottom:none}
.lb-row.head{background:var(--bg-3);font-size:11px;text-transform:uppercase;letter-spacing:.1em;color:var(--text-dim);font-weight:600}
.lb-row.rank-1{background:rgba(203,166,247,.08)}
.lb-row.rank-2{background:rgba(192,192,192,.04)}
.lb-row.rank-3{background:rgba(205,127,50,.04)}
.lb-rank{font-weight:700;color:var(--text-dim);text-align:center}
.lb-row.rank-1 .lb-rank{color:var(--accent)}
.lb-name{font-weight:600;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.lb-val{text-align:right;font-variant-numeric:tabular-nums}
.lb-mode{font-size:11px;color:var(--text-dim);text-align:center;padding:2px 6px;background:rgba(255,255,255,.05);border-radius:4px;text-transform:uppercase;letter-spacing:.05em;font-weight:600}
.lb-empty{padding:48px 24px;text-align:center;color:var(--text-dim);font-size:14px;line-height:1.8}
.lb-empty strong{color:var(--accent)}
.lb-progress{font-size:12px;color:var(--text-dim);padding:12px 16px;background:rgba(255,255,255,.02);border-radius:8px;border:1px solid var(--border);margin-bottom:16px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px}
.lb-progress-bar{height:6px;background:var(--bg-3);border-radius:3px;overflow:hidden;width:100%;margin-top:6px}
.lb-progress-fill{height:100%;background:var(--accent);transition:width .3s}
@media(max-width:640px){.lb-row{grid-template-columns:30px 1fr 60px 60px}.lb-row>*:nth-child(5),.lb-row>*:nth-child(6){display:none}}
.chatbot-toggle{position:fixed;bottom:20px;left:20px;z-index:900;width:56px;height:56px;border-radius:50%;background:var(--accent);color:#1a1a1a;border:none;cursor:pointer;box-shadow:0 8px 24px rgba(0,0,0,.35);display:grid;place-items:center;transition:transform .15s}
.chatbot-toggle:hover{transform:scale(1.08)}
.chatbot-toggle svg{width:24px;height:24px}
.chatbot-panel{position:fixed;bottom:88px;left:20px;z-index:901;width:360px;max-width:calc(100vw - 40px);height:480px;max-height:calc(100vh - 120px);background:var(--bg-2);border:1px solid var(--border);border-radius:16px;display:flex;flex-direction:column;box-shadow:0 25px 80px rgba(0,0,0,.5);overflow:hidden;animation:fadeUp .25s ease}
.chatbot-head{display:flex;align-items:center;justify-content:space-between;padding:14px 16px;border-bottom:1px solid var(--border);background:var(--bg-3)}
.chatbot-messages{flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:10px}
.chat-msg{padding:10px 14px;border-radius:12px;font-size:13px;line-height:1.5;max-width:85%;word-wrap:break-word}
.chat-msg.bot{background:var(--bg-3);color:var(--text);align-self:flex-start;border-bottom-left-radius:4px}
.chat-msg.user{background:var(--accent);color:#1a1a1a;align-self:flex-end;border-bottom-right-radius:4px;font-weight:500}
.chatbot-form{display:flex;gap:8px;padding:12px;border-top:1px solid var(--border);background:var(--bg-3)}
.chatbot-form input{flex:1;padding:10px 14px;background:var(--bg);border:1px solid var(--border);border-radius:8px;color:var(--text);font-family:inherit;font-size:13px}
.chatbot-form input:focus{outline:none;border-color:var(--accent)}
@media(max-width:480px){.chatbot-panel{left:10px;right:10px;width:auto;bottom:80px}}
</style>
</head>
<body>
<div class="app">
  <header class="topbar">
    <div class="brand" onclick="goHome()">
      <div class="brand-icon">⌨</div>
      <div class="brand-text"><h1><span>TinyCode</span></h1><p>learn to code, one line at a time</p></div>
    </div>
    <div class="topbar-right" id="topbarRight"></div>
  </header>

  <div class="modal-backdrop hidden" id="welcomeModal">
    <div class="modal">
      <div class="bot-avatar">🤖</div>
      <div class="bot-hello" id="botHello">Hello there 👋</div>
      <div class="bot-sub" id="botSub">Are you new to coding?</div>
      <div class="bot-choices" id="botChoices">
        <button class="btn btn-primary" onclick="answerBot(true)">Yes, I'm new</button>
        <button class="btn btn-secondary" onclick="answerBot(false)">No, I code already</button>
      </div>
      <div style="margin-top:24px;padding-top:20px;border-top:1px solid var(--border);text-align:center">
        <div style="font-size:11px;color:var(--text-dim);margin-bottom:12px;text-transform:uppercase;letter-spacing:.12em;font-weight:600">Returning to TinyCode?</div>
        <div style="display:flex;gap:8px;justify-content:center;flex-wrap:wrap">
          <button class="btn btn-secondary" onclick="showAuthScreen('login')" style="padding:10px 22px;font-size:13px">Log in</button>
          <button class="btn btn-secondary" onclick="showAuthScreen('signup')" style="padding:10px 22px;font-size:13px">Sign up</button>
        </div>
      </div>
    </div>
  </div>

  <div class="view hidden" id="view-onboard-lang">
    <div class="step-indicator"><div class="step-dot active"></div><div class="step-dot"></div><div class="step-dot"></div><div class="step-dot"></div></div>
    <h2 style="font-size:24px;margin-bottom:8px">What do you want to learn?</h2>
    <p style="color:var(--text-dim);margin-bottom:20px;font-size:14px">Let our guide introduce you to each language — pick the one that sounds like you.</p>
    <div class="lang-grid" id="onboardLangGrid"></div>
  </div>

  <div class="view hidden" id="view-onboard-exp">
    <div class="step-indicator"><div class="step-dot done"></div><div class="step-dot active"></div><div class="step-dot"></div><div class="step-dot"></div></div>
    <h2 style="font-size:24px;margin-bottom:8px">How much coding do you know?</h2>
    <p style="color:var(--text-dim);margin-bottom:20px;font-size:14px">Be honest — we'll tailor the first few lessons to your level.</p>
    <div class="exp-grid" id="onboardExpGrid"></div>
  </div>

  <div class="view hidden" id="view-onboard-prompts">
    <div class="step-indicator"><div class="step-dot done"></div><div class="step-dot done"></div><div class="step-dot active"></div><div class="step-dot"></div></div>
    <h2 style="font-size:24px;margin-bottom:8px">Try your first 5 lines</h2>
    <p style="color:var(--text-dim);margin-bottom:20px;font-size:14px">Just type what you see. No pressure — you can't break anything.</p>
    <div class="intro-wrap">
      <div class="intro-progress" id="introProgress"></div>
      <div class="intro-prompt" id="introPrompt" tabindex="0"></div>
      <div id="introSuccess" class="intro-success hidden"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round"><path d="M5 12l5 5L20 7"/></svg><span>Nice! Next up...</span></div>
      <div class="actions-row"><button class="btn btn-primary hidden" id="introNextBtn" onclick="introNext()">Next →</button></div>
    </div>
  </div>

  <div class="view hidden" id="view-auth">
    <div style="max-width:440px;margin:0 auto">
      <div class="modal" style="position:static">
        <div class="tabs" style="margin:0 auto 20px;justify-content:center">
          <button class="tab" id="authTabSignup" onclick="renderAuth('signup')">Sign up</button>
          <button class="tab" id="authTabLogin" onclick="renderAuth('login')">Log in</button>
        </div>
        <div class="bot-avatar" style="width:52px;height:52px;font-size:24px">🎉</div>
        <h2 style="font-size:22px;margin-bottom:8px" id="authTitle">Save your progress</h2>
        <p style="color:var(--text-dim);font-size:13.5px;line-height:1.6;margin-bottom:24px" id="authSub">Create an account to unlock 50 lessons per language, track your progress, and save your personal bests.</p>
        <form class="auth-form" id="authForm" onsubmit="submitAuth(event)">
          <div><label>Username</label><input type="text" id="authUsername" required placeholder="coder123" minlength="3"></div>
          <div><label>Password</label><input type="password" id="authPassword" required placeholder="At least 6 characters" minlength="6"></div>
          <div id="authError" class="auth-error hidden"></div>
          <button type="submit" class="btn btn-primary" style="justify-content:center" id="authSubmitBtn">Create account</button>
        </form>
        <div class="auth-toggle"><span id="authToggleText">Already have an account?</span> <button id="authToggleBtn" onclick="toggleAuthMode()">Log in</button></div>
        <div style="margin-top:22px;padding-top:20px;border-top:1px solid var(--border);text-align:center">
          <p style="font-size:12px;color:var(--text-dim);margin-bottom:12px;line-height:1.55">Not ready to sign up? Explore as a guest.<br><span style="color:var(--accent)">Your progress and personal bests won't be saved.</span></p>
          <button type="button" class="btn btn-secondary" onclick="continueAsGuest()" style="width:100%;justify-content:center">Continue as guest →</button>
        </div>
      </div>
    </div>
  </div>

  <div class="view hidden" id="view-dashboard">
    <div id="guestBanner" class="hidden" style="padding:12px 16px;background:rgba(203,166,247,.08);border:1px solid rgba(203,166,247,.25);border-radius:10px;margin-bottom:16px;display:flex;justify-content:space-between;align-items:center;font-size:13px;gap:12px;flex-wrap:wrap">
      <span style="display:flex;align-items:center;gap:8px">👋 <span>You're exploring as a guest — progress won't be saved.</span></span>
      <div style="display:flex;gap:8px;flex-wrap:wrap">
        <button class="btn btn-ghost" onclick="showAuthScreen('login')" style="padding:8px 14px;font-size:12px">Log in</button>
        <button class="btn btn-primary" onclick="promptCreateAccount()" style="padding:8px 14px;font-size:12px">Create account</button>
      </div>
    </div>

    <div class="tabs">
      <button class="tab active" data-tab="lessons" onclick="switchTab('lessons')">📚 Lessons</button>
      <button class="tab" data-tab="tests" onclick="switchTab('tests')">⌨ Tests</button>
      <button class="tab" data-tab="leaderboard" onclick="switchTab('leaderboard')">🏆 Leaderboard</button>
    </div>

    <div id="tab-lessons">
      <div class="lessons-head">
        <div><h2 id="lessonsTitle">Lessons</h2><div class="stat-line" id="lessonsStats"></div></div>
        <div class="cfg-group"><span class="cfg-label">language</span><div id="lessonLangPills" style="display:flex;flex-wrap:wrap;gap:2px"></div></div>
      </div>
      <div class="lessons-grid" id="lessonsGrid"></div>
    </div>

    <div id="tab-tests" class="hidden">
      <div class="config-main">
        <div class="cfg-group"><span class="cfg-label">language</span><div id="langPills" style="display:flex;flex-wrap:wrap;gap:2px"></div></div>
        <div class="cfg-group"><span class="cfg-label">difficulty</span><div id="levelPills" style="display:flex;flex-wrap:wrap;gap:2px"></div></div>
        <div class="cfg-group"><span class="cfg-label">mode</span><div id="modePills" style="display:flex;flex-wrap:wrap;gap:2px"></div></div>
      </div>
      <div class="config-extra" id="configExtra">
        <select class="cfg-select" id="selTheme"></select>
        <select class="cfg-select" id="selFont"></select>
        <select class="cfg-select" id="selSize"></select>
        <button class="pill" id="btnBlink" onclick="toggleBlink()">⌇ blink on</button>
        <button class="pill" id="btnConsistency" onclick="toggleConsistency()">⌁ consistency on</button>
        <button class="pill" id="btnAfk" onclick="toggleAfk()">👁 afk detect on</button>
      </div>
      <div class="stats" id="stats">
        <div class="stat"><span class="stat-label">wpm</span><span class="stat-val" id="stWpm">0</span></div>
        <div class="stat"><span class="stat-label">acc</span><span class="stat-val" id="stAcc">100%</span></div>
        <div class="stat"><span class="stat-label">time</span><span class="stat-val" id="stTime">0s</span></div>
        <div class="stat"><span class="stat-label">err</span><span class="stat-val" id="stErr">0</span></div>
      </div>
      <div id="mainTest"></div>
      <div class="footer-hint" id="footerHint">type to begin · <kbd>esc</kbd> change options (themes, fonts, mode) · <kbd>tab</kbd> new test</div>
    </div>

    <div id="tab-leaderboard" class="hidden">
      <div class="lb-header">
        <h2 style="font-size:20px">🏆 Leaderboard</h2>
        <div class="tabs" style="margin-bottom:0">
          <button class="tab active" data-lb="daily" onclick="switchLbTab('daily')">Today</button>
          <button class="tab" data-lb="alltime" onclick="switchLbTab('alltime')">All-Time</button>
        </div>
      </div>
      <div id="leaderboardBody"></div>
    </div>

    <div style="text-align:center;margin-top:48px;padding-top:24px;border-top:1px solid var(--border);color:var(--text-dim);font-size:12px;line-height:1.8">
      <p style="margin-bottom:6px">TinyCode — learn to code, one line at a time.</p>
      <p>Created by <strong style="color:var(--accent)">@itsiibz</strong> - ig</p>
    </div>
  </div>
</div>

<button class="chatbot-toggle" id="chatbotToggle" onclick="toggleChatbot()" title="Ask for help">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg>
</button>
<div class="chatbot-panel hidden" id="chatbotPanel">
  <div class="chatbot-head">
    <div style="display:flex;align-items:center;gap:8px">
      <span style="font-size:18px">🤖</span>
      <div><div style="font-weight:700;font-size:14px">TinyCode Guide</div><div style="font-size:11px;color:var(--text-dim)">Ask me anything</div></div>
    </div>
    <button class="icon-btn" onclick="toggleChatbot()">✕</button>
  </div>
  <div class="chatbot-messages" id="chatbotMessages">
    <div class="chat-msg bot">Hi! Ask me things like "how do I start", "how do I change themes", "what is esc", "leaderboard rules", or "how do I sign up".</div>
  </div>
  <form class="chatbot-form" onsubmit="sendChatMessage(event)">
    <input type="text" id="chatbotInput" placeholder="Type a question..." autocomplete="off">
    <button type="submit" class="btn btn-primary" style="padding:10px 16px">Send</button>
  </form>
</div>

<script>
const LANGUAGES = [
  {id:'python',name:'Python'},{id:'javascript',name:'JavaScript'},{id:'typescript',name:'TypeScript'},
  {id:'java',name:'Java'},{id:'cpp',name:'C++'},{id:'go',name:'Go'},{id:'rust',name:'Rust'},
  {id:'ruby',name:'Ruby'},{id:'matlab',name:'MATLAB'},{id:'html',name:'HTML'},{id:'css',name:'CSS'},{id:'sql',name:'SQL'},{id:'bash',name:'Bash'}
];
const LEVELS = [{id:'beginner',name:'Beginner'},{id:'intermediate',name:'Intermediate'},{id:'advanced',name:'Advanced'},{id:'expert',name:'Expert'},{id:'master',name:'Master'},{id:'peak',name:'Peak'}];
const MODES = [{id:'words',name:'Words'},{id:'time15',name:'15s'},{id:'time30',name:'30s'},{id:'time60',name:'60s'},{id:'time120',name:'120s'}];
const LEADERBOARD_MODES = ['time15','time60'];
const LEADERBOARD_MIN_SECONDS = 300;
const THEMES = ['catppuccin-mocha','serika-dark','serika-light','dracula','nord','monokai','solarized-dark','solarized-light','gruvbox-dark','gruvbox-light','one-dark','github-dark','tokyo-night','rose-pine','synthwave'];
const FONTS = [
  {id:'jetbrains',name:'JetBrains Mono',css:"'JetBrains Mono',monospace"},{id:'fira',name:'Fira Code',css:"'Fira Code',monospace"},
  {id:'ibm',name:'IBM Plex Mono',css:"'IBM Plex Mono',monospace"},{id:'source',name:'Source Code Pro',css:"'Source Code Pro',monospace"},
  {id:'space',name:'Space Mono',css:"'Space Mono',monospace"},{id:'roboto',name:'Roboto Mono',css:"'Roboto Mono',monospace"},
  {id:'cascadia',name:'Cascadia Code',css:"'Cascadia Code',monospace"},{id:'inconsolata',name:'Inconsolata',css:"Inconsolata,monospace"},
  {id:'ubuntu',name:'Ubuntu Mono',css:"'Ubuntu Mono',monospace"},{id:'courier',name:'Courier Prime',css:"'Courier Prime',monospace"}
];
const SIZES = [12,14,16,18,20,22,24,28,32];
const LANG_BLURBS = {
  python:"Python reads almost like English. Friendly for beginners and powers AI, data science, and automation.",
  javascript:"JavaScript runs in every browser. It makes websites interactive and powers tools like React and Node.js.",
  typescript:"TypeScript is JavaScript with safety checks. It catches mistakes before you run the code.",
  java:"Java is a powerful, structured language used in Android apps, big companies, and enterprise software.",
  cpp:"C++ is fast and close to the machine. Games, operating systems, and anything that needs raw speed.",
  go:"Go was made by Google for building fast, simple servers. The modern language for cloud and networking.",
  rust:"Rust gives you C++-level speed with built-in safety. Loved by systems programmers.",
  ruby:"Ruby is friendly and designed to make programmers happy. Famous for Ruby on Rails.",
  matlab:"MATLAB is the language of engineers and scientists — built for math, data analysis, and visualization.",
  html:"HTML is the skeleton of every web page. It structures the content on the web.",
  css:"CSS controls how web pages look — colors, fonts, layouts, every beautiful site uses it.",
  sql:"SQL is the language of databases — store, search, and organize huge amounts of data.",
  bash:"Bash is the language of the terminal — how you talk to Linux and macOS servers."
};
const F = {
  var:['count','value','total','result','item','data','x','y','z','name','score','index','temp','sum','n','i','num','amount','size','length','min','max','avg','buf','idx'],
  var2:['a','b','c','p','q','r','first','second','left','right','start','end','input','output','buffer','target','source','min','max','avg','res','val','tmp','cur','next'],
  str:['Hello, world!','Welcome','Success','Hi there','Coding','Ready','Test','Complete','Done','Error','Started','Finished','Processing','Loading','Active','Default','Enabled','Disabled','Ready to go','Practice time','Well done','Great job','All set','Getting started'],
  num:['1','2','3','5','7','10','42','100','99','256','15','20','30','50','75','8','12','25','60','80','11','13','17','19','23'],
  num2:['2','3','4','6','8','12','20','50','75','128','16','24','40','64','90','11','13','19','22','33','44','66','88','99','150'],
  num3:['3','5','9','15','25','30','60','88','144','1000','99','77','55','121','200','500','750','4','7','11','33','66','101','333','500'],
  func:['greet','calculate','process','handle','render','fetch','compute','update','generate','parse','validate','transform','filter','merge','sort','search','build','extract','format','analyze'],
  func2:['init','setup','run','start','stop','reset','load','save','check','verify','log','display','show','hide','toggle','apply'],
  Cls:['User','Account','Node','Item','Counter','Buffer','Parser','Handler','Manager','Service','Controller','Model','View','Widget','Engine','Session','Task','Queue'],
  comment:['setup','main logic','handle input','process data','return result','initialize state','compute output','cleanup','validate input','start','end','loop','condition','helper']
};
const TPL = {
  python:{beginner:['print("{str}")  # {comment}\n{var} = {num}','{var} = {num}\n{var2} = "{str}"\nprint({var}, {var2})'],intermediate:['for {var} in range({num}):\n    print({var} * {num2})','if {var} > {num}:\n    {var2} = {var} * {num2}\nelse:\n    {var2} = {num3}\nprint({var2})','def {func}({var}):\n    return {var} * {num}\n\nprint({func}({num2}))'],advanced:['def {func}(a, b):\n    return a + b\n\n{var} = {func}({num}, {num2})\nprint("{str}", {var})','items = [{num}, {num2}, {num3}]\nfor item in items:\n    print(item * {num})','{var} = [i * {num} for i in range({num2})]\nprint("{str}", sum({var}))','while {var} < {num}:\n    {var} += {num2}\n    print({var})'],expert:['class {Cls}:\n    def __init__(self, {var}):\n        self.{var} = {var}\n\n    def get(self):\n        return self.{var}\n\nobj = {Cls}({num})\nprint(obj.get())','try:\n    {var} = {num} / {num2}\n    print({var})\nexcept ZeroDivisionError:\n    print("{str}")','data = {}\nfor i in range({num}):\n    data[i] = i * {num2}\nprint(data)','def {func}(items):\n    return [x for x in items if x > {num}]\n\nprint({func}([{num}, {num2}, {num3}]))'],master:['def {func}(items):\n    total = 0\n    for item in items:\n        if item > {num}:\n            total += item\n    return total\n\ndata = [{num}, {num2}, {num3}]\nprint("{str}", {func}(data))','class {Cls}:\n    def __init__(self):\n        self.items = []\n\n    def add(self, item):\n        self.items.append(item)\n\n    def count(self):\n        return len(self.items)\n\nc = {Cls}()\nfor i in range({num}):\n    c.add(i * {num2})\nprint(c.count())'],peak:['import math\n\nclass {Cls}:\n    def __init__(self, values):\n        self.values = values\n\n    def mean(self):\n        return sum(self.values) / len(self.values)\n\n    def std(self):\n        m = self.mean()\n        return math.sqrt(sum((x - m) ** 2 for x in self.values) / len(self.values))\n\ndata = [{num}, {num2}, {num3}, 100, 250]\nobj = {Cls}(data)\nprint("{str}")\nprint(obj.mean())\nprint(obj.std())','def {func}(n):\n    if n <= 1:\n        return n\n    a, b = 0, 1\n    for _ in range(n - 1):\n        a, b = b, a + b\n    return b\n\ndata = [{num}, {num2}, {num3}, 88, 144]\nprint(sorted(data))\nprint({func}(10))']},
  javascript:{beginner:['console.log("{str}");  // {comment}\nconst {var} = {num};','const {var} = {num};\nconst {var2} = "{str}";\nconsole.log({var}, {var2});'],intermediate:['for (let i = 0; i < {num}; i++) {\n  console.log(i * {num2});\n}','if ({var} > {num}) {\n  const {var2} = {var} * {num2};\n  console.log({var2});\n}','function {func}({var}) {\n  return {var} * {num};\n}\nconsole.log({func}({num2}));'],advanced:['const {func} = (a, b) => a + b;\nconst {var} = {func}({num}, {num2});\nconsole.log("{str}", {var});','const items = [{num}, {num2}, {num3}];\nfor (const item of items) {\n  console.log(item * {num});\n}','const {var} = Array.from({ length: {num} }, (_, i) => i * {num2});\nconsole.log("{str}", {var}.reduce((a, b) => a + b, 0));'],expert:['class {Cls} {\n  constructor({var}) {\n    this.{var} = {var};\n  }\n  get() {\n    return this.{var};\n  }\n}\n\nconst obj = new {Cls}({num});\nconsole.log(obj.get());','try {\n  const {var} = {num} / {num2};\n  console.log({var});\n} catch (e) {\n  console.log("{str}");\n}','const {var} = new Map();\nfor (let i = 0; i < {num}; i++) {\n  {var}.set(i, i * {num2});\n}\nconsole.log({var}.size);'],master:['function {func}(items) {\n  let total = 0;\n  for (const item of items) {\n    if (item > {num}) total += item;\n  }\n  return total;\n}\n\nconst data = [{num}, {num2}, {num3}];\nconsole.log("{str}", {func}(data));','async function {func}(url) {\n  try {\n    const response = await fetch(url);\n    const data = await response.json();\n    return data;\n  } catch (err) {\n    console.error("{str}", err);\n  }\n}'],peak:['class {Cls} {\n  constructor(values) {\n    this.values = values;\n  }\n  mean() {\n    return this.values.reduce((a, b) => a + b, 0) / this.values.length;\n  }\n  std() {\n    const m = this.mean();\n    return Math.sqrt(this.values.reduce((a, v) => a + (v - m) ** 2, 0) / this.values.length);\n  }\n}\n\nconst data = [{num}, {num2}, {num3}, 100, 250];\nconst obj = new {Cls}(data);\nconsole.log("{str}");\nconsole.log(obj.mean());\nconsole.log(obj.std());']},
  typescript:{beginner:['const {var}: number = {num};\nconsole.log("{str}", {var});','let {var}: string = "{str}";\nconsole.log({var});'],intermediate:['interface {Cls} {\n  {var}: number;\n  {var2}: string;\n}\n\nconst obj: {Cls} = { {var}: {num}, {var2}: "{str}" };\nconsole.log(obj);','function {func}({var}: number): number {\n  return {var} * {num};\n}\nconsole.log({func}({num2}));'],advanced:['type {Cls} = { {var}: number; {var2}: string };\nconst items: {Cls}[] = [{ {var}: {num}, {var2}: "{str}" }];\nconsole.log(items);','const {func} = <T,>(items: T[]): T[] => items;\nconst {var} = {func}([{num}, {num2}, {num3}]);\nconsole.log("{str}", {var});'],expert:['class {Cls}<T> {\n  private items: T[] = [];\n  add(item: T): void { this.items.push(item); }\n  all(): T[] { return this.items; }\n}\n\nconst c = new {Cls}<number>();\nc.add({num});\nconsole.log(c.all());','async function {func}(url: string): Promise<unknown> {\n  const res = await fetch(url);\n  return res.json();\n}\nconsole.log("{str}");'],master:['interface Repository<T> {\n  find(id: number): Promise<T>;\n  save(item: T): Promise<T>;\n}\nclass {Cls} implements Repository<{var}> {\n  async find(id: number) { return { {var}: id } as any; }\n  async save(item: any) { return item; }\n}\nconst repo = new {Cls}();\nconsole.log("{str}");'],peak:['type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };\n\nfunction safeDiv(a: number, b: number): Result<number> {\n  if (b === 0) return { ok: false, error: new Error("{str}") };\n  return { ok: true, value: a / b };\n}\n\nconsole.log(safeDiv({num}, {num2}));']},
  java:{beginner:['System.out.println("{str}");\nint {var} = {num};','int {var} = {num};\nint {var2} = {num2};\nint sum = {var} + {var2};\nSystem.out.println(sum);'],intermediate:['for (int i = 0; i < {num}; i++) {\n    System.out.println(i * {num2});\n}','if ({var} > {num}) {\n    {var2} = {var} * {num2};\n}\nSystem.out.println({var2});','static int {func}(int n) {\n    return n * {num};\n}'],advanced:['int[] items = {{num}, {num2}, {num3}};\nfor (int item : items) {\n    System.out.println(item * {num});\n}','List<Integer> {var} = new ArrayList<>();\nfor (int i = 0; i < {num}; i++) {\n    {var}.add(i * {num2});\n}\nSystem.out.println({var});'],expert:['class {Cls} {\n    private int {var};\n    public {Cls}(int {var}) { this.{var} = {var}; }\n    public int get() { return {var}; }\n}\n\n{Cls} obj = new {Cls}({num});\nSystem.out.println(obj.get());','try {\n    int {var} = {num} / {num2};\n    System.out.println({var});\n} catch (ArithmeticException e) {\n    System.out.println("{str}");\n}'],master:['import java.util.*;\n\npublic class {Cls} {\n    private List<Integer> items = new ArrayList<>();\n    public void add(int item) { items.add(item); }\n    public int sum() {\n        int total = 0;\n        for (int i : items) total += i;\n        return total;\n    }\n    public static void main(String[] args) {\n        {Cls} c = new {Cls}();\n        for (int i = 0; i < {num}; i++) c.add(i * {num2});\n        System.out.println("{str}" + c.sum());\n    }\n}'],peak:['import java.util.*;\nimport java.util.stream.*;\n\npublic class {Cls} {\n    private final List<Integer> items;\n    public {Cls}(List<Integer> items) { this.items = items; }\n    public double mean() {\n        return items.stream().mapToInt(Integer::intValue).average().orElse(0.0);\n    }\n    public static void main(String[] args) {\n        List<Integer> data = Arrays.asList({num}, {num2}, {num3}, 100, 250);\n        {Cls} obj = new {Cls}(data);\n        System.out.println("{str}");\n        System.out.println(obj.mean());\n    }\n}']},
  cpp:{beginner:['#include <iostream>\n\nint main() {\n    std::cout << "{str}" << std::endl;\n    return 0;\n}','int {var} = {num};\nint {var2} = {num2};\nint sum = {var} + {var2};'],intermediate:['for (int i = 0; i < {num}; i++) {\n    std::cout << i * {num2} << std::endl;\n}','if ({var} > {num}) {\n    {var2} = {var} * {num2};\n}','int {func}(int n) {\n    return n * {num};\n}'],advanced:['#include <vector>\n\nstd::vector<int> {var} = {{num}, {num2}, {num3}};\nfor (int item : {var}) {\n    std::cout << item * {num} << std::endl;\n}','int {var} = 0;\nwhile ({var} < {num}) {\n    {var} += {num2};\n    std::cout << {var} << std::endl;\n}'],expert:['class {Cls} {\nprivate:\n    int {var};\npublic:\n    {Cls}(int v) : {var}(v) {}\n    int get() const { return {var}; }\n};\n\n{Cls} obj({num});\nstd::cout << obj.get() << std::endl;','try {\n    int {var} = {num} / {num2};\n    std::cout << {var} << std::endl;\n} catch (const std::exception& e) {\n    std::cout << "{str}" << std::endl;\n}'],master:['#include <iostream>\n#include <vector>\n\nclass {Cls} {\n    std::vector<int> items;\npublic:\n    void add(int x) { items.push_back(x); }\n    int sum() {\n        int t = 0;\n        for (int v : items) t += v;\n        return t;\n    }\n};\n\nint main() {\n    {Cls} c;\n    for (int i = 0; i < {num}; i++) c.add(i * {num2});\n    std::cout << "{str}" << c.sum() << std::endl;\n    return 0;\n}'],peak:['#include <iostream>\n#include <vector>\n#include <numeric>\n\nclass {Cls} {\n    std::vector<int> values;\npublic:\n    explicit {Cls}(std::vector<int> v) : values(std::move(v)) {}\n    double mean() const {\n        int sum = std::accumulate(values.begin(), values.end(), 0);\n        return static_cast<double>(sum) / values.size();\n    }\n};\n\nint main() {\n    std::vector<int> data = {{num}, {num2}, {num3}, 100, 250};\n    {Cls} obj(data);\n    std::cout << "{str}" << std::endl;\n    std::cout << obj.mean() << std::endl;\n    return 0;\n}']},
  go:{beginner:['package main\n\nimport "fmt"\n\nfunc main() {\n    fmt.Println("{str}")\n    {var} := {num}\n}','{var} := {num}\n{var2} := "{str}"\nfmt.Println({var}, {var2})'],intermediate:['for i := 0; i < {num}; i++ {\n    fmt.Println(i * {num2})\n}','if {var} > {num} {\n    {var2} := {var} * {num2}\n    fmt.Println({var2})\n}','func {func}(n int) int {\n    return n * {num}\n}'],advanced:['items := []int{{num}, {num2}, {num3}}\nfor _, item := range items {\n    fmt.Println(item * {num})\n}','{var} := 0\nfor {var} < {num} {\n    {var} += {num2}\n    fmt.Println({var})\n}'],expert:['type {Cls} struct {\n    {var} int\n}\n\nfunc (c {Cls}) Get() int { return c.{var} }\n\nfunc main() {\n    obj := {Cls}{ {var}: {num} }\n    fmt.Println(obj.Get())\n}','result, err := {func}({num})\nif err != nil {\n    fmt.Println("{str}")\n}\nfmt.Println(result)'],master:['package main\n\nimport "fmt"\n\ntype {Cls} struct {\n    items []int\n}\n\nfunc (c *{Cls}) Add(x int) { c.items = append(c.items, x) }\nfunc (c *{Cls}) Sum() int {\n    total := 0\n    for _, v := range c.items { total += v }\n    return total\n}\n\nfunc main() {\n    c := &{Cls}{}\n    for i := 0; i < {num}; i++ { c.Add(i * {num2}) }\n    fmt.Println("{str}", c.Sum())\n}'],peak:['package main\n\nimport (\n    "fmt"\n    "math"\n)\n\ntype {Cls} struct {\n    values []int\n}\n\nfunc (c *{Cls}) Mean() float64 {\n    sum := 0\n    for _, v := range c.values { sum += v }\n    return float64(sum) / float64(len(c.values))\n}\n\nfunc main() {\n    data := []int{{num}, {num2}, {num3}, 100, 250}\n    obj := &{Cls}{values: data}\n    fmt.Println("{str}")\n    fmt.Println(obj.Mean())\n    fmt.Println(math.Sqrt(float64({num})))\n}']},
  rust:{beginner:['fn main() {\n    println!("{str}");\n    let {var} = {num};\n}','let {var} = {num};\nlet {var2} = "{str}";\nprintln!("{{}} {{}}", {var}, {var2});'],intermediate:['for i in 0..{num} {\n    println!("{{}}", i * {num2});\n}','if {var} > {num} {\n    let {var2} = {var} * {num2};\n    println!("{{}}", {var2});\n}','fn {func}(n: i32) -> i32 {\n    n * {num}\n}'],advanced:['let items = vec![{num}, {num2}, {num3}];\nfor item in &items {\n    println!("{{}}", item * {num});\n}','let mut {var} = 0;\nwhile {var} < {num} {\n    {var} += {num2};\n    println!("{{}}", {var});\n}'],expert:['struct {Cls} { {var}: i32 }\n\nimpl {Cls} {\n    fn get(&self) -> i32 { self.{var} }\n}\n\nlet obj = {Cls} { {var}: {num} };\nprintln!("{{}}", obj.get());','match {func}({num}) {\n    Ok(v) => println!("{{}}", v),\n    Err(_) => println!("{str}"),\n}'],master:['struct {Cls} { items: Vec<i32> }\n\nimpl {Cls} {\n    fn new() -> Self { Self { items: Vec::new() } }\n    fn add(&mut self, x: i32) { self.items.push(x); }\n    fn sum(&self) -> i32 { self.items.iter().sum() }\n}\n\nfn main() {\n    let mut c = {Cls}::new();\n    for i in 0..{num} { c.add(i * {num2}); }\n    println!("{str} {{}}", c.sum());\n}'],peak:['struct {Cls} { values: Vec<i32> }\n\nimpl {Cls} {\n    fn new(values: Vec<i32>) -> Self { Self { values } }\n    fn mean(&self) -> f64 {\n        self.values.iter().sum::<i32>() as f64 / self.values.len() as f64\n    }\n}\n\nfn main() {\n    let data = vec![{num}, {num2}, {num3}, 100, 250];\n    let obj = {Cls}::new(data);\n    println!("{str}");\n    println!("{{}}", obj.mean());\n}']},
  ruby:{beginner:['puts "{str}"  # {comment}\n{var} = {num}','{var} = {num}\n{var2} = "{str}"\nputs "#{{ {var} }} #{{ {var2} }}"'],intermediate:['{num}.times do |i|\n  puts i * {num2}\nend','if {var} > {num}\n  {var2} = {var} * {num2}\n  puts {var2}\nend','def {func}(n)\n  n * {num}\nend\n\nputs {func}({num2})'],advanced:['items = [{num}, {num2}, {num3}]\nitems.each do |item|\n  puts item * {num}\nend','{var} = (0...{num}).map { |i| i * {num2} }\nputs "{str} #{{ {var}.sum }}"'],expert:['class {Cls}\n  def initialize({var})\n    @{var} = {var}\n  end\n  def get\n    @{var}\n  end\nend\n\nobj = {Cls}.new({num})\nputs obj.get','begin\n  {var} = {num} / {num2}\n  puts {var}\nrescue ZeroDivisionError\n  puts "{str}"\nend'],master:['class {Cls}\n  def initialize\n    @items = []\n  end\n  def add(item)\n    @items << item\n  end\n  def sum\n    @items.sum\n  end\nend\n\nc = {Cls}.new\n{num}.times {{ |i| c.add(i * {num2}) }}\nputs "{str} #{{ c.sum }}"'],peak:['class {Cls}\n  attr_reader :values\n  def initialize(values)\n    @values = values\n  end\n  def mean\n    values.sum.to_f / values.length\n  end\nend\n\ndata = [{num}, {num2}, {num3}, 100, 250]\nobj = {Cls}.new(data)\nputs "{str}"\nputs obj.mean']},
  matlab:{beginner:['disp("{str}")  % {comment}\n{var} = {num};','{var} = {num};\n{var2} = "{str}";\ndisp({var})'],intermediate:['for i = 1:{num}\n    disp(i * {num2})\nend','if {var} > {num}\n    {var2} = {var} * {num2};\nend','function y = {func}(x)\n    y = x * {num};\nend'],advanced:['items = [{num}, {num2}, {num3}];\nfor i = 1:length(items)\n    disp(items(i) * {num})\nend','{var} = 0;\nwhile {var} < {num}\n    {var} = {var} + {num2};\n    disp({var})\nend'],expert:['classdef {Cls}\n    properties\n        {var}\n    end\n    methods\n        function obj = {Cls}(v)\n            obj.{var} = v;\n        end\n    end\nend','try\n    {var} = {num} / {num2};\n    disp({var})\ncatch\n    disp("{str}")\nend'],master:['classdef {Cls}\n    properties\n        items = []\n    end\n    methods\n        function add(obj, item)\n            obj.items(end+1) = item;\n        end\n        function r = total(obj)\n            r = sum(obj.items);\n        end\n    end\nend\n\nc = {Cls}();\nfor i = 1:{num}\n    c.add(i * {num2});\nend\ndisp("{str}")\ndisp(c.total())'],peak:['classdef {Cls}\n    properties\n        values\n    end\n    methods\n        function obj = {Cls}(v)\n            obj.values = v;\n        end\n        function m = mean(obj)\n            m = sum(obj.values) / length(obj.values);\n        end\n    end\nend\n\ndata = [{num}, {num2}, {num3}, 100, 250];\nobj = {Cls}(data);\ndisp("{str}")\ndisp(obj.mean())']},
  html:{beginner:['<h1>{str}</h1>\n<p>Value: {num}</p>','<div class="{var}">\n  <p>{str}</p>\n</div>'],intermediate:['<div class="container">\n  <h1>{str}</h1>\n  <p>This is my first page.</p>\n</div>','<ul class="{var}">\n  <li>Item {num}</li>\n  <li>Item {num2}</li>\n</ul>','<a href="/{var}" class="link">{str}</a>'],advanced:['<form action="/{var}" method="POST">\n  <label for="{var}">Name:</label>\n  <input type="text" id="{var}" required>\n  <button type="submit">{str}</button>\n</form>','<nav class="{var}">\n  <a href="/home">Home</a>\n  <a href="/about">About</a>\n  <a href="/{var2}">{str}</a>\n</nav>'],expert:['<!DOCTYPE html>\n<html lang="en">\n<head>\n  <meta charset="UTF-8">\n  <title>{str}</title>\n</head>\n<body>\n  <header class="{var}">\n    <h1>Welcome</h1>\n  </header>\n  <main>\n    <p>Value: {num}</p>\n  </main>\n</body>\n</html>','<section class="{var}">\n  <h2>{str}</h2>\n  <ul>\n    <li>Item {num}</li>\n    <li>Item {num2}</li>\n  </ul>\n</section>'],master:['<!DOCTYPE html>\n<html lang="en">\n<head>\n  <meta charset="UTF-8">\n  <title>{str}</title>\n</head>\n<body>\n  <header class="{var}">\n    <nav>\n      <a href="/">Home</a>\n      <a href="/about">About</a>\n    </nav>\n  </header>\n  <main>\n    <h1>{str}</h1>\n    <p>Welcome</p>\n  </main>\n</body>\n</html>'],peak:['<!DOCTYPE html>\n<html lang="en">\n<head>\n  <meta charset="UTF-8">\n  <title>{str}</title>\n</head>\n<body>\n  <header class="site-header">\n    <div class="logo">{var}</div>\n    <nav><a href="/">Home</a><a href="/about">About</a></nav>\n  </header>\n  <main class="content">\n    <section class="hero">\n      <h1>{str}</h1>\n      <button class="btn-primary">Get Started</button>\n    </section>\n  </main>\n</body>\n</html>']},
  css:{beginner:['body {\n  color: #{num}{num2}{num3};\n  background: #{num}{num2}{num3};\n}','.{var} {\n  margin: {num}px;\n  padding: {num2}px;\n}'],intermediate:['.{var} {\n  display: flex;\n  justify-content: center;\n  padding: {num}px;\n}','.{var} {\n  font-size: {num}px;\n  color: #{num}{num2}{num3};\n}','.{var}:hover {\n  color: #{num}{num2}{num3};\n  transition: color {num}ms ease;\n}'],advanced:['.{var} {\n  display: grid;\n  grid-template-columns: repeat({num}, 1fr);\n  gap: {num2}px;\n}','.{var} {\n  position: relative;\n  width: {num}px;\n  height: {num2}px;\n}','@media (max-width: {num}px) {\n  .{var} {\n    flex-direction: column;\n  }\n}'],expert:['.{var} {\n  background: linear-gradient(135deg, #{num}{num2}{num3}, #{num2}{num3}{num});\n  color: white;\n  padding: {num}px {num2}px;\n  border-radius: {num3}px;\n  cursor: pointer;\n}\n\n.{var}:hover {\n  transform: translateY(-2px);\n}','.{var} {\n  display: flex;\n  align-items: center;\n  gap: {num}px;\n  border: 1px solid #{num}{num2}{num3};\n  border-radius: {num3}px;\n}'],master:[':root {\n  --primary: #{num}{num2}{num3};\n  --space: {num2}px;\n}\n\n.{var} {\n  display: grid;\n  grid-template-columns: repeat(auto-fit, minmax({num3}px, 1fr));\n  gap: var(--space);\n  padding: var(--space);\n  background: var(--primary);\n}'],peak:[':root {\n  --primary: #{num}{num2}{num3};\n  --radius: {num}px;\n}\n\n.{var} {\n  display: flex;\n  flex-direction: column;\n  gap: var(--radius);\n  padding: var(--radius);\n  background: var(--primary);\n  border-radius: var(--radius);\n  box-shadow: 0 {num2}px {num3}px rgba(0, 0, 0, 0.1);\n}\n\n@media (max-width: 768px) {\n  .{var} {\n    padding: {num}px;\n  }\n}']},
  sql:{beginner:['SELECT * FROM {var};\nWHERE id = {num};','SELECT {var}, {var2} FROM {var};\nLIMIT {num};'],intermediate:['SELECT * FROM {var}\nWHERE {var2} > {num}\nORDER BY {var2} DESC;','INSERT INTO {var} ({var}, {var2})\nVALUES ({num}, "{str}");','UPDATE {var}\nSET {var2} = {num}\nWHERE id = {num2};'],advanced:['SELECT {var}, COUNT(*) AS total\nFROM {var2}\nGROUP BY {var}\nHAVING COUNT(*) > {num};','SELECT * FROM {var}\nWHERE {var2} BETWEEN {num} AND {num2};','DELETE FROM {var}\nWHERE {var2} < {num};'],expert:['SELECT u.{var}, o.{var2}\nFROM users u\nJOIN orders o ON u.id = o.user_id\nWHERE o.total > {num}\nORDER BY o.total DESC;','SELECT {var}, SUM({var2}) AS total\nFROM {var}\nGROUP BY {var}\nORDER BY total DESC\nLIMIT {num};'],master:['WITH stats AS (\n  SELECT {var}, COUNT(*) AS cnt\n  FROM {var2}\n  GROUP BY {var}\n)\nSELECT s.{var}, s.cnt\nFROM stats s\nWHERE s.cnt > {num2};'],peak:["WITH monthly AS (\n  SELECT DATE_TRUNC('month', created_at) AS month, SUM(amount) AS revenue\n  FROM orders\n  GROUP BY month\n)\nSELECT * FROM monthly\nORDER BY revenue DESC\nLIMIT {num};"]},
  bash:{beginner:['echo "{str}"\n{var}={num}','{var}={num}\n{var2}="{str}"\necho "${{ {var} }} ${{ {var2} }}"'],intermediate:['for i in {{1..{num}}}}; do\n  echo $((i * {num2}))\ndone','if [ ${var} -gt {num} ]; then\n  echo "{str}"\nfi','{func}() {\n  echo $(($1 * {num}))\n}'],advanced:['{var}=({num} {num2} {num3})\nfor item in "${{{var}[@]}}"; do\n  echo $((item * {num}))\ndone','while [ ${var} -lt {num} ]; do\n  {var}=$(({var} + {num2}))\n  echo ${var}\ndone'],expert:['#!/bin/bash\n\n{func}() {{\n  local n=$1\n  echo $((n * {num}))\n}}\n\nresult=$({func} {num2})\necho "{str} $result"','if [ -f "$1" ]; then\n  wc -l "$1"\nelse\n  echo "{str}"\nfi'],master:['#!/bin/bash\n\nset -e\n\n{var}=0\nfor i in {{1..{num}}}}; do\n  {var}=$(({var} + i * {num2}))\ndone\n\necho "{str} ${var}"\nexit 0'],peak:['#!/bin/bash\n\nset -euo pipefail\n\n{func}() {{\n  local count=0\n  while IFS= read -r line; do\n    if [[ "$line" == *"{str}"* ]]; then\n      count=$((count + 1))\n    fi\n  done < "$1"\n  echo "$count"\n}}\n\n{var}=$({func} "$1")\necho "{str} ${var}"']}
};
const TOTAL_PROMPTS = 5000;
const PAIRS = [];
for (const l of LANGUAGES) for (const lv of LEVELS) PAIRS.push({lang:l.id,level:lv.id});
const COUNTS = PAIRS.map((_,i) => Math.floor(TOTAL_PROMPTS/PAIRS.length) + (i < TOTAL_PROMPTS%PAIRS.length ? 1 : 0));
function hashStr(s){let h=2166136261;for(let i=0;i<s.length;i++){h^=s.charCodeAt(i);h=Math.imul(h,16777619);}return h>>>0;}
function mulberry32(a){return function(){a|=0;a=a+0x6D2B79F5|0;let t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296;};}
function getTemplates(lang,level){const t=TPL[lang];if(!t)return['// '+lang];if(t[level])return t[level];const order=['beginner','intermediate','advanced','expert','master','peak'];const idx=order.indexOf(level);for(let i=idx-1;i>=0;i--)if(t[order[i]])return t[order[i]];return t.beginner||['// nothing'];}
function fillTemplate(tmpl,rng){const cache={};return tmpl.replace(/\{(\w+)\}/g,(m,key)=>{if(cache[key]===undefined){const pool=F[key]||['x'];cache[key]=pool[Math.floor(rng()*pool.length)];}return cache[key];});}
function generatePrompt(lang,level,subIndex){const t=getTemplates(lang,level);const tmpl=t[subIndex%t.length];const rng=mulberry32(hashStr(lang+'|'+level+'|'+subIndex));return fillTemplate(tmpl,rng);}
function pairIndexOf(lang,level){return PAIRS.findIndex(p=>p.lang===lang&&p.level===level);}
function randomPromptInPair(lang,level){const pi=pairIndexOf(lang,level);const c=COUNTS[pi]||1;const si=Math.floor(Math.random()*c);const gi=COUNTS.slice(0,pi).reduce((a,b)=>a+b,0)+si;return{lang,level,subIndex:si,globalIdx:gi,text:generatePrompt(lang,level,si)};}
const RULES = {
  python:[['t-comment',/#[^\n]*/y],['t-string',/f?"(?:\\.|[^"\\\n])*"|f?'(?:\\.|[^'\\\n])*'/y],['t-keyword',/\b(?:def|return|if|elif|else|for|while|in|not|and|or|is|import|from|as|class|try|except|finally|with|lambda|True|False|None|pass|break|continue|yield|async|await|global|nonlocal|raise|del|assert)\b/y],['t-number',/\b\d+(?:\.\d+)?\b/y],['t-function',/\b[a-zA-Z_]\w*(?=\s*\()/y],['t-operator',/[+\-*/%=<>!&|^~]+/y],['t-punctuation',/[()[\]{},.:;]/y]],
  javascript:[['t-comment',/\/\/[^\n]*|\/\*[\s\S]*?\*\//y],['t-string',/`(?:\\.|[^`\\])*`|"(?:\\.|[^"\\])*"|'(?:\\.|[^'\\])*'/y],['t-keyword',/\b(?:const|let|var|function|return|if|else|for|while|class|new|import|export|from|as|default|async|await|try|catch|finally|throw|typeof|in|of|true|false|null|undefined|this|super|extends|switch|case|break|continue|yield)\b/y],['t-number',/\b\d+(?:\.\d+)?\b/y],['t-function',/\b[a-zA-Z_$]\w*(?=\s*\()/y],['t-operator',/[+\-*/%=<>!&|^~?]+/y],['t-punctuation',/[()[\]{},.:;]/y]],
  typescript:[['t-comment',/\/\/[^\n]*|\/\*[\s\S]*?\*\//y],['t-string',/`(?:\\.|[^`\\])*`|"(?:\\.|[^"\\])*"|'(?:\\.|[^'\\])*'/y],['t-keyword',/\b(?:const|let|var|function|return|if|else|for|while|class|new|import|export|from|as|default|async|await|try|catch|finally|throw|typeof|in|of|true|false|null|undefined|this|super|extends|interface|type|implements|private|public|protected|readonly|number|string|boolean|Promise|T)\b/y],['t-number',/\b\d+(?:\.\d+)?\b/y],['t-function',/\b[a-zA-Z_$]\w*(?=\s*\()/y],['t-operator',/[+\-*/%=<>!&|^~?]+/y],['t-punctuation',/[()[\]{},.:;]/y]],
  java:[['t-comment',/\/\/[^\n]*|\/\*[\s\S]*?\*\//y],['t-string',/"(?:\\.|[^"\\])*"/y],['t-keyword',/\b(?:public|private|protected|class|interface|extends|implements|static|final|void|int|long|double|float|boolean|char|String|if|else|for|while|return|new|import|package|try|catch|finally|throw|throws|this|super|null|true|false|List|ArrayList|Map|HashMap|Arrays|Collections)\b/y],['t-number',/\b\d+(?:\.\d+)?\b/y],['t-function',/\b[a-zA-Z_]\w*(?=\s*\()/y],['t-operator',/[+\-*/%=<>!&|^~]+/y],['t-punctuation',/[()[\]{},.:;]/y]],
  cpp:[['t-comment',/\/\/[^\n]*|\/\*[\s\S]*?\*\//y],['t-string',/"(?:\\.|[^"\\])*"/y],['t-keyword',/\b(?:include|int|float|double|char|void|bool|class|struct|public|private|protected|static|const|return|if|else|for|while|new|delete|try|catch|throw|using|namespace|std|vector|nullptr|true|false)\b/y],['t-number',/\b\d+(?:\.\d+)?\b/y],['t-function',/\b[a-zA-Z_]\w*(?=\s*\()/y],['t-operator',/[+\-*/%=<>!&|^~]+/y],['t-punctuation',/[()[\]{},.:;#<>]/y]],
  go:[['t-comment',/\/\/[^\n]*|\/\*[\s\S]*?\*\//y],['t-string',/"(?:\\.|[^"\\])*"|`[^`]*`/y],['t-keyword',/\b(?:package|import|func|var|const|type|struct|interface|map|chan|go|defer|return|if|else|for|range|switch|case|default|break|continue|make|new|nil|true|false|int|string|float64|bool|byte)\b/y],['t-number',/\b\d+(?:\.\d+)?\b/y],['t-function',/\b[a-zA-Z_]\w*(?=\s*\()/y],['t-operator',/[+\-*/%=<>!&|^~:=]+/y],['t-punctuation',/[()[\]{},.:;]/y]],
  rust:[['t-comment',/\/\/[^\n]*|\/\*[\s\S]*?\*\//y],['t-string',/"(?:\\.|[^"\\])*"/y],['t-keyword',/\b(?:fn|let|mut|const|struct|enum|impl|trait|pub|use|mod|return|if|else|for|while|loop|match|break|continue|as|in|where|self|Self|true|false|Some|None|Ok|Err|Vec|String|i32|i64|f64|bool)\b/y],['t-number',/\b\d+(?:\.\d+)?\b/y],['t-function',/\b[a-zA-Z_]\w*(?=\s*[\(<])/y],['t-operator',/[+\-*/%=<>!&|^~]+/y],['t-punctuation',/[()[\]{},.:;]/y]],
  ruby:[['t-comment',/#[^\n]*/y],['t-string',/"(?:\\.|[^"\\])*"|'(?:\\.|[^'\\])*'/y],['t-keyword',/\b(?:def|end|class|module|if|elsif|else|unless|while|until|for|in|do|return|yield|begin|rescue|ensure|raise|require|include|extend|attr_reader|attr_accessor|true|false|nil|self)\b/y],['t-number',/\b\d+(?:\.\d+)?\b/y],['t-function',/\b[a-zA-Z_]\w*[?!]?(?=\s*[\(])/y],['t-operator',/[+\-*/%=<>!&|^~]+/y],['t-punctuation',/[()[\]{},.:;]/y]],
  matlab:[['t-comment',/%[^\n]*/y],['t-string',/"(?:\\.|[^"\\])*"|'(?:\\.|[^'\\])*'/y],['t-keyword',/\b(?:function|end|if|elseif|else|for|while|switch|case|otherwise|try|catch|return|break|continue|classdef|properties|methods|global|persistent)\b/y],['t-number',/\b\d+(?:\.\d+)?\b/y],['t-function',/\b[a-zA-Z_]\w*(?=\s*\()/y],['t-operator',/[+\-*/\\^=<>~&|.]+/y],['t-punctuation',/[()[\]{},.:;]/y]],
  html:[['t-comment',/<!--[\s\S]*?-->/y],['t-string',/"[^"\n]*"|'[^'\n]*'/y],['t-tag',/<\/?[a-zA-Z!][a-zA-Z0-9-]*|\/?>/y],['t-property',/\b[a-zA-Z-]+(?==)/y]],
  css:[['t-comment',/\/\*[\s\S]*?\*\//y],['t-string',/"[^"\n]*"|'[^'\n]*'/y],['t-number',/#[0-9a-fA-F]{3,8}\b|\b\d+(?:\.\d+)?[a-z%]*\b/y],['t-function',/\b[a-z-]+(?=\s*:)/y],['t-punctuation',/[{}:;,.]/y]],
  sql:[['t-comment',/--[^\n]*|\/\*[\s\S]*?\*\//y],['t-string',/"(?:[^"\\]|\\.)*"|'(?:[^'\\]|\\.)*'/y],['t-keyword',/\b(?:SELECT|FROM|WHERE|INSERT|INTO|VALUES|UPDATE|SET|DELETE|ORDER|BY|GROUP|HAVING|LIMIT|JOIN|LEFT|RIGHT|INNER|OUTER|ON|AS|AND|OR|NOT|NULL|IS|IN|BETWEEN|LIKE|ASC|DESC|COUNT|SUM|AVG|MIN|MAX|DISTINCT|WITH|CASE|WHEN|THEN|ELSE|END|RANK|OVER|PARTITION|DATE_TRUNC|NOW|INTERVAL)\b/iy],['t-number',/\b\d+(?:\.\d+)?\b/y],['t-function',/\b[a-zA-Z_]\w*(?=\s*\()/y],['t-operator',/[+\-*/%=<>!]+/y],['t-punctuation',/[(),.;]/y]],
  bash:[['t-comment',/#[^\n]*/y],['t-string',/"(?:\\.|[^"\\])*"|'(?:\\.|[^'\\])*'/y],['t-keyword',/\b(?:if|then|else|elif|fi|for|in|do|done|while|until|case|esac|function|echo|local|return|exit|read|set|unset|export)\b/y],['t-number',/\b\d+\b/y],['t-function',/\b[a-zA-Z_]\w*(?=\s*\(\s*\))/y],['t-operator',/[+\-*/%=<>!&|]+/y],['t-punctuation',/[()[\]{},.:;]/y]]
};
function tokenize(code,lang){const rules=RULES[lang]||[];const tokens=[];let plain='';let i=0;while(i<code.length){let matched=false;for(const [type,base] of rules){const re=new RegExp(base.source,'y');re.lastIndex=i;const m=re.exec(code);if(m&&m.index===i&&m[0].length>0){if(plain){tokens.push({text:plain,type:'t-plain'});plain='';}tokens.push({text:m[0],type});i+=m[0].length;matched=true;break;}}if(!matched){plain+=code[i];i++;}}if(plain)tokens.push({text:plain,type:'t-plain'});return tokens;}
function stripComments(code, lang){
  let s = code;
  switch(lang){
    case 'python': case 'ruby': case 'bash': s = s.replace(/#[^\n]*/g, ''); break;
    case 'javascript': case 'typescript': case 'java': case 'cpp': case 'go': case 'rust': s = s.replace(/\/\/[^\n]*/g, '').replace(/\/\*[\s\S]*?\*\//g, ''); break;
    case 'matlab': s = s.replace(/%[^\n]*/g, ''); break;
    case 'sql': s = s.replace(/--[^\n]*/g, '').replace(/\/\*[\s\S]*?\*\//g, ''); break;
    case 'html': s = s.replace(/<!--[\s\S]*?-->/g, ''); break;
    case 'css': s = s.replace(/\/\*[\s\S]*?\*\//g, ''); break;
  }
  return s;
}
function explainCode(code, lang){
  const lines = code.split('\n');
  const breakdown = [];
  for (let i = 0; i < lines.length; i++){
    const raw = lines[i]; const trimmed = raw.trim(); if (!trimmed) continue;
    const expl = explainLine(trimmed, lang, raw);
    if (expl) breakdown.push({ lineNum: i + 1, code: raw, expl });
  }
  const constructs = [];
  const strippedCode = stripComments(code, lang);
  const tests = [
    [/\b(def|function|func|fn)\s+\w+|\w+\s*=\s*\([^)]*\)\s*=>|async function/, 'functions'],
    [/\b(for|while)\s*[\(\w]/, 'loops'],
    [/\bif\s*[\( ]/, 'conditionals'],
    [/\b(class|struct)\s+\w+/, 'classes'],
    [/\b(import|from|require|use)\s+/, 'imports'],
    [/\b(try|catch|except)\b/, 'error handling'],
    [/\breturn\b/, 'return values'],
    [/\bprint\s*\(|console\.log|System\.out\.println|fmt\.Println|\bputs\s|^\s*echo |\bdisp\s*\(/m, 'output statements'],
    [/\b(SELECT|INSERT|UPDATE|DELETE)\b/i, 'SQL queries'],
    [/<[a-z][^>]*>/i, 'HTML elements'],
    [/\{[^}]*:[^}]*;/, 'CSS rules']
  ];
  for (const [re, name] of tests) if (re.test(strippedCode)) constructs.push(name);
  const charCount = code.length;
  const lineCount = breakdown.length;
  let difficulty = 'simple';
  if (charCount > 250 || constructs.length >= 3) difficulty = 'moderate';
  if (charCount > 500 || constructs.length >= 4) difficulty = 'advanced';
  if (charCount > 900) difficulty = 'complex';
  const langN = (LANGUAGES.find(l => l.id === lang) || {}).name || lang;
  let summary;
  if (constructs.length === 0) summary = `This is a short ${langN} snippet — mostly simple statements. It shows basic syntax without any special programming structures.`;
  else if (constructs.length === 1) summary = `This ${langN} snippet focuses on ${constructs[0]}. It's a good example of a single concept in action.`;
  else summary = `This ${langN} snippet combines ${constructs.slice(0, -1).join(', ')} and ${constructs[constructs.length - 1]} to build its logic. Each piece plays a role.`;
  summary += ` Overall, it's a ${difficulty} example (${charCount} characters across ${lineCount} meaningful lines).`;
  return { summary, breakdown, constructs, difficulty };
}
function explainLine(line, lang, raw){
  if (/^#/.test(line) && !['html','css','sql'].includes(lang)) return 'A comment — the computer ignores this. A note for humans reading the code.';
  if (/^\/\//.test(line) || /^\/\*/.test(line)) return 'A comment — ignored by the computer, useful for readers.';
  if (/^%/.test(line) && lang==='matlab') return 'A MATLAB comment — ignored by the computer.';
  if (/^--/.test(line) && lang === 'sql') return 'A SQL comment — not executed, just a note.';
  if (/\bprint\s*\(|console\.log|System\.out\.println|fmt\.Println|^\s*puts |^\s*echo |^\s*disp\s*\(/.test(line)) return 'Prints a message or value to the screen so you can see the result.';
  if (/^(def|function|func|fn)\s+\w+/.test(line) || /^async\s+function\s+\w+/.test(line)) return 'Defines a function — a named block of code you can reuse by calling its name later.';
  if (/^\w+\s*=\s*\([^)]*\)\s*=>/.test(line)) return 'Defines an arrow function — a compact way to write a reusable block of code.';
  if (/^class\s+\w+/.test(line) || /^struct\s+\w+/.test(line) || /^classdef\s+\w+/.test(line)) return 'Defines a class or struct — a blueprint for creating objects with shared behavior.';
  if (/^for\s*\(/.test(line) || /^for \w+ in/.test(line) || /^for \w+ :=/.test(line) || /^for i in/.test(line) || /^for i =/.test(line)) return 'Starts a for loop — repeats the block below for each item or count.';
  if (/^while\s*\(/.test(line) || /^while \w+/.test(line)) return 'Starts a while loop — repeats until the condition becomes false.';
  if (/^if\s*\(/.test(line) || /^if /.test(line)) return 'A conditional check — the block below only runs when this is true.';
  if (/^}?\s*else if/.test(line) || /^}?\s*else\s*[{:]/.test(line) || /^}?\s*else\b/.test(line) || /^\s*elseif/.test(line)) return 'Runs only if the earlier condition(s) were false — the fallback path.';
  if (/^return /.test(line)) return 'Returns a value from this function back to whoever called it. Execution stops here.';
  if (/^(import|from|require|use|include)\s/.test(line) || /^#include/.test(line)) return 'Brings in outside code — a library or module — so we can use it here.';
  if (/^try\b/.test(line)) return 'Starts an error-handling block — if the code below fails, we catch it gracefully.';
  if (/^(catch|except)\b/.test(line) || /^rescue\b/.test(line)) return 'Handles errors that happened in the try block.';
  if (/^finally\b/.test(line)) return 'Runs whether or not an error occurred — useful for cleanup.';
  if (/^(let|const|var|int|float|double|bool|string|char|List|ArrayList|Map)\s+\w+/.test(line) || /^\w+\s*:=\s*/.test(line)) return 'Declares a variable — a named container that stores a value for later use.';
  if (/^\w+\s*=\s*/.test(line) && !/==/.test(line)) return 'Assigns a value to a variable — stores something under this name.';
  if (/^<[a-zA-Z!]/.test(line)) return 'An HTML element — the basic building block of web pages.';
  if (/^<\//.test(line)) return 'Closes an HTML element — marks where the element ends.';
  if (/^[.#]?\w[\w-]*\s*\{/.test(line)) return 'A CSS rule — targets HTML elements and applies the styles inside.';
  if (/^[\w-]+\s*:/.test(line) && /;/.test(line)) return 'A CSS property — sets one aspect of style (color, size, spacing, etc.).';
  if (/^@media/.test(line)) return 'A media query — applies the styles inside only on certain screen sizes.';
  if (/^SELECT\b/i.test(line)) return 'A SELECT query — reads data from a database table.';
  if (/^INSERT\b/i.test(line)) return 'An INSERT statement — adds new rows to a table.';
  if (/^UPDATE\b/i.test(line)) return 'An UPDATE statement — modifies existing data in a table.';
  if (/^DELETE\b/i.test(line)) return 'A DELETE statement — removes rows matching a condition.';
  if (/^FROM\b/i.test(line)) return 'Specifies which table to read from.';
  if (/^WHERE\b/i.test(line)) return 'Filters the results — only rows matching this condition are returned.';
  if (/^ORDER BY\b/i.test(line)) return 'Sorts the results (ascending by default, or descending with DESC).';
  if (/^GROUP BY\b/i.test(line)) return 'Groups rows with the same values together — useful with aggregates like COUNT or SUM.';
  if (/^JOIN\b/i.test(line)) return 'Combines rows from two tables based on a related column.';
  if (/^WITH\b/i.test(line)) return 'Starts a common-table-expression — a named temporary result you can reuse below.';
  if (/^[})]/.test(line) || /^end$/.test(line)) return 'Closes the block above — marks the end of that block.';
  return null;
}
const LESSON_TOPICS = [
  {id:'intro',title:'Introduction',level:'beginner',desc:'Meet {lang} — what it is and why people use it.'},
  {id:'hello',title:'Hello, World!',level:'beginner',desc:'Your very first program in {lang}.'},
  {id:'comments',title:'Comments',level:'beginner',desc:'Leaving notes in code that the computer ignores.'},
  {id:'variables',title:'Variables',level:'beginner',desc:'Storing values in named containers.'},
  {id:'strings',title:'Strings',level:'beginner',desc:'Working with text.'},
  {id:'numbers',title:'Numbers',level:'beginner',desc:'Integers, decimals and math.'},
  {id:'booleans',title:'Booleans',level:'beginner',desc:'True and false values.'},
  {id:'operators',title:'Operators',level:'beginner',desc:'Doing math and comparing values.'},
  {id:'if',title:'If Statements',level:'beginner',desc:'Making decisions in code.'},
  {id:'else',title:'Else & Else-If',level:'beginner',desc:'Handling alternate paths.'},
  {id:'loops',title:'Loops',level:'intermediate',desc:'Repeating actions automatically.'},
  {id:'functions',title:'Functions',level:'intermediate',desc:'Reusable blocks of code.'},
  {id:'params',title:'Parameters',level:'intermediate',desc:'Passing information into functions.'},
  {id:'return',title:'Return Values',level:'intermediate',desc:'Getting results back from functions.'},
  {id:'arrays',title:'Arrays & Lists',level:'intermediate',desc:'Storing collections of values.'},
  {id:'objects',title:'Objects & Maps',level:'intermediate',desc:'Key-value data stores.'},
  {id:'scope',title:'Scope',level:'intermediate',desc:'Where variables live.'},
  {id:'classes',title:'Classes',level:'advanced',desc:'Blueprints for creating objects.'},
  {id:'methods',title:'Methods',level:'advanced',desc:'Actions that objects can perform.'},
  {id:'constructors',title:'Constructors',level:'advanced',desc:'Setting up objects when they are created.'},
  {id:'inheritance',title:'Inheritance',level:'advanced',desc:'Reusing behavior between classes.'},
  {id:'errors',title:'Error Handling',level:'advanced',desc:'Managing mistakes gracefully.'},
  {id:'imports',title:'Imports',level:'advanced',desc:'Using outside code in your project.'},
  {id:'files',title:'File I/O',level:'advanced',desc:'Reading from and writing to files.'},
  {id:'recursion',title:'Recursion',level:'expert',desc:'Functions that call themselves.'},
  {id:'async',title:'Async Programming',level:'expert',desc:'Handling work that takes time.'},
  {id:'types',title:'Types & Generics',level:'expert',desc:'Working safely with different data.'},
  {id:'json',title:'JSON',level:'expert',desc:'Structured data that everyone understands.'},
  {id:'testing',title:'Testing',level:'expert',desc:'Making sure your code works.'},
  {id:'debugging',title:'Debugging',level:'expert',desc:'Finding and fixing problems.'},
  {id:'regex',title:'Regular Expressions',level:'master',desc:'Powerful pattern matching for text.'},
  {id:'generators',title:'Generators',level:'master',desc:'Producing values on demand.'},
  {id:'closures',title:'Closures',level:'master',desc:'Functions that remember their environment.'},
  {id:'higher',title:'Higher-Order Functions',level:'master',desc:'Functions that take or return functions.'},
  {id:'immutability',title:'Immutability',level:'master',desc:'Avoiding accidental changes.'},
  {id:'design',title:'Design Patterns',level:'master',desc:'Reusable solutions to common problems.'},
  {id:'performance',title:'Performance',level:'peak',desc:'Making code run faster.'},
  {id:'concurrency',title:'Concurrency',level:'peak',desc:'Doing many things at once.'},
  {id:'memory',title:'Memory Management',level:'peak',desc:'Understanding how memory works.'},
  {id:'architecture',title:'Architecture',level:'peak',desc:'Structuring large programs.'},
  {id:'refactoring',title:'Refactoring',level:'peak',desc:'Improving code without changing behavior.'},
  {id:'api',title:'APIs',level:'expert',desc:'Talking to other services over the web.'},
  {id:'network',title:'Networking',level:'advanced',desc:'How programs talk to each other.'},
  {id:'security',title:'Security Basics',level:'advanced',desc:'Writing code that keeps users safe.'},
  {id:'vcs',title:'Version Control',level:'intermediate',desc:'Tracking changes over time.'},
  {id:'deploy',title:'Deployment',level:'advanced',desc:'Putting your code on the internet.'},
  {id:'databases',title:'Databases',level:'advanced',desc:'Storing data for real applications.'},
  {id:'cli',title:'Command Line',level:'intermediate',desc:'Using the terminal like a pro.'},
  {id:'idioms',title:'Idiomatic Code',level:'master',desc:'Writing code the way the community expects.'},
  {id:'next',title:'Next Steps',level:'beginner',desc:'Where to go after these lessons.'}
];
const LESSON_OVERRIDES = {
  python:{intro:'# Python is friendly and readable\n# It runs your code top to bottom\nprint("Welcome to Python!")',hello:'print("Hello, world!")',comments:'# This is a comment\nprint("Hello")',variables:'x = 5\nname = "Alice"\nprint(x, name)',strings:'name = "Alice"\ngreeting = "Hello, " + name\nprint(greeting)',numbers:'x = 10\ny = 3.5\nprint(x + y)',booleans:'is_ready = True\nis_done = False\nprint(is_ready)',operators:'a = 5 + 3\nb = 10 - 2\nc = 4 * 2\nprint(a, b, c)',if:'age = 18\nif age >= 18:\n    print("adult")',else:'score = 75\nif score >= 90:\n    print("A")\nelse:\n    print("keep going")',next:'# Next: try loops and functions\nprint("You are ready!")'},
  javascript:{intro:'// JavaScript runs in your browser\n// It makes web pages interactive\nconsole.log("Welcome to JavaScript!");',hello:'console.log("Hello, world!");',comments:'// This is a comment\nconsole.log("Hello");',variables:'const x = 5;\nlet name = "Alice";\nconsole.log(x, name);',strings:'const name = "Alice";\nconst greeting = "Hello, " + name;\nconsole.log(greeting);',numbers:'const x = 10;\nconst y = 3.5;\nconsole.log(x + y);',booleans:'const isReady = true;\nconst isDone = false;\nconsole.log(isReady);',operators:'const a = 5 + 3;\nconst b = 10 - 2;\nconsole.log(a, b);',if:'const age = 18;\nif (age >= 18) {\n  console.log("adult");\n}',else:'const score = 75;\nif (score >= 90) {\n  console.log("A");\n} else {\n  console.log("keep going");\n}',next:'// Next: try loops and functions\nconsole.log("You are ready!");'},
  typescript:{intro:'// TypeScript adds types to JavaScript\n// It catches bugs before you run the code\nconst msg: string = "Welcome to TypeScript";\nconsole.log(msg);',hello:'console.log("Hello, world!");',comments:'// TypeScript comment\nconsole.log("Hello");',variables:'const x: number = 5;\nlet name: string = "Alice";\nconsole.log(x, name);',strings:'const greeting: string = "Hello, world";\nconsole.log(greeting);',numbers:'const x: number = 10;\nconst y: number = 3.5;\nconsole.log(x + y);',booleans:'const isReady: boolean = true;\nconsole.log(isReady);',operators:'const a: number = 5 + 3;\nconsole.log(a);',if:'const age: number = 18;\nif (age >= 18) {\n  console.log("adult");\n}',else:'const score: number = 75;\nif (score >= 90) {\n  console.log("A");\n} else {\n  console.log("keep going");\n}',next:'// Next: try interfaces and generics\nconsole.log("You are ready!");'},
  java:{intro:'// Java is structured and powerful\n// Used in Android and enterprise apps\nSystem.out.println("Welcome to Java!");',hello:'System.out.println("Hello, world!");',comments:'// A comment\nSystem.out.println("Hello");',variables:'int x = 5;\nString name = "Alice";\nSystem.out.println(x + " " + name);',strings:'String greeting = "Hello, world";\nSystem.out.println(greeting);',numbers:'int x = 10;\ndouble y = 3.5;\nSystem.out.println(x + y);',booleans:'boolean isReady = true;\nSystem.out.println(isReady);',operators:'int a = 5 + 3;\nint b = 10 - 2;\nSystem.out.println(a + " " + b);',if:'int age = 18;\nif (age >= 18) {\n    System.out.println("adult");\n}',else:'int score = 75;\nif (score >= 90) {\n    System.out.println("A");\n} else {\n    System.out.println("keep going");\n}',next:'// Next: try classes and objects\nSystem.out.println("You are ready!");'},
  cpp:{intro:'// C++ is fast and close to the machine\n// Games and systems rely on it\n#include <iostream>\n\nint main() {\n    std::cout << "Welcome to C++!" << std::endl;\n    return 0;\n}',hello:'#include <iostream>\n\nint main() {\n    std::cout << "Hello, world!" << std::endl;\n    return 0;\n}',comments:'// A comment\nstd::cout << "Hello" << std::endl;',variables:'int x = 5;\nstd::string name = "Alice";\nstd::cout << x << " " << name << std::endl;',strings:'std::string greeting = "Hello, world";\nstd::cout << greeting << std::endl;',numbers:'int x = 10;\ndouble y = 3.5;\nstd::cout << x + y << std::endl;',booleans:'bool isReady = true;\nstd::cout << isReady << std::endl;',operators:'int a = 5 + 3;\nint b = 10 - 2;\nstd::cout << a << " " << b << std::endl;',if:'int age = 18;\nif (age >= 18) {\n    std::cout << "adult" << std::endl;\n}',else:'int score = 75;\nif (score >= 90) {\n    std::cout << "A" << std::endl;\n} else {\n    std::cout << "keep going" << std::endl;\n}',next:'// Next: try classes and vectors\nstd::cout << "You are ready!" << std::endl;'},
  go:{intro:'// Go was made by Google\n// Simple, fast, great for servers\npackage main\n\nimport "fmt"\n\nfunc main() {\n    fmt.Println("Welcome to Go!")\n}',hello:'package main\n\nimport "fmt"\n\nfunc main() {\n    fmt.Println("Hello, world!")\n}',comments:'// A comment\nfmt.Println("Hello")',variables:'x := 5\nname := "Alice"\nfmt.Println(x, name)',strings:'greeting := "Hello, world"\nfmt.Println(greeting)',numbers:'x := 10\ny := 3.5\nfmt.Println(x + y)',booleans:'isReady := true\nfmt.Println(isReady)',operators:'a := 5 + 3\nb := 10 - 2\nfmt.Println(a, b)',if:'age := 18\nif age >= 18 {\n    fmt.Println("adult")\n}',else:'score := 75\nif score >= 90 {\n    fmt.Println("A")\n} else {\n    fmt.Println("keep going")\n}',next:'// Next: try structs and interfaces\nfmt.Println("You are ready!")'},
  rust:{intro:'// Rust has speed plus safety\n// Loved for systems programming\nfn main() {\n    println!("Welcome to Rust!");\n}',hello:'fn main() {\n    println!("Hello, world!");\n}',comments:'// A comment\nprintln!("Hello");',variables:'let x = 5;\nlet name = "Alice";\nprintln!("{} {}", x, name);',strings:'let greeting = "Hello, world";\nprintln!("{}", greeting);',numbers:'let x = 10;\nlet y = 3.5;\nprintln!("{}", x as f64 + y);',booleans:'let is_ready = true;\nprintln!("{}", is_ready);',operators:'let a = 5 + 3;\nlet b = 10 - 2;\nprintln!("{} {}", a, b);',if:'let age = 18;\nif age >= 18 {\n    println!("adult");\n}',else:'let score = 75;\nif score >= 90 {\n    println!("A");\n} else {\n    println!("keep going");\n}',next:'// Next: try structs and traits\nprintln!("You are ready!");'},
  ruby:{intro:'# Ruby is friendly and readable\n# Designed to make programmers happy\nputs "Welcome to Ruby!"',hello:'puts "Hello, world!"',comments:'# A comment\nputs "Hello"',variables:'x = 5\nname = "Alice"\nputs x, name',strings:'greeting = "Hello, world"\nputs greeting',numbers:'x = 10\ny = 3.5\nputs x + y',booleans:'is_ready = true\nputs is_ready',operators:'a = 5 + 3\nb = 10 - 2\nputs a, b',if:'age = 18\nif age >= 18\n  puts "adult"\nend',else:'score = 75\nif score >= 90\n  puts "A"\nelse\n  puts "keep going"\nend',next:'# Next: try classes and blocks\nputs "You are ready!"'},
  matlab:{intro:'% MATLAB is the language of engineers\n% Built for math, data, and plots\ndisp("Welcome to MATLAB!")',hello:'disp("Hello, world!")',comments:'% This is a comment\ndisp("Hello")',variables:'x = 5;\nname = "Alice";\ndisp(x)',strings:'name = "Alice";\ngreeting = "Hello, " + name;\ndisp(greeting)',numbers:'x = 10;\ny = 3.5;\ndisp(x + y)',booleans:'is_ready = true;\ndisp(is_ready)',operators:'a = 5 + 3;\nb = 10 - 2;\ndisp(a)\ndisp(b)',if:'age = 18;\nif age >= 18\n    disp("adult")\nend',else:'score = 75;\nif score >= 90\n    disp("A")\nelse\n    disp("keep going")\nend',next:'% Next: try functions and matrices\ndisp("You are ready!")'},
  html:{intro:'<!-- HTML is the skeleton of every web page -->\n<!-- It structures content on the web -->\n<h1>Welcome to HTML!</h1>',hello:'<h1>Hello, world!</h1>',comments:'<!-- A comment -->\n<h1>Hello</h1>',variables:'<div id="container">\n  <p>Hello</p>\n</div>',strings:'<p>Hello, world</p>',numbers:'<p>Count: 42</p>',booleans:'<input type="checkbox" checked>',operators:'<p>2 + 3 = 5</p>',if:'<!-- HTML has no if — that is CSS/JS -->\n<p>Structure only</p>',else:'<p>Else is for JS</p>',next:'<!-- Next: try CSS and JavaScript -->\n<p>You are ready!</p>'},
  css:{intro:'/* CSS controls how pages look */\n/* Colors, spacing, fonts */\nbody {\n  color: #333;\n}',hello:'body {\n  color: #333;\n}',comments:'/* A comment */\nbody {\n  margin: 0;\n}',variables:'.card {\n  padding: 20px;\n}',strings:'body::after {\n  content: "Hello";\n}',numbers:'.box {\n  width: 100px;\n  height: 200px;\n}',booleans:'.item {\n  display: block;\n}',operators:'.item {\n  width: calc(100% - 20px);\n}',if:'@media (max-width: 600px) {\n  body {\n    font-size: 14px;\n  }\n}',else:'/* CSS has no else — use @media */\nbody {\n  margin: 0;\n}',next:'/* Next: try grid and flexbox */\nbody {\n  padding: 20px;\n}'},
  sql:{intro:'-- SQL is the language of databases\n-- Store, query, and organize data\nSELECT "Welcome to SQL!" AS greeting;',hello:'SELECT "Hello, world!" AS greeting;',comments:'-- A comment\nSELECT 1;',variables:'SELECT id, name\nFROM users;',strings:"SELECT 'Hello, world' AS greeting;",numbers:'SELECT 42 AS answer;',booleans:'SELECT true AS is_active;',operators:'SELECT 5 + 3 AS sum;',if:'SELECT CASE WHEN age >= 18 THEN "adult" END\nFROM users;',else:'SELECT CASE WHEN score >= 90 THEN "A" ELSE "keep going" END\nFROM users;',next:'-- Next: try JOIN and GROUP BY\nSELECT "You are ready!" AS msg;'},
  bash:{intro:'#!/bin/bash\n# Bash is the language of the terminal\n# Automate your computer\necho "Welcome to Bash!"',hello:'echo "Hello, world!"',comments:'# A comment\necho "Hello"',variables:'x=5\nname="Alice"\necho "$x $name"',strings:'greeting="Hello, world"\necho "$greeting"',numbers:'x=10\ny=3\necho $((x + y))',booleans:'is_ready=true\necho $is_ready',operators:'a=$((5 + 3))\nb=$((10 - 2))\necho "$a $b"',if:'age=18\nif [ $age -ge 18 ]; then\n  echo "adult"\nfi',else:'score=75\nif [ $score -ge 90 ]; then\n  echo "A"\nelse\n  echo "keep going"\nfi',next:'# Next: try functions and loops\necho "You are ready!"'}
};
function langName(id){const l=LANGUAGES.find(x=>x.id===id);return l?l.name:id;}
function levelName(id){const l=LEVELS.find(x=>x.id===id);return l?l.name:id;}
function buildLessonsForLanguage(lang){
  return LESSON_TOPICS.map((topic,i)=>{
    let code;
    if (LESSON_OVERRIDES[lang] && LESSON_OVERRIDES[lang][topic.id]) code = LESSON_OVERRIDES[lang][topic.id];
    else {const pi=pairIndexOf(lang,topic.level);const c=COUNTS[pi];const seed=hashStr(lang+'-lesson-'+topic.id);const si=seed%c;code=generatePrompt(lang,topic.level,si);}
    return { index:i+1, topicId:topic.id, title:topic.title, desc:topic.desc.replace(/{lang}/g,langName(lang)), level:topic.level, code, explanation:explainCode(code,lang), lang };
  });
}
const INTRO_PROMPTS = {
  python:['print("Hello, world!")','print("My name is Python")','x = 5\nprint(x)','name = "Alice"\nprint(name)','print(2 + 3)'],
  javascript:['console.log("Hello, world!");','console.log("My name is JavaScript");','const x = 5;\nconsole.log(x);','const name = "Alice";\nconsole.log(name);','console.log(2 + 3);'],
  typescript:['console.log("Hello, world!");','console.log("I am TypeScript");','const x: number = 5;\nconsole.log(x);','const name: string = "Alice";\nconsole.log(name);','console.log(2 + 3);'],
  java:['System.out.println("Hello, world!");','System.out.println("I am Java");','int x = 5;\nSystem.out.println(x);','String name = "Alice";\nSystem.out.println(name);','System.out.println(2 + 3);'],
  cpp:['#include <iostream>\n\nint main() {\n    std::cout << "Hello, world!";\n    return 0;\n}','#include <iostream>\n\nint main() {\n    std::cout << "I am C++";\n    return 0;\n}','int x = 5;','std::string name = "Alice";','std::cout << 2 + 3;'],
  go:['package main\n\nimport "fmt"\n\nfunc main() {\n    fmt.Println("Hello, world!")\n}','package main\n\nimport "fmt"\n\nfunc main() {\n    fmt.Println("I am Go")\n}','x := 5\nfmt.Println(x)','name := "Alice"\nfmt.Println(name)','fmt.Println(2 + 3)'],
  rust:['fn main() {\n    println!("Hello, world!");\n}','fn main() {\n    println!("I am Rust");\n}','let x = 5;\nprintln!("{}", x);','let name = "Alice";\nprintln!("{}", name);','println!("{}", 2 + 3);'],
  ruby:['puts "Hello, world!"','puts "I am Ruby"','x = 5\nputs x','name = "Alice"\nputs name','puts 2 + 3'],
  matlab:['disp("Hello, world!")','disp("I am MATLAB")','x = 5;\ndisp(x)','name = "Alice";\ndisp(name)','disp(2 + 3)'],
  html:['<h1>Hello, world!</h1>','<p>I am HTML</p>','<div>Box 1</div>','<p>Alice</p>','<p>2 + 3</p>'],
  css:['body {\n  color: red;\n}','.box {\n  padding: 10px;\n}','p {\n  margin: 5px;\n}','h1 {\n  color: blue;\n}','a {\n  text-decoration: none;\n}'],
  sql:['SELECT "Hello, world!";','SELECT "I am SQL";','SELECT 5;','SELECT "Alice";','SELECT 2 + 3;'],
  bash:['echo "Hello, world!"','echo "I am Bash"','x=5\necho $x','name="Alice"\necho $name','echo $((2 + 3))']
};
const ACCOUNTS_KEY = 'tinycode_accounts_v1';
const SESSION_KEY = 'tinycode_session_v1';
const PREFS_KEY = 'tinycode_prefs_v1';
const PB_KEY = 'tinycode_pb_v1';
function hashPassword(pw){let h=5381;for(let i=0;i<pw.length;i++){h=((h<<5)+h)+pw.charCodeAt(i);h=h&h;}return h.toString(16);}
function loadAccounts(){try{const raw=localStorage.getItem(ACCOUNTS_KEY);return raw?JSON.parse(raw):{};}catch{return {};}}
function saveAccounts(a){localStorage.setItem(ACCOUNTS_KEY,JSON.stringify(a));}
function ensureUserFields(user){
  if(!user) return user;
  if(!user.progress) user.progress = { lessonsDone:{}, testsTaken:0, lastLanguage:'python' };
  if(!user.leaderboard) user.leaderboard = { totalTypingTime: 0, bestAllTime: null, bestDaily: null, bestDailyDate: null };
  return user;
}
function createAccount(username,password){
  const accounts=loadAccounts();
  if(!username||!password)return{error:'All fields required'};
  if(accounts[username])return{error:'That username is already taken'};
  accounts[username]={username,passwordHash:hashPassword(password),createdAt:Date.now(),progress:{lessonsDone:{},testsTaken:0,lastLanguage:'python'},leaderboard:{totalTypingTime:0,bestAllTime:null,bestDaily:null,bestDailyDate:null}};
  saveAccounts(accounts);
  return{user:accounts[username]};
}
function loginUser(username,password){
  const accounts=loadAccounts();
  const user=accounts[username];
  if(!user)return{error:'No account with that username'};
  if(user.passwordHash!==hashPassword(password))return{error:'Incorrect password'};
  return{user:ensureUserFields(user)};
}
function saveSession(user){localStorage.setItem(SESSION_KEY,JSON.stringify({username:user.username}));}
function loadSession(){try{const raw=localStorage.getItem(SESSION_KEY);if(!raw)return null;const{username}=JSON.parse(raw);const u=loadAccounts()[username];return u?ensureUserFields(u):null;}catch{return null;}}
function clearSession(){localStorage.removeItem(SESSION_KEY);}
function updateUserProgress(user){if(!user)return;const accounts=loadAccounts();accounts[user.username]=user;saveAccounts(accounts);}
function markLessonDone(user,lang,lessonIndex){
  if(!user){toast('Create an account to save your progress');return;}
  const key=lang+':'+lessonIndex;
  if(!user.progress.lessonsDone[key]){user.progress.lessonsDone[key]=true;updateUserProgress(user);}
}
function formatTime(sec){
  const m = Math.floor(sec/60);
  const s = Math.floor(sec%60);
  return `${m}:${s.toString().padStart(2,'0')}`;
}
const state = {
  currentUser: null, isGuest: false, currentView: 'welcome', activeTab: 'lessons',
  lessonsLang: 'python', onboardLang: null, onboardExp: null,
  introIndex: 0, introTyped: '', introTarget: '', authMode: 'signup',
  prefs: {theme:'catppuccin-mocha',font:'jetbrains',size:16,blink:true,showConsistency:true,afkDetect:true},
  test: {lang:'python',level:'beginner',mode:'words',timeLimit:0,typed:'',target:'',charTypes:[],startTime:null,endTime:null,status:'idle',samples:[],globalIdx:0,correct:0,incorrect:0,afkLastKey:0,afkFlagged:false}
};
function loadPrefs(){try{const raw=localStorage.getItem(PREFS_KEY);if(raw){Object.assign(state.prefs,JSON.parse(raw));if(state.prefs.showConsistency===undefined)state.prefs.showConsistency=true;if(state.prefs.afkDetect===undefined)state.prefs.afkDetect=true;}}catch{}}
function savePrefs(){try{localStorage.setItem(PREFS_KEY,JSON.stringify(state.prefs));}catch{}}
function applyPrefs(){
  document.documentElement.setAttribute('data-theme',state.prefs.theme);
  const font=FONTS.find(f=>f.id===state.prefs.font)||FONTS[0];
  document.body.style.fontFamily=font.css;
  document.documentElement.style.setProperty('--font-size',state.prefs.size+'px');
  document.body.classList.toggle('no-blink',!state.prefs.blink);
}
function showView(name){document.querySelectorAll('.view').forEach(v=>v.classList.add('hidden'));const el=document.getElementById('view-'+name);if(el)el.classList.remove('hidden');state.currentView=name;window.scrollTo(0,0);}
function goHome(){if(state.currentUser||state.isGuest)showDashboard();else showView('auth');}
function toast(msg){const t=document.createElement('div');t.style.cssText='position:fixed;bottom:24px;left:50%;transform:translateX(-50%);padding:12px 20px;background:var(--bg-2);border:1px solid var(--border);border-radius:10px;font-size:13px;z-index:9999;box-shadow:0 10px 30px rgba(0,0,0,.5);color:var(--text);max-width:90vw;text-align:center;font-family:inherit';t.textContent=msg;document.body.appendChild(t);setTimeout(()=>{t.style.opacity='0';t.style.transition='opacity .3s';setTimeout(()=>t.remove(),300);},2600);}
function showWelcomeBot(){document.getElementById('welcomeModal').classList.remove('hidden');}
function answerBot(isNew){document.getElementById('welcomeModal').classList.add('hidden');if(isNew){renderOnboardLangGrid();showView('onboard-lang');}else{renderAuth('login');showView('auth');}}
function showAuthScreen(mode){
  if(state.currentUser){showDashboard();return;}
  document.getElementById('welcomeModal').classList.add('hidden');
  renderAuth(mode);
  showView('auth');
}
function renderOnboardLangGrid(){const grid=document.getElementById('onboardLangGrid');grid.innerHTML='';for(const l of LANGUAGES){const card=document.createElement('button');card.className='lang-card';card.innerHTML=`<div class="ai-badge">✨ guide</div><h3>${l.name}</h3><p>${LANG_BLURBS[l.id]||'A great language to learn.'}</p>`;card.onclick=()=>{state.onboardLang=l.id;renderOnboardExpGrid();showView('onboard-exp');};grid.appendChild(card);}}
function renderOnboardExpGrid(){const grid=document.getElementById('onboardExpGrid');grid.innerHTML='';const exps=[{id:'beginner',icon:'🌱',name:'Complete beginner',sub:'I have never written a line of code.'},{id:'some',icon:'🌿',name:'I know a little',sub:'I have done a tutorial or two.'},{id:'confident',icon:'🌳',name:'Fairly confident',sub:'I can write simple programs already.'}];for(const e of exps){const card=document.createElement('button');card.className='exp-card';card.innerHTML=`<div class="exp-icon">${e.icon}</div><div><h3>${e.name}</h3><p>${e.sub}</p></div>`;card.onclick=()=>{state.onboardExp=e.id;startIntroPrompts();};grid.appendChild(card);}}
function startIntroPrompts(){state.introIndex=0;showView('onboard-prompts');renderIntroPrompt();}
function renderIntroPrompt(){const prompts=INTRO_PROMPTS[state.onboardLang]||INTRO_PROMPTS.python;state.introTarget=prompts[state.introIndex];state.introTyped='';const progress=document.getElementById('introProgress');progress.innerHTML='';for(let i=0;i<prompts.length;i++){const d=document.createElement('div');d.className='intro-dot '+(i<state.introIndex?'done':i===state.introIndex?'active':'');progress.appendChild(d);}const prompt=document.getElementById('introPrompt');prompt.classList.remove('hidden');renderIntroText();document.getElementById('introSuccess').classList.add('hidden');document.getElementById('introNextBtn').classList.add('hidden');prompt.onkeydown=handleIntroKey;prompt.onclick=()=>prompt.focus();setTimeout(()=>prompt.focus(),50);}
function renderIntroText(){const prompt=document.getElementById('introPrompt');const target=state.introTarget;const typed=state.introTyped;let html='';for(let i=0;i<target.length;i++){const ch=target[i];const display=ch===' '?'&nbsp;':ch==='<'?'&lt;':ch==='>'?'&gt;':ch==='&'?'&amp;':ch;if(i<typed.length)html+=`<span class="${typed[i]===ch?'correct':'wrong'}">${display}</span>`;else if(i===typed.length)html+=`<span class="cursor">${display}</span>`;else html+=`<span class="untyped">${display}</span>`;}prompt.innerHTML=html;}
function handleIntroKey(e){if(e.key==='Tab')return;const target=state.introTarget;const typed=state.introTyped;if(e.key==='Backspace'){e.preventDefault();state.introTyped=typed.slice(0,-1);renderIntroText();return;}let ch=null;if(e.key==='Enter'){e.preventDefault();ch='\n';}else if(e.key.length===1&&!e.ctrlKey&&!e.metaKey&&!e.altKey){e.preventDefault();ch=e.key;}else return;if(typed.length>=target.length)return;state.introTyped+=ch;renderIntroText();if(state.introTyped===target)introComplete();}
function introComplete(){const isLast=state.introIndex>=((INTRO_PROMPTS[state.onboardLang]||[]).length-1);document.getElementById('introSuccess').classList.remove('hidden');document.getElementById('introNextBtn').classList.remove('hidden');const btn=document.getElementById('introNextBtn');btn.textContent=isLast?'Continue →':'Next →';document.getElementById('introPrompt').onkeydown=null;}
function introNext(){const prompts=INTRO_PROMPTS[state.onboardLang]||INTRO_PROMPTS.python;if(state.introIndex>=prompts.length-1){renderAuth('signup');showView('auth');return;}state.introIndex++;renderIntroPrompt();}
function renderAuth(mode){
  state.authMode=mode;
  const form=document.getElementById('authForm');form.reset();
  document.getElementById('authError').classList.add('hidden');
  const ts=document.getElementById('authTabSignup');
  const tl=document.getElementById('authTabLogin');
  if(ts)ts.classList.toggle('active',mode==='signup');
  if(tl)tl.classList.toggle('active',mode==='login');
  if(mode==='signup'){
    document.getElementById('authTitle').textContent='Save your progress';
    document.getElementById('authSub').textContent='Create an account to unlock 50 lessons per language and save your progress.';
    document.getElementById('authSubmitBtn').textContent='Create account';
    document.getElementById('authToggleText').textContent='Already have an account?';
    document.getElementById('authToggleBtn').textContent='Log in';
  } else {
    document.getElementById('authTitle').textContent='Welcome back';
    document.getElementById('authSub').textContent='Log in to continue your lessons and practice.';
    document.getElementById('authSubmitBtn').textContent='Log in';
    document.getElementById('authToggleText').textContent="Don't have an account?";
    document.getElementById('authToggleBtn').textContent='Sign up';
  }
}
function toggleAuthMode(){renderAuth(state.authMode==='signup'?'login':'signup');}
function submitAuth(e){e.preventDefault();const username=document.getElementById('authUsername').value.trim();const password=document.getElementById('authPassword').value;const errEl=document.getElementById('authError');const result=state.authMode==='signup'?createAccount(username,password):loginUser(username,password);if(result.error){errEl.textContent=result.error;errEl.classList.remove('hidden');return;}state.currentUser=result.user;saveSession(result.user);if(state.onboardLang&&!state.isGuest)state.lessonsLang=state.onboardLang;state.isGuest=false;showDashboard();}
function continueAsGuest(){state.isGuest=true;if(state.onboardLang&&!state.currentUser)state.lessonsLang=state.onboardLang;showDashboard();toast("Guest mode — progress won't be saved. Create an account anytime.");}
function promptCreateAccount(){state.isGuest=false;renderAuth('signup');showView('auth');}
function showDashboard(){const banner=document.getElementById('guestBanner');if(banner)banner.classList.toggle('hidden',!!state.currentUser);updateTopbar();showView('dashboard');switchTab(state.activeTab||'lessons');renderLessonLangPills();renderLessons();initTestUI();startTest();}
function updateTopbar(){
  const right=document.getElementById('topbarRight');
  if(state.currentUser){
    const initials=state.currentUser.username.slice(0,1).toUpperCase();
    right.innerHTML=`<div class="user-chip"><div class="user-avatar">${initials}</div><span>${state.currentUser.username}</span></div><button class="btn btn-ghost" onclick="logout()">Log out</button>`;
  } else if(state.isGuest){
    right.innerHTML=`<div class="user-chip"><div class="user-avatar" style="background:var(--text-dim);color:var(--bg)">?</div><span>Guest</span></div><button class="btn btn-ghost" onclick="showAuthScreen('login')" style="padding:8px 14px;font-size:12px">Log in</button><button class="btn btn-primary" onclick="promptCreateAccount()" style="padding:8px 14px;font-size:12px">Create account</button>`;
  } else right.innerHTML='';
}
function logout(){clearSession();state.currentUser=null;state.isGuest=false;updateTopbar();showWelcomeBot();}
function switchTab(tab){state.activeTab=tab;document.querySelectorAll('.tab[data-tab]').forEach(t=>t.classList.toggle('active',t.dataset.tab===tab));document.getElementById('tab-lessons').classList.toggle('hidden',tab!=='lessons');document.getElementById('tab-tests').classList.toggle('hidden',tab!=='tests');const lbTab=document.getElementById('tab-leaderboard');if(lbTab)lbTab.classList.toggle('hidden',tab!=='leaderboard');if(tab==='tests')setTimeout(()=>{const c=document.getElementById('code');if(c)c.focus();},50);if(tab==='leaderboard')renderLeaderboard();}
function renderLessonLangPills(){const wrap=document.getElementById('lessonLangPills');wrap.innerHTML='';for(const l of LANGUAGES){const b=document.createElement('button');b.className='pill'+(l.id===state.lessonsLang?' active':'');b.textContent=l.name;b.onclick=()=>{state.lessonsLang=l.id;renderLessonLangPills();renderLessons();};wrap.appendChild(b);}}
function renderLessons(){const grid=document.getElementById('lessonsGrid');const lessons=buildLessonsForLanguage(state.lessonsLang);const done=state.currentUser?.progress.lessonsDone||{};let doneCount=0;grid.innerHTML='';for(const lesson of lessons){const isDone=done[state.lessonsLang+':'+lesson.index];if(isDone)doneCount++;const card=document.createElement('button');card.className='lesson-card'+(isDone?' completed':'');card.innerHTML=`<div class="lesson-num">${isDone?'✓':lesson.index}</div><div class="lesson-info"><h4>${lesson.title}</h4><p>${lesson.desc}</p><div class="lesson-meta"><span class="lesson-level">${levelName(lesson.level)}</span></div></div>`;card.onclick=()=>openLesson(lesson);grid.appendChild(card);}document.getElementById('lessonsTitle').textContent=`${langName(state.lessonsLang)} lessons`;document.getElementById('lessonsStats').textContent=`${doneCount} / ${lessons.length} completed`;}
let currentLesson=null;
function openLesson(lesson){currentLesson=lesson;const modal=document.createElement('div');modal.className='modal-backdrop';modal.id='lessonModal';const breakdownHtml=lesson.explanation.breakdown.map(b=>`<div class="explain-line"><div class="explain-line-num">${b.lineNum}</div><div class="explain-line-content"><div class="explain-line-code">${escapeHtml(b.code)}</div><div class="explain-line-text">${b.expl}</div></div></div>`).join('');modal.innerHTML=`<div class="modal lg"><div style="display:flex;justify-content:space-between;align-items:start;margin-bottom:16px"><div><h2 style="font-size:22px;margin-bottom:4px">${lesson.index}. ${lesson.title}</h2><div style="font-size:12px;color:var(--text-dim)">${langName(lesson.lang)} · ${levelName(lesson.level)}</div></div><button class="icon-btn" onclick="closeLesson()">✕</button></div><p style="color:var(--text-dim);margin-bottom:24px;line-height:1.7;font-size:14px">${lesson.desc}</p><div class="section-title">Example code</div><div class="lesson-code">${highlight(lesson.code,lesson.lang)}</div><div class="section-title">What this code does</div><div class="expl-summary" style="margin-bottom:16px"><div class="expl-summary-head">✨ guide summary</div><p>${lesson.explanation.summary}</p></div><div class="explain-body">${breakdownHtml}</div><div class="actions-row" style="margin-top:24px"><button class="btn btn-primary" onclick="completeLesson()">Mark complete ✓</button><button class="btn btn-secondary" onclick="closeLesson()">Close</button></div></div>`;document.body.appendChild(modal);modal.onclick=(e)=>{if(e.target===modal)closeLesson();};}
function closeLesson(){const m=document.getElementById('lessonModal');if(m)m.remove();currentLesson=null;}
function completeLesson(){if(currentLesson&&state.currentUser){markLessonDone(state.currentUser,currentLesson.lang,currentLesson.index);renderLessons();}else if(currentLesson&&!state.currentUser){markLessonDone(null,currentLesson.lang,currentLesson.index);}closeLesson();}
function escapeHtml(s){return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');}
function highlight(code,lang){return tokenize(code,lang).map(t=>`<span class="${t.type}">${escapeHtml(t.text).replace(/ /g,'&nbsp;')}</span>`).join('');}
function initTestUI(){
  const langWrap=document.getElementById('langPills');langWrap.innerHTML='';
  for(const l of LANGUAGES){const b=document.createElement('button');b.className='pill'+(l.id===state.test.lang?' active':'');b.dataset.lang=l.id;b.textContent=l.name;b.onclick=()=>{state.test.lang=l.id;document.querySelectorAll('#langPills .pill').forEach(p=>p.classList.toggle('active',p.dataset.lang===state.test.lang));startTest();};langWrap.appendChild(b);}
  const levelWrap=document.getElementById('levelPills');levelWrap.innerHTML='';
  for(const l of LEVELS){const b=document.createElement('button');b.className='pill'+(l.id===state.test.level?' active':'');b.dataset.level=l.id;b.textContent=l.name;b.onclick=()=>{state.test.level=l.id;document.querySelectorAll('#levelPills .pill').forEach(p=>p.classList.toggle('active',p.dataset.level===state.test.level));startTest();};levelWrap.appendChild(b);}
  const modeWrap=document.getElementById('modePills');modeWrap.innerHTML='';
  for(const m of MODES){const b=document.createElement('button');b.className='pill'+(m.id===state.test.mode?' active':'');b.dataset.mode=m.id;b.textContent=m.name;b.onclick=()=>{state.test.mode=m.id;document.querySelectorAll('#modePills .pill').forEach(p=>p.classList.toggle('active',p.dataset.mode===state.test.mode));startTest();};modeWrap.appendChild(b);}
  buildSelect('selTheme',THEMES.map(t=>({id:t,name:t.replace(/-/g,' ')})),state.prefs.theme,v=>{state.prefs.theme=v;applyPrefs();savePrefs();});
  buildSelect('selFont',FONTS,state.prefs.font,v=>{state.prefs.font=v;applyPrefs();savePrefs();});
  buildSelect('selSize',SIZES.map(s=>({id:String(s),name:s+'px'})),String(state.prefs.size),v=>{state.prefs.size=parseInt(v,10);applyPrefs();savePrefs();});
  const btn=document.getElementById('btnBlink');btn.classList.toggle('active',state.prefs.blink);btn.textContent='⌇ blink '+(state.prefs.blink?'on':'off');
  const cbtn=document.getElementById('btnConsistency');cbtn.classList.toggle('active',state.prefs.showConsistency!==false);cbtn.textContent='⌁ consistency '+(state.prefs.showConsistency!==false?'on':'off');
  const abtn=document.getElementById('btnAfk');abtn.classList.toggle('active',state.prefs.afkDetect!==false);abtn.textContent='👁 afk detect '+(state.prefs.afkDetect!==false?'on':'off');
}
function buildSelect(id,options,current,onChange){const el=document.getElementById(id);el.innerHTML='';for(const opt of options){const o=document.createElement('option');o.value=opt.id;o.textContent=opt.name;if(opt.id===current)o.selected=true;el.appendChild(o);}el.onchange=(e)=>onChange(e.target.value);}
function toggleBlink(){state.prefs.blink=!state.prefs.blink;applyPrefs();savePrefs();const b=document.getElementById('btnBlink');b.classList.toggle('active',state.prefs.blink);b.textContent='⌇ blink '+(state.prefs.blink?'on':'off');}
function toggleConsistency(){state.prefs.showConsistency=state.prefs.showConsistency===false;savePrefs();const b=document.getElementById('btnConsistency');b.classList.toggle('active',state.prefs.showConsistency!==false);b.textContent='⌁ consistency '+(state.prefs.showConsistency!==false?'on':'off');}
function toggleAfk(){state.prefs.afkDetect=state.prefs.afkDetect===false;savePrefs();const b=document.getElementById('btnAfk');b.classList.toggle('active',state.prefs.afkDetect!==false);b.textContent='👁 afk detect '+(state.prefs.afkDetect!==false?'on':'off');}
function startTest(){
  const t=state.test;
  const isTimed=t.mode&&t.mode.startsWith('time');
  if(isTimed){
    t.timeLimit=parseInt(t.mode.replace('time',''),10)||30;
    let combined='';let attempts=0;
    while(combined.length<1500&&attempts<20){const p=randomPromptInPair(t.lang,t.level);combined+=(combined?'\n\n':'')+p.text;attempts++;}
    t.globalIdx=randomPromptInPair(t.lang,t.level).globalIdx;
    t.target=combined;
  } else {
    t.timeLimit=0;
    const p=randomPromptInPair(t.lang,t.level);
    t.globalIdx=p.globalIdx;t.target=p.text;
  }
  const tokens=tokenize(t.target,t.lang);
  t.charTypes=[];
  for(const tk of tokens)for(let i=0;i<tk.text.length;i++)t.charTypes.push(tk.type);
  t.typed='';t.startTime=null;t.endTime=null;t.status='idle';t.samples=[];
  t.correct=0;t.incorrect=0;t.afkLastKey=0;t.afkFlagged=false;
  renderTestCode();updateTestStats();updateTestFooter();
  if(isTestSettingsOpen())closeTestSettings();
}
function renderTestCode(){
  const t=state.test;
  const main=document.getElementById('mainTest');
  const lines=t.target.split('\n');let offset=0;
  let html='<div class="code-wrap" id="code" tabindex="0" role="textbox" aria-label="Type the code shown below exactly as displayed. Line numbers on the left are for reference only — do not type them.">';
  lines.forEach((line,li)=>{
    const lineStart=offset;offset+=line.length+1;
    html+='<div class="line">';
    html+=`<span class="line-num" aria-hidden="true">${li+1}</span>`;
    html+='<span class="line-content">';
    for(let ci=0;ci<line.length;ci++){
      const idx=lineStart+ci;const ch=line[ci];const type=t.charTypes[idx]||'t-plain';
      const isTyped=idx<t.typed.length;const isCorrect=isTyped&&t.typed[idx]===ch;const isCursor=idx===t.typed.length;
      let cls=`ch ${type}`;
      if(isTyped&&!isCorrect)cls+=' incorrect';
      else if(!isTyped&&!isCursor)cls+=' untyped';
      else if(isCursor)cls+=' cursor';
      const display=ch===' '?'&nbsp;':ch==='<'?'&lt;':ch==='>'?'&gt;':ch==='&'?'&amp;':ch;
      html+=`<span class="${cls}">${display}</span>`;
    }
    if(t.typed.length===lineStart+line.length&&t.typed.length<t.target.length)html+='<span class="ch cursor t-plain"> </span>';
    html+='</span></div>';
  });
  html+='</div>';
  main.innerHTML=html;
  const el=document.getElementById('code');
  el.addEventListener('keydown',handleTestKey);
  el.addEventListener('click',()=>{if(isTestSettingsOpen())closeTestSettings();el.focus();});
  if(t.status!=='finished'&&!isTestSettingsOpen())el.focus();
}
function updateTestStats(){
  const t=state.test;
  const stats=document.getElementById('stats');stats.classList.toggle('live',t.status!=='idle');
  let correct=0;for(let i=0;i<t.typed.length;i++)if(t.typed[i]===t.target[i])correct++;
  const incorrect=t.typed.length-correct;t.correct=correct;t.incorrect=incorrect;
  const acc=t.typed.length===0?100:Math.round(correct/t.typed.length*100);
  let wpm=0;if(t.startTime){const end=t.endTime||Date.now();const min=(end-t.startTime)/60000;if(min>0)wpm=Math.round((correct/5)/min);}
  let time=0;if(t.startTime){const end=t.endTime||Date.now();time=(end-t.startTime)/1000;}
  document.getElementById('stWpm').textContent=wpm;
  document.getElementById('stAcc').textContent=acc+'%';
  if(!(t.mode.startsWith('time')&&t.status==='typing'))document.getElementById('stTime').textContent=time.toFixed(1)+'s';
  document.getElementById('stErr').textContent=incorrect;
}
function updateTestFooter(){const t=state.test;const f=document.getElementById('footerHint');if(t.status==='idle')f.innerHTML='type to begin · <kbd>esc</kbd> change options (themes, fonts, mode) · <kbd>tab</kbd> new test';else if(t.status==='typing')f.innerHTML='<kbd>esc</kbd> restart · <kbd>tab</kbd> new test';else f.innerHTML='<kbd>esc</kbd> open options · <kbd>tab</kbd> new test';}
function handleTestKey(e){
  const t=state.test;if(t.status==='finished')return;
  if(e.key==='Tab'){e.preventDefault();startTest();return;}
  if(e.key==='Backspace'){e.preventDefault();if(t.typed.length>0){t.typed=t.typed.slice(0,-1);renderTestCode();updateTestStats();}return;}
  let ch=null;if(e.key==='Enter'){e.preventDefault();ch='\n';}
  else if(e.key.length===1&&!e.ctrlKey&&!e.metaKey&&!e.altKey){e.preventDefault();ch=e.key;}
  else return;
  const now=Date.now();t.afkLastKey=now;t.afkFlagged=false;
  if(!t.startTime){t.startTime=now;t.status='typing';startTestSampling();if(t.mode.startsWith('time'))startTimeCountdown();}
  if(t.typed.length>=t.target.length)return;
  t.typed+=ch;
  if(t.typed.length===t.target.length){t.endTime=now;t.status='finished';stopTestSampling();stopTimeCountdown();renderTestResults();updateTestStats();updateTestFooter();return;}
  renderTestCode();updateTestStats();updateTestFooter();
}
let testSampleInterval=null;
function startTestSampling(){
  state.test.samples=[];
  testSampleInterval=setInterval(()=>{const t=state.test;if(t.status!=='typing')return;const min=(Date.now()-t.startTime)/60000;const wpm=min>0?Math.round((t.correct/5)/min):0;t.samples.push({t:(Date.now()-t.startTime)/1000,wpm});},500);
  startAfkCheck();
}
function stopTestSampling(){if(testSampleInterval){clearInterval(testSampleInterval);testSampleInterval=null;}if(afkCheckInterval){clearInterval(afkCheckInterval);afkCheckInterval=null;}const b=document.getElementById('afkBadge');if(b)b.remove();}
let timeCountdownInterval=null;let afkCheckInterval=null;
function startTimeCountdown(){stopTimeCountdown();const t=state.test;if(!t.timeLimit)return;document.getElementById('stTime').textContent=t.timeLimit.toFixed(0)+'s';timeCountdownInterval=setInterval(()=>{if(t.status!=='typing')return;const elapsed=(Date.now()-t.startTime)/1000;const remaining=Math.max(0,t.timeLimit-elapsed);document.getElementById('stTime').textContent=remaining.toFixed(0)+'s';if(remaining<=0){t.endTime=Date.now();t.status='finished';stopTestSampling();stopTimeCountdown();renderTestResults();updateTestFooter();}},100);}
function stopTimeCountdown(){if(timeCountdownInterval){clearInterval(timeCountdownInterval);timeCountdownInterval=null;}}
function startAfkCheck(){if(afkCheckInterval)clearInterval(afkCheckInterval);afkCheckInterval=setInterval(()=>{const t=state.test;if(t.status!=='typing')return;if(state.prefs.afkDetect===false)return;const idle=(Date.now()-t.afkLastKey)/1000;const badge=document.getElementById('afkBadge');if(idle>10&&!t.afkFlagged){t.afkFlagged=true;if(!badge){const b=document.createElement('span');b.id='afkBadge';b.className='afk-badge';b.textContent='👁 AFK detected';document.getElementById('stats').appendChild(b);}}else if(idle<=5&&t.afkFlagged){t.afkFlagged=false;if(badge)badge.remove();}},500);}
function isTestSettingsOpen(){return document.getElementById('configExtra').classList.contains('open');}
function openTestSettings(){document.getElementById('configExtra').classList.add('open');if(document.activeElement)document.activeElement.blur();}
function closeTestSettings(){document.getElementById('configExtra').classList.remove('open');const c=document.getElementById('code');if(c)c.focus();}
function renderTestResults(){
  const t=state.test;
  const correct=t.correct;const incorrect=t.incorrect;const total=t.target.length;
  const acc=t.typed.length===0?100:Math.round(correct/t.typed.length*100);
  const time=(t.endTime-t.startTime)/1000;const min=time/60;
  const wpm=min>0?Math.round((correct/5)/min):0;const raw=min>0?Math.round((t.typed.length/5)/min):0;
  let consistency=0;
  if(t.samples.length>1){const vals=t.samples.map(s=>s.wpm).filter(v=>v>0);if(vals.length>1){const mean=vals.reduce((a,b)=>a+b,0)/vals.length;const variance=vals.reduce((a,v)=>a+(v-mean)**2,0)/vals.length;const std=Math.sqrt(variance);consistency=Math.max(0,Math.round((1-std/mean)*100));}}
  let isPB=false;
  if(state.currentUser){try{const pbKey=PB_KEY+':'+state.currentUser.username;const all=JSON.parse(localStorage.getItem(pbKey)||'{}');const k=t.lang+':'+t.level;if(wpm>(all[k]||0)){all[k]=wpm;localStorage.setItem(pbKey,JSON.stringify(all));isPB=true;}}catch{}}
  let lbMsg = '';
  if (state.currentUser && LEADERBOARD_MODES.includes(t.mode) && wpm > 0) {
    const user = ensureUserFields(state.currentUser);
    const lb = user.leaderboard;
    const elapsed = (t.endTime - t.startTime) / 1000;
    lb.totalTypingTime += elapsed;
    const today = new Date().toISOString().slice(0,10);
    const result = { wpm, acc, raw, mode: t.mode, timeLimit: t.timeLimit, lang: t.lang, level: t.level, timestamp: Date.now() };
    if (!lb.bestAllTime || wpm > lb.bestAllTime.wpm) lb.bestAllTime = result;
    if (lb.bestDailyDate !== today) { lb.bestDaily = null; lb.bestDailyDate = today; }
    if (!lb.bestDaily || wpm > lb.bestDaily.wpm) lb.bestDaily = result;
    state.currentUser = user;
    updateUserProgress(user);
    const remaining = Math.max(0, LEADERBOARD_MIN_SECONDS - lb.totalTypingTime);
    lbMsg = remaining > 0
      ? `🏆 Leaderboard: ${formatTime(lb.totalTypingTime)} typed · need ${formatTime(LEADERBOARD_MIN_SECONDS)} total to appear (${formatTime(remaining)} to go)`
      : `🏆 Leaderboard eligible! Your best 15s/60s test is on the board.`;
  } else if (state.currentUser && !LEADERBOARD_MODES.includes(t.mode)) {
    lbMsg = '🏆 Only 15s and 60s tests count toward the leaderboard.';
  } else if (!state.currentUser) {
    lbMsg = '🏆 Create an account to appear on the leaderboard (15s/60s tests only).';
  }
  const explanation=explainCode(t.target,t.lang);
  const breakdownHtml=explanation.breakdown.map(b=>`<div class="explain-line"><div class="explain-line-num">${b.lineNum}</div><div class="explain-line-content"><div class="explain-line-code">${escapeHtml(b.code)}</div><div class="explain-line-text">${b.expl}</div></div></div>`).join('');
  const tagsHtml=explanation.constructs.map(c=>`<span class="expl-tag">${c}</span>`).join('');
  const modeLabel=t.mode.startsWith('time')?t.timeLimit+'s test':'prompt #'+(t.globalIdx+1);
  const main=document.getElementById('mainTest');
  main.innerHTML=`
    <div class="results">
      <div class="results-tabs">
        <button class="rtab active" onclick="showResultsTab('stats',this)">Statistics</button>
        <button class="rtab" onclick="showResultsTab('explain',this)">Explanation</button>
      </div>
      <div id="rtab-stats">
        <div class="res-top"><div class="res-trophy">🏆</div><div><h2>${isPB?'New personal best!':'Nice work!'}</h2><p>${langName(t.lang)} · ${levelName(t.level)} · ${modeLabel}</p>${isPB?'<div class="res-pb">⭐ personal best</div>':''}</div></div>
        <div class="res-grid">
          <div class="res-stat"><div class="big" style="color:var(--accent)">${wpm}</div><div class="lbl">wpm</div></div>
          <div class="res-stat"><div class="big" style="color:var(--text-dim)">${raw}</div><div class="lbl">raw</div></div>
          <div class="res-stat"><div class="big" style="color:#a6e3a1">${acc}%</div><div class="lbl">accuracy</div></div>
          <div class="res-stat"><div class="big" style="color:#89b4fa">${time.toFixed(1)}s</div><div class="lbl">time</div></div>
          ${state.prefs.showConsistency!==false?`<div class="res-stat"><div class="big" style="color:var(--accent)">${consistency}%</div><div class="lbl">consistency</div></div>`:''}
        </div>
        <div class="res-summary"><span class="ok">${correct}</span> correct · <span class="bad">${incorrect}</span> incorrect · of ${total} characters</div>
        ${lbMsg ? `<div class="lb-progress" style="margin-bottom:20px">${lbMsg}</div>` : ''}
      </div>
      <div id="rtab-explain" class="hidden">
        <div class="expl-summary"><div class="expl-summary-head">✨ guide breakdown</div><p>${explanation.summary}</p>${tagsHtml?`<div class="expl-tags">${tagsHtml}</div>`:''}</div>
        <div class="explain-body">${breakdownHtml||'<div style="padding:20px;text-align:center;color:var(--text-dim);font-size:13px">Snippet too short to break down. Try a longer test!</div>'}</div>
      </div>
      ${!state.currentUser?`<div style="margin-top:18px;padding:12px 16px;background:rgba(203,166,247,.08);border:1px solid rgba(203,166,247,.2);border-radius:8px;font-size:12px;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap"><span>💡 Create an account to save your scores and appear on the leaderboard</span><button class="btn btn-primary" onclick="promptCreateAccount()" style="padding:6px 12px;font-size:12px">Sign up</button></div>`:''}
      <div class="res-actions" style="margin-top:24px"><button class="btn btn-primary" onclick="startTest()">Next test →</button><button class="btn btn-secondary" onclick="restartSameTest()">Repeat</button></div>
    </div>
  `;
}
function showResultsTab(name,btn){document.querySelectorAll('.rtab').forEach(b=>b.classList.toggle('active',b===btn));document.getElementById('rtab-stats').classList.toggle('hidden',name!=='stats');document.getElementById('rtab-explain').classList.toggle('hidden',name!=='explain');}
function restartSameTest(){const t=state.test;t.typed='';t.startTime=null;t.endTime=null;t.status='idle';t.samples=[];t.correct=0;t.incorrect=0;t.afkFlagged=false;renderTestCode();updateTestStats();updateTestFooter();}
let lbMode='daily';
function switchLbTab(mode){lbMode=mode;document.querySelectorAll('[data-lb]').forEach(b=>b.classList.toggle('active',b.dataset.lb===mode));renderLeaderboard();}
function renderLeaderboard(){
  const body=document.getElementById('leaderboardBody');if(!body)return;
  const accounts=loadAccounts();
  const today=new Date().toISOString().slice(0,10);
  const eligible=[];
  for(const username in accounts){
    const u=accounts[username];
    const lb=u.leaderboard;
    if(!lb||lb.totalTypingTime<LEADERBOARD_MIN_SECONDS) continue;
    const entry = lbMode==='daily' ? (lb.bestDailyDate===today ? lb.bestDaily : null) : lb.bestAllTime;
    if(entry) eligible.push({ username, ...entry });
  }
  eligible.sort((a,b)=>b.wpm-a.wpm||b.acc-a.acc);
  const top=eligible.slice(0,10);
  if(top.length===0){
    let hint='No qualifying runs yet. Complete <strong>15s or 60s</strong> tests to accumulate typing time.';
    if(state.currentUser){
      const u=ensureUserFields(state.currentUser);
      const lb=u.leaderboard;
      const rem=Math.max(0,LEADERBOARD_MIN_SECONDS-lb.totalTypingTime);
      const pct=Math.min(100,Math.round(lb.totalTypingTime/LEADERBOARD_MIN_SECONDS*100));
      hint+=`<br><br><div style="text-align:left;max-width:400px;margin:0 auto"><div style="display:flex;justify-content:space-between;font-size:12px"><span>Your progress</span><span>${formatTime(lb.totalTypingTime)} / ${formatTime(LEADERBOARD_MIN_SECONDS)}</span></div><div class="lb-progress-bar"><div class="lb-progress-fill" style="width:${pct}%"></div></div></div>`;
    } else {
      hint+=`<br><br>Create an account to appear on the leaderboard.`;
    }
    body.innerHTML=`<div class="lb-table"><div class="lb-empty">🏁 ${hint}</div></div>`;
    return;
  }
  const langN=id=>(LANGUAGES.find(l=>l.id===id)||{}).name||id;
  const levelN=id=>(LEVELS.find(l=>l.id===id)||{}).name||id;
  let html='<div class="lb-table"><div class="lb-row head"><div class="lb-rank">#</div><div>Name</div><div class="lb-val">WPM</div><div class="lb-val">Acc</div><div class="lb-mode">Mode</div><div>Lang</div></div>';
  top.forEach((e,i)=>{
    html+=`<div class="lb-row ${i===0?'rank-1':i===1?'rank-2':i===2?'rank-3':''}"><div class="lb-rank">${i+1}</div><div class="lb-name">${escapeHtml(e.username)}</div><div class="lb-val" style="color:var(--accent);font-weight:700">${e.wpm}</div><div class="lb-val">${e.acc}%</div><div class="lb-mode">${e.timeLimit}s</div><div>${langN(e.lang)}</div></div>`;
  });
  html+='</div>';body.innerHTML=html;
}
function toggleChatbot(){const p=document.getElementById('chatbotPanel');p.classList.toggle('hidden');if(!p.classList.contains('hidden'))document.getElementById('chatbotInput').focus();}
function sendChatMessage(e){e.preventDefault();const input=document.getElementById('chatbotInput');const text=input.value.trim();if(!text)return;addChatMsg('user',text);input.value='';setTimeout(()=>addChatMsg('bot',getBotReply(text.toLowerCase())),300);}
function addChatMsg(role,text){const msgs=document.getElementById('chatbotMessages');const div=document.createElement('div');div.className='chat-msg '+role;div.textContent=text;msgs.appendChild(div);msgs.scrollTop=msgs.scrollHeight;}
function getBotReply(q){
  if(/leaderboard|top|best|rank/.test(q))return"Leaderboard rules: only 15s and 60s tests count, you need 5 minutes (300s) of accumulated 15s/60s typing, you must be logged in, and only your fastest run per user shows. Switch between Today and All-Time tabs.";
  if(/login|log in|signin|sign in/.test(q))return"Click Log in from the welcome screen, the guest topbar, or the auth screen tabs. You'll need the username and password you signed up with.";
  if(/signup|sign up|create account/.test(q))return"Click Create account or Sign up — from the welcome screen, guest banner, or topbar. Just pick a username and password, no email required.";
  if(/esc|options|settings/.test(q))return"Press Esc anywhere in the Tests tab to open the options panel — change theme, font, size, and toggle consistency / AFK detection. Press Esc again to close.";
  if(/theme|color|dark|light/.test(q))return"Press Esc to open options, then pick from 15 themes in the first dropdown. Default is Catppuccin Mocha — try Tokyo Night for something cool.";
  if(/font|size/.test(q))return"Press Esc to open options. Second dropdown picks the font (10 choices), third picks the size (12–32px).";
  if(/mode|time limit|15|30|60|120|timer/.test(q))return"Press Esc to open options. Choose Words for unlimited, or 15s / 30s / 60s / 120s for timed sprints. Only 15s and 60s count for the leaderboard.";
  if(/start|begin|type|test/.test(q))return"Click the Tests tab. Start typing the code you see — the test begins automatically on your first keystroke. Esc to reset, Tab for a new prompt.";
  if(/afk|idle|away/.test(q))return"AFK detection is on by default. Press Esc to toggle. If you're idle for 10+ seconds during a test, a red AFK badge appears.";
  if(/consistency/.test(q))return"Consistency shows how steady your WPM was. Enable or disable it via Esc → consistency toggle.";
  if(/guest|anonymous|no account/.test(q))return"You can explore as a guest — click 'Continue as guest' on the auth screen. Progress won't save and you won't appear on the leaderboard.";
  if(/lesson|learn|study/.test(q))return"Click the 📚 Lessons tab. Pick a language and choose from 50 lessons tailored to that language.";
  if(/language|matlab|python|javascript|rust/.test(q))return"13 languages: Python, JavaScript, TypeScript, Java, C++, Go, Rust, Ruby, MATLAB, HTML, CSS, SQL, Bash.";
  if(/difficulty|level|beginner|expert|master|peak/.test(q))return"Six levels: Beginner, Intermediate, Advanced, Expert, Master, Peak.";
  if(/accuracy|acc|mistake/.test(q))return"Accuracy = correct keystrokes divided by total keystrokes. Shown live in the stats bar and in your results.";
  if(/wpm|speed/.test(q))return"WPM (words per minute) counts correct characters, divided by 5, per minute.";
  if(/help|what can|hello|hi|hey/.test(q))return"Hi! I can help with: themes, fonts, modes, AFK detection, consistency, leaderboard rules, lessons, accounts, or using Esc for options.";
  return"I'm not sure about that yet. Try 'themes', 'modes', 'leaderboard', 'accounts', 'lessons', or 'esc options'. Say 'help' for a list.";
}
document.addEventListener('keydown',(e)=>{
  if(e.key==='Escape'){
    if(state.currentView!=='dashboard'||state.activeTab!=='tests')return;
    e.preventDefault();
    if(isTestSettingsOpen())closeTestSettings();
    else if(state.test.status==='typing')startTest();
    else openTestSettings();
  }
  if(state.currentView==='dashboard'&&state.activeTab==='tests'&&state.test.status==='finished'){
    if(e.key==='Tab'||e.key==='Enter'){e.preventDefault();startTest();}
  }
});
function init(){
  loadPrefs();applyPrefs();
  const session=loadSession();
  if(session){state.currentUser=session;showDashboard();}
  else{showWelcomeBot();}
}
window.answerBot=answerBot;window.showAuthScreen=showAuthScreen;window.goHome=goHome;window.introNext=introNext;window.submitAuth=submitAuth;window.toggleAuthMode=toggleAuthMode;window.switchTab=switchTab;window.openLesson=openLesson;window.closeLesson=closeLesson;window.completeLesson=completeLesson;window.startTest=startTest;window.restartSameTest=restartSameTest;window.showResultsTab=showResultsTab;window.toggleBlink=toggleBlink;window.logout=logout;window.continueAsGuest=continueAsGuest;window.promptCreateAccount=promptCreateAccount;window.toggleConsistency=toggleConsistency;window.toggleAfk=toggleAfk;window.switchLbTab=switchLbTab;window.toggleChatbot=toggleChatbot;window.sendChatMessage=sendChatMessage;
init();
</script>
</body>
</html>
