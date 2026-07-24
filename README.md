<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>VEIL // Lua Obfuscator</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=JetBrains+Mono:wght@400;500;600&family=Rajdhani:wght@500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --void:#03050a;
    --panel:#0a0f1e;
    --panel-2:#0d1428;
    --line:#1b2744;
    --cyan:#3fd0ff;
    --cyan-dim:#1c7fa3;
    --violet:#7c5cff;
    --text:#dbe6ff;
    --muted:#5f7099;
    --danger:#ff5c7a;
    --good:#4dffb0;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;background:var(--void);color:var(--text);font-family:'Rajdhani',sans-serif;overflow-x:hidden;}
  body{
    background:
      radial-gradient(circle at 15% 0%, rgba(63,208,255,0.08), transparent 40%),
      radial-gradient(circle at 85% 100%, rgba(124,92,255,0.10), transparent 45%),
      var(--void);
    min-height:100vh;
  }
  ::selection{background:rgba(63,208,255,0.35);}
  ::-webkit-scrollbar{width:10px;height:10px;}
  ::-webkit-scrollbar-track{background:var(--panel);}
  ::-webkit-scrollbar-thumb{background:var(--cyan-dim);border-radius:6px;}

  .grid-overlay{
    position:fixed;inset:0;pointer-events:none;z-index:0;
    background-image:
      linear-gradient(rgba(63,208,255,0.035) 1px, transparent 1px),
      linear-gradient(90deg, rgba(63,208,255,0.035) 1px, transparent 1px);
    background-size:42px 42px;
    mask-image:radial-gradient(ellipse at 50% 0%, black 0%, transparent 70%);
  }

  header{
    position:relative;z-index:1;
    padding:38px 24px 22px;
    text-align:center;
    border-bottom:1px solid var(--line);
  }
  .brand-row{
    display:flex;align-items:center;justify-content:center;gap:14px;
  }
  .glyph{
    width:34px;height:34px;flex-shrink:0;
    border:2px solid var(--cyan);
    border-radius:8px;
    display:flex;align-items:center;justify-content:center;
    font-family:'Orbitron',sans-serif;font-weight:900;color:var(--cyan);
    box-shadow:0 0 18px rgba(63,208,255,0.55), inset 0 0 10px rgba(63,208,255,0.25);
    transform:rotate(45deg);
    animation:spin-slow 12s linear infinite;
  }
  .glyph span{transform:rotate(-45deg);font-size:16px;}
  @keyframes spin-slow{ to { transform:rotate(405deg); } }
  h1{
    font-family:'Orbitron',sans-serif;
    font-weight:900;
    font-size:clamp(28px, 6vw, 46px);
    letter-spacing:6px;
    margin:0;
    color:#eaf6ff;
    text-shadow:0 0 22px rgba(63,208,255,0.65), 0 0 60px rgba(124,92,255,0.25);
  }
  h1 em{
    font-style:normal;
    color:var(--cyan);
  }
  .tagline{
    margin-top:10px;
    color:var(--muted);
    font-size:14px;
    letter-spacing:3px;
    text-transform:uppercase;
    font-weight:600;
  }
  .tagline b{color:var(--violet);font-weight:700;}

  main{
    position:relative;z-index:1;
    max-width:1400px;
    margin:0 auto;
    padding:28px 20px 60px;
  }

  .options-bar{
    display:flex;flex-wrap:wrap;gap:10px;
    justify-content:center;
    margin-bottom:26px;
  }
  .opt{
    display:flex;align-items:center;gap:8px;
    background:var(--panel);
    border:1px solid var(--line);
    padding:9px 16px;
    border-radius:999px;
    font-size:13px;
    font-weight:600;
    letter-spacing:0.5px;
    color:var(--muted);
    cursor:pointer;
    user-select:none;
    transition:all .18s ease;
  }
  .opt:hover{border-color:var(--cyan-dim);color:var(--text);}
  .opt input{accent-color:var(--cyan);width:15px;height:15px;cursor:pointer;}
  .opt.active{color:var(--cyan);border-color:var(--cyan);box-shadow:0 0 14px rgba(63,208,255,0.25);}

  .panels{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:22px;
    align-items:stretch;
  }
  @media (max-width:900px){
    .panels{grid-template-columns:1fr;}
  }

  .panel{
    background:linear-gradient(180deg, var(--panel), var(--panel-2));
    border:1px solid var(--line);
    border-radius:14px;
    display:flex;flex-direction:column;
    overflow:hidden;
    position:relative;
    min-height:420px;
  }
  .panel::before{
    content:'';position:absolute;inset:0;border-radius:14px;padding:1px;
    background:linear-gradient(135deg, rgba(63,208,255,0.25), transparent 40%, rgba(124,92,255,0.2));
    -webkit-mask:linear-gradient(#000 0 0) content-box, linear-gradient(#000 0 0);
    -webkit-mask-composite:xor;mask-composite:exclude;
    pointer-events:none;
  }
  .panel-head{
    display:flex;align-items:center;justify-content:space-between;
    padding:14px 18px;
    border-bottom:1px solid var(--line);
    font-family:'Orbitron',sans-serif;
    font-size:12px;letter-spacing:2px;text-transform:uppercase;color:var(--muted);
  }
  .panel-head .dot{width:8px;height:8px;border-radius:50%;background:var(--cyan);box-shadow:0 0 8px var(--cyan);margin-right:8px;display:inline-block;}
  .stat{font-family:'JetBrains Mono',monospace;font-size:11px;color:var(--cyan-dim);}

  textarea, .output-code{
    flex:1;
    width:100%;
    background:transparent;
    border:none;
    outline:none;
    resize:none;
    padding:18px;
    color:var(--text);
    font-family:'JetBrains Mono',monospace;
    font-size:13px;
    line-height:1.6;
    min-height:340px;
  }
  .output-code{
    white-space:pre-wrap;word-break:break-all;overflow-y:auto;color:var(--good);
  }
  textarea::placeholder{color:#2c3a5c;}

  .panel-foot{
    padding:14px 18px;
    border-top:1px solid var(--line);
    display:flex;gap:10px;flex-wrap:wrap;
  }

  button.action{
    font-family:'Orbitron',sans-serif;
    font-weight:700;
    font-size:13px;
    letter-spacing:2px;
    text-transform:uppercase;
    padding:13px 22px;
    border-radius:9px;
    border:1px solid var(--cyan);
    background:rgba(63,208,255,0.08);
    color:var(--cyan);
    cursor:pointer;
    transition:all .2s ease;
    flex:1;
    min-width:150px;
  }
  button.action:hover{
    background:var(--cyan);
    color:#02131c;
    box-shadow:0 0 24px rgba(63,208,255,0.65);
  }
  button.action:active{transform:scale(0.98);}
  button.action.secondary{
    border-color:var(--violet);
    color:var(--violet);
    background:rgba(124,92,255,0.08);
  }
  button.action.secondary:hover{
    background:var(--violet);
    color:#0b0620;
    box-shadow:0 0 24px rgba(124,92,255,0.6);
  }
  button.action:disabled{opacity:0.35;cursor:not-allowed;box-shadow:none;background:transparent;}

  .obf-cta{
    display:flex;justify-content:center;margin:26px 0;
  }
  .obf-cta button{
    font-family:'Orbitron',sans-serif;
    font-weight:900;
    font-size:16px;
    letter-spacing:4px;
    text-transform:uppercase;
    padding:18px 54px;
    border-radius:14px;
    border:1px solid var(--cyan);
    background:linear-gradient(135deg, rgba(63,208,255,0.15), rgba(124,92,255,0.15));
    color:#eaf6ff;
    cursor:pointer;
    position:relative;
    overflow:hidden;
    box-shadow:0 0 30px rgba(63,208,255,0.35), inset 0 0 20px rgba(63,208,255,0.08);
    transition:transform .15s ease, box-shadow .2s ease;
  }
  .obf-cta button:hover{
    transform:translateY(-2px);
    box-shadow:0 0 46px rgba(63,208,255,0.55), inset 0 0 26px rgba(63,208,255,0.15);
  }
  .obf-cta button:active{transform:translateY(0px) scale(0.98);}
  .obf-cta button::after{
    content:'';position:absolute;top:0;left:-60%;width:40%;height:100%;
    background:linear-gradient(120deg, transparent, rgba(255,255,255,0.25), transparent);
    animation:sweep 2.6s ease-in-out infinite;
  }
  @keyframes sweep{ 0%{left:-60%;} 100%{left:120%;} }

  .toast{
    position:fixed;bottom:26px;left:50%;transform:translateX(-50%) translateY(20px);
    background:var(--panel);border:1px solid var(--cyan);color:var(--cyan);
    padding:12px 22px;border-radius:10px;font-weight:600;font-size:14px;
    box-shadow:0 0 24px rgba(63,208,255,0.4);
    opacity:0;pointer-events:none;transition:all .3s ease;z-index:50;
    font-family:'JetBrains Mono',monospace;
  }
  .toast.show{opacity:1;transform:translateX(-50%) translateY(0);}

  footer{
    text-align:center;
    padding:30px 20px 50px;
    color:var(--muted);
    font-size:13px;
    position:relative;z-index:1;
  }
  .signature{
    font-family:'Orbitron',sans-serif;
    font-size:15px;
    letter-spacing:2px;
    color:var(--cyan);
    text-shadow:0 0 16px rgba(63,208,255,0.6);
  }
</style>
</head>
<body>
<div class="grid-overlay"></div>

<header>
  <div class="brand-row">
    <div class="glyph"><span>V</span></div>
    <h1>V<em>E</em>IL</h1>
  </div>
  <div class="tagline">Client-Side Lua / Luau Obfuscation Engine — <b>Zero Server. Zero Trace.</b></div>
</header>

<main>
  <div class="panels">
    <div class="panel">
      <div class="panel-head">
        <span><span class="dot"></span>SOURCE INPUT</span>
        <span class="stat" id="inStat">0 chars</span>
      </div>
      <textarea id="inputCode" placeholder="-- Paste your raw Lua / Luau script here...
local function greet(name)
    print('Hello, ' .. name)
end

greet('world')"></textarea>
      <div class="panel-foot">
        <button class="action secondary" id="clearBtn">Clear</button>
        <button class="action secondary" id="sampleBtn">Load Sample</button>
      </div>
    </div>

    <div class="panel">
      <div class="panel-head">
        <span><span class="dot" style="background:var(--violet);box-shadow:0 0 8px var(--violet);"></span>OBFUSCATED PAYLOAD</span>
        <span class="stat" id="outStat">awaiting input</span>
      </div>
      <div class="output-code" id="outputCode">// Output will materialize here once obfuscated.</div>
      <div class="panel-foot">
        <button class="action" id="copyBtn" style="display:none;">Copy Payload</button>
        <button class="action secondary" id="downloadBtn" style="display:none;">Download .lua</button>
      </div>
    </div>
  </div>

  <div class="obf-cta">
    <button id="obfuscateBtn">⟁ Obfuscate</button>
  </div>
</main>

<footer>
  <div class="signature">Made by Eryndor ✨</div>
  <div style="margin-top:8px;">Always test output in your target runtime before shipping. Obfuscation deters casual reverse-engineering — it is not encryption.</div>
</footer>

<div class="toast" id="toast">Copied to clipboard</div>

<script>
(function(){
"use strict";

/* ============================== LEXER ============================== */

const KEYWORDS = new Set(["and","break","do","else","elseif","end","false","for","function",
  "if","in","local","nil","not","or","repeat","return","then","true","until","while"]);

function tokenize(src){
  const tokens=[]; let i=0; const n=src.length;
  const isDigit=c=>c>='0'&&c<='9';
  const isIdentStart=c=>/[A-Za-z_]/.test(c);
  const isIdentPart=c=>/[A-Za-z0-9_]/.test(c);

  while(i<n){
    const c=src[i];
    if(/\s/.test(c)){
      let j=i; while(j<n && /\s/.test(src[j])) j++;
      tokens.push({type:'ws', value:src.slice(i,j)}); i=j; continue;
    }
    if(c==='-' && src[i+1]==='-'){
      let j=i+2;
      if(src[j]==='['){
        let k=j+1, eq=0;
        while(src[k]==='='){eq++;k++;}
        if(src[k]==='['){
          const close=']'+'='.repeat(eq)+']';
          let end=src.indexOf(close,k+1);
          end = end===-1? n : end+close.length;
          tokens.push({type:'comment', value:src.slice(i,end)}); i=end; continue;
        }
      }
      let end=src.indexOf('\n', j); end = end===-1? n : end;
      tokens.push({type:'comment', value:src.slice(i,end)}); i=end; continue;
    }
    if(c==='[' && (src[i+1]==='[' || src[i+1]==='=')){
      let k=i+1, eq=0;
      while(src[k]==='='){eq++;k++;}
      if(src[k]==='['){
        const close=']'+'='.repeat(eq)+']';
        let end=src.indexOf(close,k+1);
        end = end===-1? n : end+close.length;
        tokens.push({type:'longstring', value:src.slice(i,end)}); i=end; continue;
      }
    }
    if(c==='"' || c==="'"){
      const quote=c; let j=i+1;
      while(j<n && src[j]!==quote){
        if(src[j]==='\\'){ j+=2; continue; }
        j++;
      }
      j++;
      tokens.push({type:'string', value:src.slice(i,j)}); i=j; continue;
    }
    if(isDigit(c) || (c==='.' && isDigit(src[i+1]))){
      let j=i;
      if(c==='0' && (src[i+1]==='x'||src[i+1]==='X')){
        j=i+2; while(j<n && /[0-9a-fA-F]/.test(src[j])) j++;
      } else {
        while(j<n && isDigit(src[j])) j++;
        if(src[j]==='.'){ j++; while(j<n && isDigit(src[j])) j++; }
        if(src[j]==='e'||src[j]==='E'){ j++; if(src[j]==='+'||src[j]==='-') j++; while(j<n&&isDigit(src[j])) j++; }
      }
      tokens.push({type:'number', value:src.slice(i,j)}); i=j; continue;
    }
    if(isIdentStart(c)){
      let j=i+1; while(j<n && isIdentPart(src[j])) j++;
      const word=src.slice(i,j);
      tokens.push({type:KEYWORDS.has(word)?'keyword':'ident', value:word}); i=j; continue;
    }
    const three=src.slice(i,i+3), two=src.slice(i,i+2);
    if(three==='...'){ tokens.push({type:'op',value:three}); i+=3; continue; }
    if(['==','~=','<=','>=','..','::'].includes(two)){ tokens.push({type:'op',value:two}); i+=2; continue; }
    tokens.push({type:'op', value:c}); i++;
  }
  return tokens;
}

function skipWs(tokens,idx){
  while(tokens[idx] && (tokens[idx].type==='ws'||tokens[idx].type==='comment')) idx++;
  return idx;
}

/* ============================== BUILTIN GUARD LIST ============================== */

const BUILTIN_GLOBALS = new Set([
  "_G","_ENV","self","print","warn","error","assert","pcall","xpcall","select","type","tostring",
  "tonumber","rawget","rawset","rawequal","rawlen","setmetatable","getmetatable","pairs","ipairs",
  "next","unpack","require","load","loadstring","loadfile","dofile","collectgarbage","newproxy",
  "string","table","math","os","io","coroutine","utf8","bit32","bit","debug",
  "game","workspace","script","plugin","shared","wait","spawn","delay","tick","time","typeof",
  "Instance","Vector2","Vector3","CFrame","Color3","BrickColor","UDim","UDim2","Ray","Region3",
  "NumberSequence","NumberSequenceKeypoint","ColorSequence","ColorSequenceKeypoint","NumberRange",
  "PhysicalProperties","Faces","Axes","Enum","TweenInfo","Random","DateTime","task","settings",
  "AddCSLuaFile","include","resource","hook","timer","net","util","RunConsoleCommand","concommand",
  "cvars","file","http","sql","Vector","Angle","Entity","Player","ents","player","team","GAMEMODE",
  "GM","umsg","gmod","RegisterNetEvent","TriggerEvent","TriggerServerEvent","TriggerClientEvent",
  "AddEventHandler","Citizen","exports","GetCurrentResourceName","CreateThread","Wait",
  "PlayerPedId","GetEntityCoords","vector3","vector2","VENV","Enum"
]);

/* ============================== ALIAS GENERATOR ============================== */

function makeAliasGenerator(){
  const alphabet=['I','l'];
  let counter=0; const used=new Set();
  function base(n){
    let s=''; let m=n+1;
    while(m>0){ m--; s=alphabet[m%2]+s; m=Math.floor(m/2); }
    return s;
  }
  return function next(){
    let alias;
    do{
      let s=base(counter); counter++;
      const prefix = Math.random()<0.4 ? '_' : '';
      const suffix = Math.random()<0.3 ? '_' : '';
      alias = prefix+s+suffix;
    } while(used.has(alias));
    used.add(alias);
    return alias;
  };
}

/* ============================== LOCAL NAME COLLECTION ============================== */

function collectLocalNames(tokens){
  const names=new Set();
  for(let i=0;i<tokens.length;i++){
    const t=tokens[i];
    if(t.type!=='keyword') continue;
    if(t.value==='local'){
      let j=skipWs(tokens,i+1);
      if(tokens[j] && tokens[j].type==='keyword' && tokens[j].value==='function'){
        j=skipWs(tokens,j+1);
        if(tokens[j] && tokens[j].type==='ident') names.add(tokens[j].value);
        j=skipWs(tokens,j+1);
        if(tokens[j] && tokens[j].value==='('){
          j++;
          while(tokens[j] && tokens[j].value!==')'){
            if(tokens[j].type==='ident' && tokens[j].value!=='self') names.add(tokens[j].value);
            j++;
          }
        }
      } else {
        while(tokens[j] && tokens[j].type==='ident'){
          names.add(tokens[j].value);
          j=skipWs(tokens,j+1);
          if(tokens[j] && tokens[j].value===','){ j=skipWs(tokens,j+1); continue; }
          break;
        }
      }
    } else if(t.value==='function'){
      let j=skipWs(tokens,i+1);
      while(tokens[j] && tokens[j].type==='ident'){
        const save=j;
        j=skipWs(tokens,j+1);
        if(tokens[j] && (tokens[j].value==='.'||tokens[j].value===':')){
          j=skipWs(tokens,j+1); continue;
        }
        j=save+1; break;
      }
      j=skipWs(tokens,j);
      if(tokens[j] && tokens[j].value==='('){
        j++;
        while(tokens[j] && tokens[j].value!==')'){
          if(tokens[j].type==='ident' && tokens[j].value!=='self') names.add(tokens[j].value);
          j++;
        }
      }
    } else if(t.value==='for'){
      let j=skipWs(tokens,i+1);
      while(tokens[j] && tokens[j].type==='ident'){
        names.add(tokens[j].value);
        j=skipWs(tokens,j+1);
        if(tokens[j] && tokens[j].value===','){ j=skipWs(tokens,j+1); continue; }
        break;
      }
    }
  }
  for(const b of BUILTIN_GLOBALS) names.delete(b);
  names.delete('self');
  return names;
}

function renameTokens(tokens, nameMap){
  const out = tokens.map(t=>({type:t.type, value:t.value}));
  for(let i=0;i<out.length;i++){
    const t=out[i];
    if(t.type==='ident' && nameMap.has(t.value)){
      let p=i-1;
      while(p>=0 && (out[p].type==='ws'||out[p].type==='comment')) p--;
      if(p>=0 && out[p].type==='op' && (out[p].value==='.'||out[p].value===':')) continue;
      t.value = nameMap.get(t.value);
    }
  }
  return out;
}

/* ============================== TOP-LEVEL STATEMENT SPLITTER ============================== */

function splitTopLevel(tokens){
  const chunks=[]; let current=[]; let depth=0; let skipNextDo=false;
  for(let i=0;i<tokens.length;i++){
    const t=tokens[i];
    if(t.type==='comment') continue;
    if(t.type==='ws'){
      if(depth===0 && t.value.includes('\n') && current.some(x=>x.type!=='ws')){
        chunks.push(current); current=[];
      }
      continue;
    }
    if(t.type==='keyword'){
      switch(t.value){
        case 'if': depth++; break;
        case 'for': depth++; skipNextDo=true; break;
        case 'while': depth++; skipNextDo=true; break;
        case 'function': depth++; break;
        case 'repeat': depth++; break;
        case 'do': if(skipNextDo){skipNextDo=false;} else depth++; break;
        case 'end': depth=Math.max(0,depth-1); break;
        case 'until': depth=Math.max(0,depth-1); break;
      }
    }
    current.push(t);
    if(t.type==='op' && t.value===';' && depth===0){
      chunks.push(current); current=[];
    }
  }
  if(current.some(x=>x.type!=='ws')) chunks.push(current);
  return chunks.filter(c=>c.length>0);
}

/* ============================== STRING / NUMBER HELPERS ============================== */

function luaUnescape(raw){
  const inner = raw.slice(1,-1);
  const out=[];
  for(let i=0;i<inner.length;i++){
    const c=inner[i];
    if(c==='\\'){
      const nx=inner[i+1];
      const map={n:10,t:9,r:13,a:7,b:8,f:12,v:11,'\\':92,'"':34,"'":39};
      if(nx==='\n'){ out.push(10); i++; continue; }
      if(nx in map){ out.push(map[nx]); i++; continue; }
      if(nx>='0'&&nx<='9'){
        let j=i+1,num='';
        while(j<inner.length && num.length<3 && inner[j]>='0'&&inner[j]<='9'){num+=inner[j];j++;}
        out.push(parseInt(num,10)%256); i=j-1; continue;
      }
      if(nx==='x'){ out.push(parseInt(inner.slice(i+2,i+4),16)||0); i+=3; continue; }
      if(nx==='z'){ let j=i+2; while(j<inner.length && /\s/.test(inner[j])) j++; i=j-1; continue; }
      out.push(nx.charCodeAt(0)); i++; continue;
    } else out.push(c.charCodeAt(0));
  }
  return out;
}

function luaUnescapeLong(raw){
  let eq=0, k=1;
  while(raw[k]==='='){eq++;k++;}
  const openLen = k+1;
  const closeLen = eq+2;
  let inner = raw.slice(openLen, raw.length-closeLen);
  if(inner[0]==='\n') inner = inner.slice(1);
  const out=[];
  for(let i=0;i<inner.length;i++) out.push(inner.charCodeAt(i)%256);
  return out;
}

function renderNumber(raw){
  if(/^0[xX]/.test(raw) || /[.eE]/.test(raw)) return raw;
  const val = parseInt(raw,10);
  if(!Number.isFinite(val) || val>1e9) return raw;
  // four-term pure integer add/subtract chain — no division, so it stays
  // an exact integer on every Lua version (5.1 through 5.4 and Luau).
  const r1 = 1+Math.floor(Math.random()*60);
  const r2 = 1+Math.floor(Math.random()*60);
  const r3 = 1+Math.floor(Math.random()*60);
  const r4 = 1+Math.floor(Math.random()*60);
  const base = val + r1 + r2 - r3 + r4;
  return `((((${base}-${r1})-${r2})+${r3})-${r4})`;
}

/* ============================== LOCAL-HOIST REWRITE (for flattening) ============================== */

function processChunk(chunkTokens, hoistSet){
  let tokens = chunkTokens;
  const isReturn = tokens[0] && tokens[0].type==='keyword' && tokens[0].value==='return';
  if(tokens[0] && tokens[0].type==='keyword' && tokens[0].value==='local'){
    let j = skipWs(tokens,1);
    if(tokens[j] && tokens[j].type==='keyword' && tokens[j].value==='function'){
      const fnTok = tokens[j];
      const nameIdx = skipWs(tokens,j+1);
      const nameTok = tokens[nameIdx];
      if(nameTok && nameTok.type==='ident'){
        hoistSet.add(nameTok.value);
        const eqTok={type:'op',value:'='};
        tokens = [nameTok, eqTok, fnTok, ...tokens.slice(nameIdx+1)];
      }
    } else {
      let i=1; const names=[];
      while(tokens[i] && tokens[i].type==='ident'){
        names.push(tokens[i]); i++;
        if(tokens[i] && tokens[i].value===','){ i++; continue; }
        break;
      }
      names.forEach(n=>hoistSet.add(n.value));
      if(tokens[i] && tokens[i].value==='='){
        const rebuilt=[];
        names.forEach((n,idx)=>{ rebuilt.push(n); if(idx<names.length-1) rebuilt.push({type:'op',value:','}); });
        rebuilt.push(tokens[i]);
        tokens = rebuilt.concat(tokens.slice(i+1));
      } else {
        tokens = [];
      }
    }
  }
  return {tokens, isReturn};
}

/* ============================== MAIN OBFUSCATE PIPELINE ============================== */

function obfuscate(source, opts){
  let stringPool = [];
  const STRING_KEY = 13 + Math.floor(Math.random()*90);
  // second-round multiplicative key: must be coprime with 256 (odd, not a
  // multiple of any factor sharing with 256) so it is invertible mod 256.
  const MUL_OPTIONS = [3,5,7,11,13,17,19,23,29,31];
  const MUL_INVERSE = {3:171,5:205,7:183,11:163,13:197,17:241,19:27,23:167,29:53,31:33};
  const STRING_MUL = MUL_OPTIONS[Math.floor(Math.random()*MUL_OPTIONS.length)];
  const STRING_MUL_INV = MUL_INVERSE[STRING_MUL];

  function encodeStringToken(bytes){
    stringPool.push(bytes.map(b=>{
      const round1 = (((b + STRING_KEY) % 256) + 256) % 256;
      const round2 = ((round1 * STRING_MUL) % 256 + 256) % 256;
      return round2;
    }));
    return stringPool.length;
  }

  function renderTokens(tokens){
    return tokens.map(t=>{
      if(t.type==='string' && opts.strings) return `IlI_S_CALL(${encodeStringToken(luaUnescape(t.value))})`;
      if(t.type==='longstring' && opts.strings) return `IlI_S_CALL(${encodeStringToken(luaUnescapeLong(t.value))})`;
      if(t.type==='number' && opts.numbers) return renderNumber(t.value);
      return t.value;
    }).join(' ');
  }

  const gen = makeAliasGenerator();

  const tokens0 = tokenize(source);
  let working = tokens0;
  if(opts.rename){
    const localNames = collectLocalNames(tokens0);
    const nameMap = new Map();
    localNames.forEach(nm => nameMap.set(nm, gen()));
    working = renameTokens(tokens0, nameMap);
  }

  const rawChunks = splitTopLevel(working);
  const hoistSet = new Set();
  let branches;
  if(opts.flatten){
    branches = rawChunks.map(c=>{
      const {tokens, isReturn} = processChunk(c, hoistSet);
      if(tokens.length===0) return null;
      return {text: renderTokens(tokens), isReturn};
    }).filter(Boolean);
  } else {
    branches = rawChunks.map(c=>({text: renderTokens(c), isReturn:false}));
  }

  // synthetic identifiers, drawn from the SAME pool as user renames
  const ID = {
    state: gen(), decodeFn: gen(), dataArr: gen(), key: gen(), tmp: gen(), idx: gen(),
    env: gen(), envOk: gen(), envE: gen(),
    lKey: gen(), lBytes: gen(), lChars: gen(), lIdx: gen(), lSrc: gen(), lFn: gen()
  };

  // rewrite the placeholder string-call name into the real generated identifier
  branches.forEach(b=>{ b.text = b.text.split('IlI_S_CALL').join(ID.decodeFn); });

  function junkStatement(){
    const jv = gen();
    const a = 10+Math.floor(Math.random()*900);
    const b = 1+Math.floor(Math.random()*9);
    return `local ${jv}=((${a+b*2}-${b})-${b})`;
  }

  let bodyCode;
  if(opts.flatten && branches.length){
    let pre = hoistSet.size ? `local ${[...hoistSet].join(',')}\n` : '';
    // non-sequential, randomized state values so the dispatcher can't be
    // read off as an obvious 1,2,3... counter at a glance
    const usedIds = new Set(); const ids=[];
    while(ids.length < branches.length){
      const cand = 100 + Math.floor(Math.random()*8900);
      if(usedIds.has(cand)) continue;
      usedIds.add(cand); ids.push(cand);
    }
    let out = `local ${ID.state}=${ids[0]}\nwhile ${ID.state}~=0 do\n`;
    branches.forEach((b,i)=>{
      const n=ids[i];
      const junk = Math.random()<0.6 ? junkStatement()+'\n' : '';
      out += `${i===0?'if':'elseif'} ${ID.state}==${n} then\n${junk}${b.text}\n`;
      if(!b.isReturn){
        const nxt = i===branches.length-1 ? 0 : ids[i+1];
        out += `${ID.state}=${nxt}\n`;
      }
    });
    out += 'end\nend\n';
    bodyCode = pre + out;
  } else {
    bodyCode = branches.map(b=>b.text).join('\n');
  }

  let honeypot='';
  if(opts.honeypot){
    const count = 2+Math.floor(Math.random()*2);
    for(let i=0;i<count;i++){
      const len = 6+Math.floor(Math.random()*12);
      const arr = Array.from({length:len},()=>Math.floor(Math.random()*256));
      const v=gen(), f=gen(), a=gen();
      honeypot += `local ${v}={${arr.join(',')}}\nlocal function ${f}() local ${a}=0 for ${a}_i=1,#${v} do ${a}=${a}+${v}[${a}_i] end return ${a} end\n`;
    }
  }

  let envCode='';
  if(opts.env){
    envCode = `local ${ID.env}\ndo local ${ID.envOk}, ${ID.envE} = pcall(function() return getfenv() end)\nif ${ID.envOk} then ${ID.env} = ${ID.envE} else ${ID.env} = _G or _ENV end end\n`;
  }

  let stringRuntime='';
  if(stringPool.length){
    const dataLiteral = stringPool.map(a=>`{${a.join(',')}}`).join(',');
    const invName = gen();
    stringRuntime = `local ${ID.key}=((${STRING_KEY+7}-3)-4)\nlocal ${invName}=((${STRING_MUL_INV+9}-4)-5)\nlocal ${ID.dataArr}={${dataLiteral}}\nlocal function ${ID.decodeFn}(${ID.idx}) local ${ID.tmp}=${ID.dataArr}[${ID.idx}] local ${ID.tmp}_b={} for ${ID.tmp}_i=1,#${ID.tmp} do local ${ID.tmp}_r1=(${ID.tmp}[${ID.tmp}_i]*${invName})%256 ${ID.tmp}_b[${ID.tmp}_i]=string.char((${ID.tmp}_r1-${ID.key})%256) end return table.concat(${ID.tmp}_b) end\n`;
  }

  const layer1 = envCode + stringRuntime + honeypot + bodyCode;

  function wrapOnce(code){
    const k = 17+Math.floor(Math.random()*90);
    const bytes=[]; for(let i=0;i<code.length;i++) bytes.push((code.charCodeAt(i)+k)%256);
    const kName=gen(), bName=gen(), cName=gen(), iName=gen(), sName=gen(), fName=gen();
    return `local ${kName}=((${k+11}-6)-5)\nlocal ${bName}={${bytes.join(',')}}\nlocal ${cName}={}\nfor ${iName}=1,#${bName} do ${cName}[${iName}]=string.char((${bName}[${iName}]-${kName})%256) end\nlocal ${sName}=table.concat(${cName})\nlocal ${fName}=(loadstring or load)\nreturn ${fName}(${sName})()\n`;
  }

  const banner = `-- Obfuscated using Eryndor\n`;

  if(!opts.wrap) return banner + layer1;

  // three independent wrapping passes stacked for extra depth: the real
  // logic sits behind a loader, which sits behind another loader, which
  // sits behind a third — each with its own random key.
  const wrapped = wrapOnce(wrapOnce(wrapOnce(layer1)));
  return banner + wrapped;
}

/* ============================== UI WIRING ============================== */

const inputEl = document.getElementById('inputCode');
const outputEl = document.getElementById('outputCode');
const inStat = document.getElementById('inStat');
const outStat = document.getElementById('outStat');
const copyBtn = document.getElementById('copyBtn');
const downloadBtn = document.getElementById('downloadBtn');
const toast = document.getElementById('toast');
let lastOutput = '';

function getOpts(){
  return {rename:true, strings:true, numbers:true, flatten:true, honeypot:true, env:true, wrap:true};
}

inputEl.addEventListener('input', ()=>{
  inStat.textContent = inputEl.value.length + ' chars';
});

document.getElementById('clearBtn').addEventListener('click', ()=>{
  inputEl.value=''; inStat.textContent='0 chars';
});

document.getElementById('sampleBtn').addEventListener('click', ()=>{
  inputEl.value = `local function greet(name)
    local msg = "Hello, " .. name .. "! Welcome."
    print(msg)
end

local total = 0
for i = 1, 5 do
    total = total + i
end

greet("Eryndor")
print("Sum:", total)`;
  inputEl.dispatchEvent(new Event('input'));
});

function showToast(msg){
  toast.textContent = msg;
  toast.classList.add('show');
  setTimeout(()=>toast.classList.remove('show'), 1800);
}

document.getElementById('obfuscateBtn').addEventListener('click', ()=>{
  const src = inputEl.value;
  if(!src.trim()){
    outputEl.textContent = '// Nothing to obfuscate — paste some Lua first.';
    return;
  }
  const btn = document.getElementById('obfuscateBtn');
  btn.textContent = '⟁ Processing...';
  setTimeout(()=>{
    try{
      const opts = getOpts();
      const result = obfuscate(src, opts);
      lastOutput = result;
      outputEl.textContent = result;
      outStat.textContent = result.length + ' chars';
      copyBtn.disabled=false;
      downloadBtn.disabled=false;
      copyBtn.style.display='inline-block';
      downloadBtn.style.display='inline-block';
    }catch(e){
      outputEl.textContent = '// Obfuscation failed: ' + e.message + '\\n// Try disabling Control-Flow Flattening or check your script for syntax issues.';
    }
    btn.textContent = '⟁ Obfuscate';
  }, 60);
});

copyBtn.addEventListener('click', async ()=>{
  if(!lastOutput) return;
  try{
    await navigator.clipboard.writeText(lastOutput);
    showToast('Payload copied to clipboard');
  }catch(e){
    const ta=document.createElement('textarea');
    ta.value=lastOutput; document.body.appendChild(ta); ta.select();
    document.execCommand('copy'); document.body.removeChild(ta);
    showToast('Payload copied to clipboard');
  }
});

downloadBtn.addEventListener('click', ()=>{
  if(!lastOutput) return;
  const blob = new Blob([lastOutput], {type:'text/plain'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href=url; a.download='obfuscated.lua'; a.click();
  URL.revokeObjectURL(url);
});

})();
</script>
</body>
</html>
