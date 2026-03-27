# formatting text app   
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8"/>  
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
<title>Sam's Text Fixer</title>  
<link href="https://fonts.googleapis.com/css2?family=Lexend:wght@400;600;700&display=swap" rel="stylesheet"/>  
<style>  
  * { box-sizing: border-box; margin: 0; padding: 0; }  
  
  body {  
    font-family: 'Lexend', sans-serif;  
    background: #FFF8F0;  
    color: #1A1A2E;  
    min-height: 100vh;  
    line-height: 1.9;  
    letter-spacing: 0.02em;  
  }  
  
  /* **──** HEADER **──** */  
  header {  
    background: #FFF8F0;  
    border-bottom: 2px solid #F0E6D6;  
    padding: 16px 24px;  
    display: flex;  
    align-items: center;  
    gap: 14px;  
    position: sticky;  
    top: 0;  
    z-index: 100;  
  }  
  .logo-circle {  
    background: #FF7F5C;  
    color: white;  
    width: 44px; height: 44px;  
    border-radius: 14px;  
    display: flex; align-items: center; justify-content: center;  
    font-weight: 700; font-size: 20px;  
    flex-shrink: 0;  
  }  
  header h1 { font-size: 20px; font-weight: 700; color: #1A1A2E; }  
  header p  { font-size: 13px; color: #7A6E64; margin-top: 1px; }  
  
  /* **──** MAIN **──** */  
  main {  
    max-width: 780px;  
    margin: 0 auto;  
    padding: 32px 20px 60px;  
  }  
  
  /* **──** INTRO **──** */  
  .intro { text-align: center; margin-bottom: 36px; }  
  .intro h2 { font-size: 28px; font-weight: 700; margin-bottom: 8px; }  
  .intro p  { font-size: 17px; color: #5A5050; max-width: 520px; margin: 0 auto; }  
  
  /* **──** STEPS **──** */  
  .step-label {  
    display: flex; align-items: center; gap: 10px;  
    margin-bottom: 12px;  
  }  
  .step-num {  
    background: #FF7F5C; color: white;  
    width: 30px; height: 30px; border-radius: 50%;  
    display: flex; align-items: center; justify-content: center;  
    font-weight: 700; font-size: 14px; flex-shrink: 0;  
  }  
  .step-label h3 { font-size: 20px; font-weight: 600; }  
  
  section { margin-bottom: 32px; }  
  
  /* **──** TEXTAREA **──** */  
  textarea {  
    width: 100%;  
    min-height: 180px;  
    padding: 18px;  
    border: 2px solid #E8D8C8;  
    border-radius: 18px;  
    background: white;  
    font-family: 'Lexend', sans-serif;  
    font-size: 16px;  
    line-height: 1.8;  
    color: #1A1A2E;  
    resize: vertical;  
    outline: none;  
    transition: border-color 0.2s;  
  }  
  textarea:focus { border-color: #FF7F5C; }  
  textarea::placeholder { color: #B0A090; }  
  .word-count { text-align: right; font-size: 13px; color: #9A8878; margin-top: 6px; }  
  
  /* **──** TEMPLATE CARDS **──** */  
  .template-grid {  
    display: grid;  
    grid-template-columns: repeat(3, 1fr);  
    gap: 12px;  
  }  
  @media (max-width: 560px) {  
    .template-grid { grid-template-columns: 1fr; }  
  }  
  .template-card {  
    border: 2px solid #E8D8C8;  
    border-radius: 18px;  
    padding: 18px;  
    background: white;  
    cursor: pointer;  
    transition: all 0.18s ease;  
    text-align: left;  
  }  
  .template-card:hover { border-color: #FF7F5C; background: #FFF3EE; }  
  .template-card.selected {  
    border-color: #FF7F5C;  
    background: #FFF3EE;  
    box-shadow: 0 4px 16px rgba(255,127,92,0.18);  
  }  
  .template-icon { font-size: 28px; margin-bottom: 8px; }  
  .template-name { font-size: 16px; font-weight: 700; color: #1A1A2E; }  
  .template-desc { font-size: 13px; color: #7A6E64; margin-top: 3px; line-height: 1.5; }  
  .template-size { font-size: 12px; color: #FF7F5C; font-weight: 600; margin-top: 5px; }  
  
  /* **──** NAME INPUT **──** */  
  .name-input {  
    width: 100%; max-width: 360px;  
    padding: 14px 18px;  
    border: 2px solid #E8D8C8;  
    border-radius: 14px;  
    background: white;  
    font-family: 'Lexend', sans-serif;  
    font-size: 16px;  
    color: #1A1A2E;  
    outline: none;  
    transition: border-color 0.2s;  
  }  
  .name-input:focus { border-color: #FF7F5C; }  
  
  /* **──** BIG BUTTON **──** */  
  .btn-format {  
    display: inline-flex; align-items: center; gap: 10px;  
    background: #FF7F5C; color: white;  
    border: none; border-radius: 18px;  
    padding: 18px 40px;  
    font-family: 'Lexend', sans-serif;  
    font-size: 18px; font-weight: 700;  
    cursor: pointer;  
    transition: all 0.18s ease;  
    box-shadow: 0 4px 20px rgba(255,127,92,0.35);  
    min-height: 56px;  
    width: 100%;  
    justify-content: center;  
  }  
  .btn-format:hover { background: #e86e4d; transform: translateY(-1px); }  
  .btn-format:active { transform: translateY(0); }  
  .btn-format:disabled { opacity: 0.4; cursor: not-allowed; transform: none; }  
  
  /* **──** ACTION BUTTONS (result screen) **──** */  
  .action-row {  
    display: flex; flex-wrap: wrap; gap: 12px;  
    justify-content: center; margin-bottom: 28px;  
  }  
  .btn-copy {  
    display: inline-flex; align-items: center; gap: 8px;  
    background: #FF7F5C; color: white;  
    border: none; border-radius: 14px;  
    padding: 14px 28px;  
    font-family: 'Lexend', sans-serif;  
    font-size: 16px; font-weight: 700;  
    cursor: pointer;  
    transition: all 0.18s;  
    box-shadow: 0 4px 16px rgba(255,127,92,0.28);  
    min-height: 48px;  
  }  
  .btn-copy:hover { background: #e86e4d; }  
  .btn-copy.copied { background: #4CAF50; }  
  
  .btn-print, .btn-reset {  
    display: inline-flex; align-items: center; gap: 8px;  
    background: white; color: #1A1A2E;  
    border: 2px solid #E8D8C8; border-radius: 14px;  
    padding: 14px 28px;  
    font-family: 'Lexend', sans-serif;  
    font-size: 16px; font-weight: 600;  
    cursor: pointer;  
    transition: all 0.18s;  
    min-height: 48px;  
  }  
  .btn-print:hover { border-color: #FF7F5C; color: #FF7F5C; }  
  .btn-reset:hover { border-color: #e05050; color: #e05050; }  
  
  /* **──** SUCCESS BADGE **──** */  
  .success-badge {  
    display: inline-flex; align-items: center; gap: 8px;  
    background: #FFD16620; color: #8B6914;  
    padding: 8px 18px; border-radius: 99px;  
    font-size: 14px; font-weight: 600;  
    margin-bottom: 12px;  
  }  
  
  /* **──** CANVAS **──** */  
  #result-section { display: none; }  
  #result-section.visible { display: block; }  
  
  .canvas-wrap {  
    display: flex; justify-content: center;  
  }  
  
  .canvas {  
    background: white;  
    border: 2px solid #E8D8C8;  
    border-radius: 24px;  
    padding: 36px;  
    box-shadow: 0 8px 32px rgba(0,0,0,0.08);  
    width: 100%;  
    line-height: 1.9;  
    letter-spacing: 0.02em;  
  }  
  .canvas.sticky  { max-width: 400px; font-size: 15px; }  
  .canvas.medium  { max-width: 640px; font-size: 17px; }  
  .canvas.large   { max-width: 780px; font-size: 17px; }  
  
  /* **──** Canvas Logo **──** */  
  .canvas-logo {  
    text-align: center;  
    padding-bottom: 20px;  
    margin-bottom: 24px;  
    border-bottom: 2px solid #F0E6D6;  
  }  
  .canvas-logo-pill {  
    display: inline-flex; align-items: center; gap: 8px;  
    background: #FFF3EE; color: #FF7F5C;  
    padding: 8px 20px; border-radius: 99px;  
    font-weight: 700; font-size: 15px;  
  }  
  
  /* **──** Canvas Content **──** */  
  .c-heading1 { font-size: 1.4em; font-weight: 700; margin: 20px 0 6px; color: #1A1A2E; }  
  .c-heading2 { font-size: 1.2em; font-weight: 700; margin: 16px 0 4px; color: #1A1A2E; }  
  .c-heading3 { font-size: 1.05em; font-weight: 700; margin: 12px 0 4px; color: #1A1A2E; }  
  .c-para { margin: 6px 0; color: #1A1A2E; }  
  
  .c-bullet {  
    display: flex; align-items: flex-start; gap: 12px;  
    margin: 5px 0;  
  }  
  .c-bullet-dot {  
    color: #FF7F5C; font-size: 1.2em; flex-shrink: 0; margin-top: 2px;  
  }  
  
  .c-numbered {  
    display: flex; align-items: flex-start; gap: 12px;  
    margin: 7px 0;  
  }  
  .c-num-circle {  
    background: #FF7F5C; color: white;  
    width: 28px; height: 28px; border-radius: 50%;  
    display: flex; align-items: center; justify-content: center;  
    font-weight: 700; font-size: 13px;  
    flex-shrink: 0; margin-top: 3px;  
  }  
  
  /* **──** PRINT **──** */  
  @media print {  
    header, .action-row, #input-section, .intro { display: none !important; }  
    body { background: white; }  
    .canvas { box-shadow: none; border: 1px solid #ddd; }  
  }  
</style>  
</head>  
<body>  
  
<!-- HEADER -->  
<header>  
  <div class="logo-circle">S</div>  
  <div>  
    <h1>Sam's Text Fixer</h1>  
    <p>Paste messy text → Get clean, easy-to-read output</p>  
  </div>  
</header>  
  
<main>  
  
  <!-- **════** INPUT SECTION **════** -->  
  <div id="input-section">  
  
    <div class="intro">  
      <h2>Clean up your text 🧹</h2>  
      <p>Paste any messy AI text below. Pick a size. Get it clean and easy to read.</p>  
    </div>  
  
    <!-- STEP 1: Paste -->  
    <section>  
      <div class="step-label">  
        <div class="step-num">1</div>  
        <h3>Paste your text here</h3>  
      </div>  
      <textarea id="raw-text"  
        placeholder="Paste any text here — from Copilot, ChatGPT, a website, anywhere. Don't worry how messy it looks. I'll clean it up for you! ✨"></textarea>  
      <div class="word-count" id="word-count"></div>  
    </section>  
  
    <!-- STEP 2: Canvas Size -->  
    <section>  
      <div class="step-label">  
        <div class="step-num">2</div>  
        <h3>Pick a canvas size</h3>  
      </div>  
      <div class="template-grid">  
        <div class="template-card" id="card-sticky" onclick="selectSize('sticky')">  
          <div class="template-icon">📌</div>  
          <div class="template-name">Sticky Note</div>  
          <div class="template-desc">Short ideas, quick reminders, small snippets</div>  
          <div class="template-size">Up to ~50 words</div>  
        </div>  
        <div class="template-card selected" id="card-medium" onclick="selectSize('medium')">  
          <div class="template-icon">📋</div>  
          <div class="template-name">Medium Page</div>  
          <div class="template-desc">One section of steps, a paragraph or two</div>  
          <div class="template-size">Up to ~200 words</div>  
        </div>  
        <div class="template-card" id="card-large" onclick="selectSize('large')">  
          <div class="template-icon">📄</div>  
          <div class="template-name">Full Document</div>  
          <div class="template-desc">Long AI replies, big lists, full sections</div>  
          <div class="template-size">Up to ~1000 words</div>  
        </div>  
      </div>  
    </section>  
  
    <!-- STEP 3: Your Name -->  
    <section>  
      <div class="step-label">  
        <div class="step-num">3</div>  
        <h3>Your name on the card <span style="font-weight:400;font-size:16px;color:#9A8878">(optional)</span></h3>  
      </div>  
      <input class="name-input" id="brand-name" type="text" value="Sam's Text Fixer" placeholder="Sam's Text Fixer"/>  
    </section>  
  
    <!-- FORMAT BUTTON -->  
    <section style="padding-bottom: 20px;">  
      <button class="btn-format" onclick="formatText()" id="format-btn" disabled>  
        ✨ Clean &amp; Format My Text →  
      </button>  
    </section>  
  
  </div><!-- end input-section -->  
  
  
  <!-- **════** RESULT SECTION **════** -->  
  <div id="result-section">  
  
    <div style="text-align:center; margin-bottom: 24px;">  
      <div class="success-badge">✅ All cleaned up!</div>  
      <h2 style="font-size:26px; font-weight:700; margin-bottom:6px;">Here's your clean text</h2>  
      <p style="color:#7A6E64; font-size:16px;">Easy to read, no clutter — just your words.</p>  
    </div>  
  
    <div class="action-row">  
      <button class="btn-copy" id="copy-btn" onclick="copyText()">📋 Copy Clean Text</button>  
      <button class="btn-print" onclick="window.print()">🖨️ Print / Save</button>  
      <button class="btn-reset" onclick="resetApp()">🔄 Start Over</button>  
    </div>  
  
    <div class="canvas-wrap">  
      <div class="canvas medium" id="output-canvas">  
        <!-- filled by JS -->  
      </div>  
    </div>  
  
    <div class="action-row" style="margin-top: 28px;">  
      <button class="btn-copy" id="copy-btn2" onclick="copyText()">📋 Copy Clean Text</button>  
      <button class="btn-print" onclick="window.print()">🖨️ Print / Save</button>  
      <button class="btn-reset" onclick="resetApp()">🔄 Start Over</button>  
    </div>  
  
  </div><!-- end result-section -->  
  
</main>  
  
<script>  
  let selectedSize = 'medium';  
  let cleanedBlocks = [];  
  
  // **──** Word count live update **──**  
  document.getElementById('raw-text').addEventListener('input', function() {  
    const words = this.value.trim().split(/\s+/).filter(Boolean).length;  
    const wc = document.getElementById('word-count');  
    wc.textContent = words > 0 ? words + ' words' : '';  
    document.getElementById('format-btn').disabled = this.value.trim().length === 0;  
  });  
  
  // **──** Select canvas size **──**  
  function selectSize(size) {  
    selectedSize = size;  
    ['sticky','medium','large'].forEach(s => {  
      document.getElementById('card-'+s).classList.toggle('selected', s === size);  
    });  
  }  
  
  // **──** Clean inline markdown **──**  
  function cleanInline(text) {  
    return text  
      .replace(/\*\*([^*]+)\*\*/g, '$1')  
      .replace(/\*([^*]+)\*/g, '$1')  
      .replace(/`([^`]+)`/g, '$1')  
      .replace(/~~([^~]+)~~/g, '$1')  
      .replace(/_{2}([^_]+)_{2}/g, '$1')  
      .replace(/_([^_]+)_/g, '$1')  
      .replace(/\[([^\]]+)\]\([^)]+\)/g, '$1')  
      .replace(/🌸/g, '')  
      .trim();  
  }  
  
  // **──** Parse raw text into blocks **──**  
  function parseText(raw) {  
    const lines = raw.split('\n');  
    const blocks = [];  
  
    for (let line of lines) {  
      line = line.trim();  
      if (!line) continue;  
  
      // Headings: ## or ###   
      if (/^#{1,3}\s+/.test(line)) {  
        const level = (line.match(/^(#+)/) || ['#'])[0].length;  
        const text = line.replace(/^#+\s+/, '').replace(/\*\*/g,'').trim();  
        blocks.push({ type: 'heading', level, text });  
        continue;  
      }  
  
      // Bold-only line = heading  
      if (/^\*\*[^*]+\*\*[:\s]*$/.test(line)) {  
        const text = line.replace(/\*\*/g,'').replace(/:$/,'').trim();  
        blocks.push({ type: 'heading', level: 2, text });  
        continue;  
      }  
  
      // Numbered list  
      if (/^\d+[\.\)]\s+/.test(line)) {  
        const text = cleanInline(line.replace(/^\d+[\.\)]\s+/, ''));  
        blocks.push({ type: 'numbered', text });  
        continue;  
      }  
  
      // Bullets  
      if (/^[-*•·✓✔→**►**▸▶]\s+/.test(line)) {  
        const text = cleanInline(line.replace(/^[-*•·✓✔→**►**▸▶]\s+/, ''));  
        blocks.push({ type: 'bullet', text });  
        continue;  
      }  
  
      // Paragraph  
      const text = cleanInline(line);  
      if (text) blocks.push({ type: 'paragraph', text });  
    }  
  
    // Merge consecutive paragraphs  
    const merged = [];  
    for (let i = 0; i < blocks.length; i++) {  
      if (blocks[i].type === 'paragraph') {  
        let combined = blocks[i].text;  
        while (i+1 < blocks.length && blocks[i+1].type === 'paragraph') {  
          combined += ' ' + blocks[++i].text;  
        }  
        merged.push({ type: 'paragraph', text: combined });  
      } else {  
        merged.push(blocks[i]);  
      }  
    }  
    return merged;  
  }  
  
  // **──** Render blocks to HTML **──**  
  function renderBlocks(blocks) {  
    let html = '';  
    let numCount = 0;  
  
    for (const b of blocks) {  
      if (b.type === 'heading') {  
        const cls = `c-heading${b.level}`;  
        html += `<div class="${cls}">${escHtml(b.text)}</div>`;  
      } else if (b.type === 'bullet') {  
        html += `<div class="c-bullet"><span class="c-bullet-dot">•</span><span>${escHtml(b.text)}</span></div>`;  
      } else if (b.type === 'numbered') {  
        numCount++;  
        html += `<div class="c-numbered"><div class="c-num-circle">${numCount}</div><span>${escHtml(b.text)}</span></div>`;  
      } else {  
        html += `<p class="c-para">${escHtml(b.text)}</p>`;  
      }  
    }  
    return html;  
  }  
  
  function escHtml(str) {  
    return str  
      .replace(/&/g,'&amp;')  
      .replace(/</g,'&lt;')  
      .replace(/>/g,'&gt;')  
      .replace(/"/g,'&quot;');  
  }  
  
  // **──** Main format function **──**  
  function formatText() {  
    const raw = document.getElementById('raw-text').value;  
    if (!raw.trim()) return;  
  
    cleanedBlocks = parseText(raw);  
    const brandName = document.getElementById('brand-name').value || "Sam's Text Fixer";  
  
    const canvas = document.getElementById('output-canvas');  
    canvas.className = 'canvas ' + selectedSize;  
  
    const logoHtml = `  
      <div class="canvas-logo">  
        <div class="canvas-logo-pill">✨ ${escHtml(brandName)}</div>  
      </div>  
    `;  
  
    canvas.innerHTML = logoHtml + renderBlocks(cleanedBlocks);  
  
    // Show result, hide input  
    document.getElementById('input-section').style.display = 'none';  
    document.getElementById('result-section').classList.add('visible');  
    window.scrollTo({ top: 0, behavior: 'smooth' });  
  }  
  
  // **──** Copy to clipboard **──**  
  function copyText() {  
    const plain = cleanedBlocks.map(b => {  
      if (b.type === 'heading') return '\n' + b.text.toUpperCase() + '\n';  
      if (b.type === 'bullet')  return '  • ' + b.text;  
      if (b.type === 'numbered') return '  ' + b.text;  
      return b.text;  
    }).join('\n');  
  
    navigator.clipboard.writeText(plain).then(() => {  
      ['copy-btn','copy-btn2'].forEach(id => {  
        const btn = document.getElementById(id);  
        if (btn) {  
          btn.textContent = '✅ Copied!';  
          btn.classList.add('copied');  
          setTimeout(() => {  
            btn.innerHTML = '📋 Copy Clean Text';  
            btn.classList.remove('copied');  
          }, 2500);  
        }  
      });  
    }).catch(() => {  
      // fallback for older browsers  
      const ta = document.createElement('textarea');  
      ta.value = plain;  
      document.body.appendChild(ta);  
      ta.select();  
      document.execCommand('copy');  
      document.body.removeChild(ta);  
      alert('Copied! ✅');  
    });  
  }  
  
  // **──** Reset **──**  
  function resetApp() {  
    document.getElementById('input-section').style.display = 'block';  
    document.getElementById('result-section').classList.remove('visible');  
    document.getElementById('raw-text').value = '';  
    document.getElementById('word-count').textContent = '';  
    document.getElementById('format-btn').disabled = true;  
    cleanedBlocks = [];  
    window.scrollTo({ top: 0, behavior: 'smooth' });  
  }  
</script>  
  
</body>  
</html>  
