/**
 * KIMI SELF-HOSTED CHAT — SINGLE-FILE CLOUDFLARE WORKER
 * Frontend + authenticated backend + streaming proxy.
 * No hosted AI API is used. MODEL_BASE_URL must point to YOUR model server.
 *
 * Required Worker secrets:
 *   APP_PASSWORD   - password used to sign in to this web app
 *   AUTH_SECRET    - random secret, minimum 32 characters
 *   MODEL_BASE_URL - e.g. https://your-model-origin.example.com/v1
 *
 * Optional Worker secrets/variables:
 *   MODEL_API_KEY  - sent only from Worker to your model endpoint (if required)
 *   MODEL_NAME     - exact model name exposed by your vLLM server
 *   SYSTEM_PROMPT  - your preferred system instruction
 */

const APP_VERSION = "1.0.0";
const SESSION_SECONDS = 60 * 60 * 24 * 7;
const MAX_BODY_BYTES = 128 * 1024;
const MAX_MESSAGES = 32;
const MAX_MESSAGE_CHARS = 24000;

const HTML = String.raw`<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#090d18">
<meta name="description" content="Private self-hosted AI chat">
<title>Private AI Workspace</title>
<style>
:root{color-scheme:dark;--bg:#090d18;--panel:#101727;--panel2:#141f32;--line:#233149;--text:#edf3ff;--muted:#91a0b8;--accent:#8b7cff;--accent2:#5eead4;--danger:#fb7185;--shadow:0 24px 80px #0008}
*{box-sizing:border-box}html,body{margin:0;min-height:100%;background:radial-gradient(900px 600px at 80% -10%,#25356a55,transparent 60%),radial-gradient(700px 500px at -10% 100%,#144e4a33,transparent 58%),var(--bg);color:var(--text);font:14px/1.5 Inter,ui-sans-serif,system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif}button,input,textarea,select{font:inherit}button{cursor:pointer}button:disabled{opacity:.45;cursor:not-allowed}
#loginScreen{min-height:100vh;display:grid;place-items:center;padding:22px}.login-card{width:min(430px,100%);padding:34px;border:1px solid #ffffff18;border-radius:26px;background:linear-gradient(145deg,#17223aee,#0e1628ee);box-shadow:var(--shadow)}.brand-mark{width:48px;height:48px;display:grid;place-items:center;border-radius:16px;background:linear-gradient(135deg,#9b8cff,#40dbc5);color:#08111d;font-size:24px;font-weight:900;box-shadow:0 10px 35px #8b7cff44}.login-card h1{font-size:25px;letter-spacing:-.8px;margin:20px 0 5px}.sub{color:var(--muted);margin:0 0 24px}.field-label{display:block;color:#c8d4e8;font-size:12px;font-weight:700;margin:14px 0 7px}.field{width:100%;border:1px solid var(--line);background:#080f1d;color:var(--text);border-radius:12px;padding:13px 14px;outline:none}.field:focus{border-color:var(--accent);box-shadow:0 0 0 3px #8b7cff22}.primary{border:0;border-radius:12px;background:linear-gradient(120deg,#9b8cff,#63d9ca);color:#07111d;font-weight:800;padding:12px 16px}.primary:hover{filter:brightness(1.07)}.login-card .primary{width:100%;margin-top:18px}.error{color:#fda4af;min-height:20px;margin-top:10px;font-size:12px}
#app{height:100dvh;min-height:560px;display:none;padding:14px;gap:14px}.sidebar{width:270px;min-width:230px;border:1px solid #ffffff12;background:#0f1728d9;backdrop-filter:blur(18px);border-radius:21px;display:flex;flex-direction:column;padding:14px;min-height:0}.side-top{display:flex;align-items:center;gap:10px;padding:4px 5px 17px}.mini-mark{height:34px;width:34px;border-radius:11px;display:grid;place-items:center;background:linear-gradient(135deg,#9b8cff,#55dec9);color:#07111d;font-weight:900}.side-title{font-weight:800;letter-spacing:-.3px}.side-sub{font-size:10px;color:var(--muted);margin-top:1px}.new-chat{width:100%;display:flex;justify-content:center;align-items:center;gap:8px;border:1px solid #8b7cff66;background:#8b7cff16;color:#e5e1ff;padding:11px;border-radius:12px;font-weight:700}.section-label{color:#71819c;text-transform:uppercase;font-size:10px;font-weight:800;letter-spacing:1.1px;margin:22px 7px 9px}.history{flex:1;overflow:auto;min-height:0}.history-item{width:100%;text-align:left;border:1px solid transparent;background:transparent;color:#aebbd0;border-radius:10px;padding:9px 10px;margin:2px 0;display:flex;gap:8px;align-items:center}.history-item:hover{background:#ffffff09;color:white}.history-item.active{background:#8b7cff1c;border-color:#8b7cff33;color:#fff}.history-item .history-name{overflow:hidden;text-overflow:ellipsis;white-space:nowrap;flex:1}.side-bottom{border-top:1px solid #ffffff12;padding-top:12px;margin-top:10px}.profile{display:flex;align-items:center;gap:10px;padding:7px 3px}.avatar{width:31px;height:31px;border-radius:50%;display:grid;place-items:center;background:#243653;color:#d8e2f7;font-weight:800}.profile-copy{flex:1;min-width:0}.profile-name{font-size:12px;font-weight:700}.profile-note{font-size:10px;color:var(--muted)}.text-btn{border:0;background:transparent;color:#9eacc2;padding:7px;border-radius:9px}.text-btn:hover{background:#ffffff10;color:white}
.main{flex:1;min-width:0;border:1px solid #ffffff12;background:#0f1728bd;backdrop-filter:blur(20px);border-radius:21px;display:flex;flex-direction:column;overflow:hidden;position:relative}.topbar{height:68px;min-height:68px;border-bottom:1px solid #ffffff12;padding:0 22px;display:flex;align-items:center;justify-content:space-between;gap:12px}.top-left{display:flex;align-items:center;gap:11px;min-width:0}.top-title{font-weight:800;letter-spacing:-.2px}.model-tag{font-size:10px;color:#9be9dd;background:#5eead411;border:1px solid #5eead433;border-radius:20px;padding:4px 8px;white-space:nowrap}.top-actions{display:flex;align-items:center;gap:8px}.small-select{background:#111c30;border:1px solid var(--line);color:#cbd7e9;border-radius:9px;padding:7px 9px;font-size:11px;outline:none}.icon-btn{width:35px;height:35px;border:1px solid var(--line);background:#111c30;color:#afbdd2;border-radius:10px;display:grid;place-items:center}.icon-btn:hover{color:white;border-color:#64748b}.chat-scroll{flex:1;overflow:auto;padding:28px 18px 30px;scroll-behavior:smooth}.conversation{width:min(850px,100%);margin:0 auto}.welcome{min-height:54vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:30px 12px}.welcome-orb{width:72px;height:72px;border-radius:24px;background:linear-gradient(135deg,#9b8cff,#58dfce);display:grid;place-items:center;color:#08111d;font-size:32px;font-weight:900;box-shadow:0 15px 55px #8b7cff35;margin-bottom:22px}.welcome h2{font-size:clamp(24px,4vw,36px);letter-spacing:-1.2px;margin:0 0 9px}.welcome p{color:var(--muted);max-width:480px;margin:0;line-height:1.7}.suggestions{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px;width:min(610px,100%);margin-top:28px}.suggestion{border:1px solid #ffffff16;background:#ffffff08;color:#c5d2e6;text-align:left;padding:13px 14px;border-radius:13px;line-height:1.4}.suggestion:hover{border-color:#8b7cff66;background:#8b7cff12}.suggestion b{display:block;color:#e8edfa;font-size:12px;margin-bottom:4px}.message{display:flex;gap:12px;margin:0 auto 24px;max-width:820px;align-items:flex-start}.message.user{flex-direction:row-reverse}.message-avatar{width:30px;height:30px;min-width:30px;border-radius:10px;display:grid;place-items:center;background:#202e48;color:#c4d3ec;font-weight:800;font-size:11px}.message.assistant .message-avatar{background:linear-gradient(135deg,#9284ff,#51d6c7);color:#07111d}.message-content{max-width:min(720px,calc(100% - 42px));min-width:0}.message.user .message-content{background:#27264b;border:1px solid #8b7cff35;border-radius:16px 5px 16px 16px;padding:11px 14px;color:#f0efff}.message.assistant .message-content{padding:3px 0;color:#dce6f6;line-height:1.78;overflow-wrap:anywhere}.message-actions{display:flex;gap:7px;margin-top:8px}.copy-btn{border:0;background:transparent;color:#71819b;font-size:11px;padding:3px 6px}.copy-btn:hover{color:#dce6f6}.message-content pre{white-space:pre-wrap;overflow-wrap:anywhere;background:#080f1d;border:1px solid #263650;border-radius:11px;padding:14px;color:#c8e8e4;overflow:auto;font:12px/1.65 ui-monospace,SFMono-Regular,Menlo,monospace}.message-content code{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;background:#ffffff12;padding:2px 5px;border-radius:5px;font-size:.92em}.message-content pre code{background:none;padding:0}.message-content strong{color:#fff}.typing{display:inline-flex;gap:4px;padding:9px 0}.typing i{width:6px;height:6px;border-radius:50%;background:#9b8cff;animation:pulse 1s infinite ease-in-out}.typing i:nth-child(2){animation-delay:.15s}.typing i:nth-child(3){animation-delay:.3s}@keyframes pulse{0%,80%,100%{opacity:.25;transform:translateY(0)}40%{opacity:1;transform:translateY(-4px)}}
.composer-area{padding:12px 18px 17px;border-top:1px solid #ffffff0e;background:linear-gradient(180deg,#0e172600,#0e1728aa)}.composer-wrap{width:min(850px,100%);margin:0 auto}.composer{display:flex;align-items:flex-end;gap:10px;border:1px solid #34435e;background:#111c30;border-radius:17px;padding:10px 10px 10px 16px;box-shadow:0 10px 40px #0003}.composer:focus-within{border-color:#8b7cff88;box-shadow:0 0 0 3px #8b7cff16}.composer textarea{flex:1;min-height:26px;max-height:170px;resize:none;border:0;outline:none;background:transparent;color:#edf3ff;padding:6px 0;line-height:1.5}.composer textarea::placeholder{color:#71819a}.send-btn{width:38px;height:38px;border:0;border-radius:12px;background:linear-gradient(135deg,#9b8cff,#5eead4);color:#09121c;font-size:17px;font-weight:900}.send-btn.stop{background:#fb7185;color:#280812}.hint{text-align:center;color:#64748b;font-size:10px;margin-top:9px}.mobile-menu{display:none}.toast{position:absolute;bottom:100px;left:50%;transform:translateX(-50%);background:#24334b;border:1px solid #ffffff20;color:#eff6ff;padding:9px 14px;border-radius:10px;box-shadow:var(--shadow);font-size:12px;z-index:10;opacity:0;pointer-events:none;transition:opacity .2s}.toast.show{opacity:1}
@media(max-width:760px){#app{padding:0;gap:0;min-height:0}.sidebar{position:fixed;z-index:20;inset:10px auto 10px 10px;width:min(290px,calc(100vw - 50px));box-shadow:var(--shadow);transform:translateX(-115%);transition:transform .22s}.sidebar.open{transform:translateX(0)}.main{border-radius:0;border:0;min-height:100dvh}.topbar{height:60px;min-height:60px;padding:0 12px}.mobile-menu{display:grid}.chat-scroll{padding:20px 14px}.composer-area{padding:10px 12px max(12px,env(safe-area-inset-bottom))}.suggestions{grid-template-columns:1fr}.welcome{min-height:48vh}.top-actions .small-select{max-width:88px}.model-tag{display:none}}
</style>
</head>
<body>
<section id="loginScreen">
  <div class="login-card">
    <div class="brand-mark">✦</div>
    <h1>Private AI Workspace</h1>
    <p class="sub">Sign in to your self-hosted AI assistant.</p>
    <form id="loginForm">
      <label class="field-label" for="password">Workspace password</label>
      <input class="field" id="password" type="password" autocomplete="current-password" placeholder="Enter your password" required maxlength="256">
      <button class="primary" type="submit" id="loginButton">Unlock workspace →</button>
      <div class="error" id="loginError" role="alert"></div>
    </form>
    <div style="color:#71819a;font-size:10px;margin-top:15px">Your model credentials stay on the server.</div>
  </div>
</section>
<div id="app">
  <aside class="sidebar" id="sidebar">
    <div class="side-top"><div class="mini-mark">✦</div><div><div class="side-title">Private AI</div><div class="side-sub">SELF-HOSTED WORKSPACE</div></div></div>
    <button class="new-chat" id="newChat">＋ &nbsp; New conversation</button>
    <div class="section-label">Your conversations</div>
    <div class="history" id="history"></div>
    <div class="side-bottom"><div class="profile"><div class="avatar">AI</div><div class="profile-copy"><div class="profile-name">Private workspace</div><div class="profile-note">Connected through your server</div></div><button class="text-btn" id="logout" title="Sign out">↪</button></div></div>
  </aside>
  <main class="main">
    <header class="topbar">
      <div class="top-left"><button class="icon-btn mobile-menu" id="menuButton" aria-label="Open menu">☰</button><div><div class="top-title" id="chatTitle">New conversation</div><div style="font-size:10px;color:#7f90aa">Private • self-hosted inference</div></div><span class="model-tag" id="modelTag">LOCAL MODEL</span></div>
      <div class="top-actions">
        <select class="small-select" id="temperature" aria-label="Temperature"><option value="0.3">Precise</option><option value="0.7" selected>Balanced</option><option value="1">Creative</option></select>
        <select class="small-select" id="maxTokens" aria-label="Maximum output"><option value="1024">1K output</option><option value="4096" selected>4K output</option><option value="8192">8K output</option></select>
        <button class="icon-btn" id="clearChat" title="Clear conversation" aria-label="Clear conversation">⌫</button>
      </div>
    </header>
    <section class="chat-scroll" id="chatScroll"><div class="conversation" id="conversation"></div></section>
    <div class="composer-area"><div class="composer-wrap">
      <form class="composer" id="chatForm"><textarea id="prompt" rows="1" maxlength="24000" placeholder="Message your private AI assistant…" aria-label="Message"></textarea><button class="send-btn" id="sendButton" type="submit" aria-label="Send message">↑</button></form>
      <div class="hint">Enter to send · Shift + Enter for a new line · Responses are generated by your configured model</div>
    </div></div>
    <div class="toast" id="toast"></div>
  </main>
</div>
<script>
(function(){
  'use strict';
  var $ = function(id){return document.getElementById(id)};
  var STORE = 'private-ai-workspace-v1';
  var chats = loadChats();
  var activeId = chats.length ? chats[0].id : null;
  var controller = null;
  var streaming = false;
  var toastTimer = null;

  function uid(){return Date.now().toString(36)+Math.random().toString(36).slice(2,8)}
  function loadChats(){try{var x=JSON.parse(localStorage.getItem(STORE)||'[]');return Array.isArray(x)?x.filter(function(c){return c&&Array.isArray(c.messages)}).slice(0,40):[]}catch(e){return []}}
  function save(){try{localStorage.setItem(STORE,JSON.stringify(chats.slice(0,40)))}catch(e){showToast('Browser storage is full; old conversations may not be saved.')}}
  function active(){return chats.find(function(c){return c.id===activeId})}
  function createChat(){var c={id:uid(),title:'New conversation',createdAt:Date.now(),messages:[]};chats.unshift(c);activeId=c.id;save();renderAll();$('prompt').focus();$('sidebar').classList.remove('open')}
  function showToast(msg){$('toast').textContent=msg;$('toast').classList.add('show');clearTimeout(toastTimer);toastTimer=setTimeout(function(){$('toast').classList.remove('show')},2500)}
  function escapeHTML(s){return String(s).replace(/[&<>"']/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]})}
  function markdown(s){
    var safe=escapeHTML(s||'');
    var blocks=[];
    safe=safe.replace(new RegExp('\\x60\\x60\\x60([\\w-]*)\\n([\\s\\S]*?)\\x60\\x60\\x60','g'),function(_,lang,code){var token='@@CODE'+blocks.length+'@@';blocks.push('<pre><code>'+code.replace(/\n$/,'')+'</code></pre>');return token});
    safe=safe.replace(new RegExp('\\x60([^\\x60\\n]+)\\x60','g'),'<code>$1</code>');
    safe=safe.replace(/\*\*(.+?)\*\*/g,'<strong>$1</strong>');
    safe=safe.replace(/(^|[^*])\*([^*\n]+)\*/g,'$1<em>$2</em>');
    safe=safe.replace(/^### (.+)$/gm,'<strong>$1</strong>').replace(/^## (.+)$/gm,'<strong>$1</strong>');
    safe=safe.replace(/\n/g,'<br>');
    blocks.forEach(function(b,i){safe=safe.replace('@@CODE'+i+'@@',b)});
    return safe;
  }
  function renderHistory(){var el=$('history');el.innerHTML='';if(!chats.length){el.innerHTML='<div style="color:#71819a;font-size:11px;padding:10px">No conversations yet</div>';return}
    chats.forEach(function(c){var b=document.createElement('button');b.className='history-item'+(c.id===activeId?' active':'');b.type='button';var title=escapeHTML(c.title||'New conversation');b.innerHTML='<span>▤</span><span class="history-name">'+title+'</span>';b.addEventListener('click',function(){activeId=c.id;renderAll();$('sidebar').classList.remove('open')});el.appendChild(b)})
  }
  function renderMessages(){var el=$('conversation');el.innerHTML='';var c=active();if(!c||!c.messages.length){el.innerHTML='<div class="welcome"><div class="welcome-orb">✦</div><h2>What can we work on?</h2><p>Your private AI assistant is ready. Ask a question, explore an idea, or get help with a task.</p><div class="suggestions"><button class="suggestion" data-prompt="Explain a complex topic in simple steps."><b>Learn something</b>Explain a complex topic in simple steps.</button><button class="suggestion" data-prompt="Help me plan and organize a project."><b>Plan a project</b>Break a goal into clear milestones.</button><button class="suggestion" data-prompt="Review this text and suggest improvements: "><b>Improve my writing</b>Make a draft clearer and more effective.</button><button class="suggestion" data-prompt="Help me debug this code. I will share the error and code."><b>Debug code</b>Understand an error and explore a fix.</button></div></div>';Array.prototype.forEach.call(el.querySelectorAll('[data-prompt]'),function(b){b.addEventListener('click',function(){$('prompt').value=b.getAttribute('data-prompt');$('prompt').focus();resizePrompt()})});return}
    c.messages.forEach(function(m,index){var row=document.createElement('div');row.className='message '+(m.role==='user'?'user':'assistant');var avatar=document.createElement('div');avatar.className='message-avatar';avatar.textContent=m.role==='user'?'YOU':'✦';var content=document.createElement('div');content.className='message-content';content.innerHTML=m.role==='user'?escapeHTML(m.content).replace(/\n/g,'<br>'):markdown(m.content);row.appendChild(avatar);row.appendChild(content);
      if(m.role==='assistant'&&m.content){var actions=document.createElement('div');actions.className='message-actions';var copy=document.createElement('button');copy.className='copy-btn';copy.type='button';copy.textContent='Copy response';copy.addEventListener('click',function(){copyText(m.content)});actions.appendChild(copy);content.appendChild(actions)}
      el.appendChild(row)
    });
    if(streaming){var r=document.createElement('div');r.className='message assistant';r.innerHTML='<div class="message-avatar">✦</div><div class="message-content"><span class="typing"><i></i><i></i><i></i></span></div>';el.appendChild(r)}
  }
  function renderAll(){renderHistory();renderMessages();var c=active();$('chatTitle').textContent=c?(c.title||'New conversation'):'New conversation';scrollBottom()}
  function scrollBottom(){var e=$('chatScroll');requestAnimationFrame(function(){e.scrollTop=e.scrollHeight})}
  function copyText(text){if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(text).then(function(){showToast('Copied to clipboard')}).catch(function(){showToast('Could not copy text')})}else{showToast('Clipboard is unavailable in this browser')}}
  function resizePrompt(){var p=$('prompt');p.style.height='auto';p.style.height=Math.min(p.scrollHeight,170)+'px'}
  function setStreaming(v){streaming=v;$('sendButton').textContent=v?'■':'↑';$('sendButton').classList.toggle('stop',v);$('sendButton').setAttribute('aria-label',v?'Stop generation':'Send message');$('prompt').disabled=v;}
  async function checkAuth(){try{var r=await fetch('/api/me',{credentials:'same-origin'});var d=await r.json();if(d.authenticated){$('loginScreen').style.display='none';$('app').style.display='flex';renderAll()}else{$('loginScreen').style.display='grid';$('app').style.display='none'}}catch(e){$('loginError').textContent='Could not connect to the app backend.';$('loginScreen').style.display='grid'}}
  $('loginForm').addEventListener('submit',async function(e){e.preventDefault();$('loginError').textContent='';$('loginButton').disabled=true;$('loginButton').textContent='Checking…';try{var r=await fetch('/api/login',{method:'POST',headers:{'content-type':'application/json'},credentials:'same-origin',body:JSON.stringify({password:$('password').value})});var d=await r.json();if(!r.ok)throw new Error(d.error||'Login failed');$('password').value='';$('loginScreen').style.display='none';$('app').style.display='flex';renderAll()}catch(err){$('loginError').textContent=err.message||'Login failed'}finally{$('loginButton').disabled=false;$('loginButton').textContent='Unlock workspace →'}});
  $('logout').addEventListener('click',async function(){try{await fetch('/api/logout',{method:'POST',credentials:'same-origin'})}catch(e){}$('app').style.display='none';$('loginScreen').style.display='grid';$('password').value='';$('password').focus()});
  $('newChat').addEventListener('click',createChat);
  $('clearChat').addEventListener('click',function(){var c=active();if(!c)return;if(!c.messages.length)return; if(!confirm('Clear messages in this conversation?'))return;c.messages=[];c.title='New conversation';save();renderAll()});
  $('menuButton').addEventListener('click',function(){$('sidebar').classList.toggle('open')});
  $('prompt').addEventListener('input',resizePrompt);
  $('prompt').addEventListener('keydown',function(e){if(e.key==='Enter'&&!e.shiftKey){e.preventDefault();$('chatForm').requestSubmit()}});
  $('chatForm').addEventListener('submit',async function(e){e.preventDefault();if(streaming){if(controller)controller.abort();return}var text=$('prompt').value.trim();if(!text)return;var c=active();if(!c){createChat();c=active()}c.messages.push({role:'user',content:text});if(c.title==='New conversation'){c.title=text.slice(0,42)+(text.length>42?'…':'')}save();$('prompt').value='';resizePrompt();renderAll();await sendMessage(c)});
  async function sendMessage(c){controller=new AbortController();setStreaming(true);var a={role:'assistant',content:''};c.messages.push(a);renderAll();
    try{
      var payload={messages:c.messages.filter(function(m){return m.role==='user'||m.role==='assistant'}).slice(-MAX_CLIENT_MESSAGES),stream:true,temperature:Number($('temperature').value),max_tokens:Number($('maxTokens').value)};
      var response=await fetch('/api/chat',{method:'POST',headers:{'content-type':'application/json'},credentials:'same-origin',signal:controller.signal,body:JSON.stringify(payload)});
      if(!response.ok){var er;try{er=await response.json()}catch(e){er={error:await response.text()}}throw new Error(er.error||er.detail||'Model request failed ('+response.status+')')}
      if(!response.body)throw new Error('Streaming is not supported by this browser.');
      var reader=response.body.getReader(),decoder=new TextDecoder(),buffer='',done=false;
      function processEvent(frame){
        var lines=frame.split(/\r?\n/);
        for(var j=0;j<lines.length;j++){
          var line=lines[j].trim();
          if(!line.startsWith('data:'))continue;
          var raw=line.slice(5).trim();
          if(raw==='[DONE]'){done=true;return}
          var packet;
          try{packet=JSON.parse(raw)}catch(parseError){continue}
          if(packet.error)throw new Error(packet.error.message||'The model returned an error.');
          var delta=packet.choices&&packet.choices[0]&&packet.choices[0].delta&&packet.choices[0].delta.content;
          if(typeof delta==='string'){a.content+=delta;renderMessages();scrollBottom()}
          else if(Array.isArray(delta)){delta.forEach(function(part){if(part&&typeof part.text==='string')a.content+=part.text});renderMessages();scrollBottom()}
        }
      }
      while(!done){
        var part=await reader.read();
        if(part.done)done=true;
        buffer+=decoder.decode(part.value||new Uint8Array(),{stream:!part.done});
        var frames=buffer.split(/\r?\n\r?\n/);
        buffer=frames.pop()||'';
        for(var i=0;i<frames.length&&!done;i++)processEvent(frames[i]);
      }
      if(buffer.trim())processEvent(buffer);
      if(!a.content.trim())a.content='The model returned an empty response.';
    }catch(err){if(err.name==='AbortError'){if(!a.content)a.content='Generation stopped.'}else{a.content=(a.content?a.content+'\n\n':'')+'**Request error:** '+(err.message||'Unknown error')}}
    finally{setStreaming(false);controller=null;save();renderAll();$('prompt').focus()}
  }
  var MAX_CLIENT_MESSAGES=32;
  checkAuth();
})();
</script>
</body>
</html>`;

const encoder = new TextEncoder();
const loginAttempts = new Map();

function json(data, status = 200, extraHeaders = {}) {
  return new Response(JSON.stringify(data), {
    status,
    headers: {
      "content-type": "application/json; charset=utf-8",
      "cache-control": "no-store",
      "x-content-type-options": "nosniff",
      ...extraHeaders,
    },
  });
}

function securityHeaders(headers = {}) {
  return {
    "x-content-type-options": "nosniff",
    "x-frame-options": "DENY",
    "referrer-policy": "same-origin",
    "permissions-policy": "camera=(), microphone=(), geolocation=()",
    "content-security-policy": "default-src 'self'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'",
    "cache-control": "no-store",
    ...headers,
  };
}

function base64url(bytes) {
  let binary = "";
  for (const byte of bytes) binary += String.fromCharCode(byte);
  return btoa(binary).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/g, "");
}

function fromBase64url(value) {
  const normalized = value.replace(/-/g, "+").replace(/_/g, "/");
  const padded = normalized + "=".repeat((4 - (normalized.length % 4)) % 4);
  const binary = atob(padded);
  return Uint8Array.from(binary, (char) => char.charCodeAt(0));
}

async function hmacKey(secret) {
  return crypto.subtle.importKey(
    "raw",
    encoder.encode(secret),
    { name: "HMAC", hash: "SHA-256" },
    false,
    ["sign", "verify"],
  );
}

async function createSession(secret) {
  const expires = Math.floor(Date.now() / 1000) + SESSION_SECONDS;
  const data = String(expires);
  const signature = await crypto.subtle.sign("HMAC", await hmacKey(secret), encoder.encode(data));
  return data + "." + base64url(new Uint8Array(signature));
}

async function verifySession(token, secret) {
  if (!token || !secret) return false;
  const parts = token.split(".");
  if (parts.length !== 2 || !/^\d{10,}$/.test(parts[0])) return false;
  const expires = Number(parts[0]);
  if (!Number.isSafeInteger(expires) || expires < Math.floor(Date.now() / 1000)) return false;
  try {
    return await crypto.subtle.verify(
      "HMAC",
      await hmacKey(secret),
      fromBase64url(parts[1]),
      encoder.encode(parts[0]),
    );
  } catch {
    return false;
  }
}

function getCookie(request, name) {
  const cookie = request.headers.get("Cookie") || "";
  for (const pair of cookie.split(";")) {
    const index = pair.indexOf("=");
    if (index < 0) continue;
    if (pair.slice(0, index).trim() === name) return pair.slice(index + 1).trim();
  }
  return "";
}

function cookieHeader(request, value, maxAge) {
  const secure = new URL(request.url).protocol === "https:" ? "; Secure" : "";
  return "session=" + value + "; HttpOnly; SameSite=Strict; Path=/; Max-Age=" + maxAge + secure;
}

async function isAuthenticated(request, env) {
  return verifySession(getCookie(request, "session"), env.AUTH_SECRET);
}

function sameOrigin(request) {
  const origin = request.headers.get("Origin");
  if (!origin) return true;
  try {
    const a = new URL(origin);
    const b = new URL(request.url);
    return a.origin === b.origin;
  } catch {
    return false;
  }
}

async function readJson(request, maxBytes = MAX_BODY_BYTES) {
  const declared = Number(request.headers.get("Content-Length") || 0);
  if (declared > maxBytes) throw new Error("Request is too large.");
  const raw = await request.text();
  if (encoder.encode(raw).byteLength > maxBytes) throw new Error("Request is too large.");
  try {
    return JSON.parse(raw || "{}");
  } catch {
    throw new Error("Invalid JSON request.");
  }
}

function getChatEndpoint(base) {
  let url;
  try {
    url = new URL(base);
  } catch {
    throw new Error("MODEL_BASE_URL is not a valid URL.");
  }
  if (url.protocol !== "https:") {
    throw new Error("MODEL_BASE_URL must use HTTPS. Put your model server behind a TLS endpoint or Cloudflare Tunnel.");
  }
  if (url.username || url.password) throw new Error("Do not put credentials inside MODEL_BASE_URL. Use MODEL_API_KEY instead.");
  url.hash = "";
  url.search = "";
  const path = url.pathname.replace(/\/+$/, "");
  if (path.endsWith("/v1/chat/completions") || path.endsWith("/chat/completions")) {
    url.pathname = path;
  } else if (path.endsWith("/v1")) {
    url.pathname = path + "/chat/completions";
  } else {
    url.pathname = path + "/v1/chat/completions";
  }
  return url.toString();
}

function cleanMessages(input) {
  if (!Array.isArray(input) || input.length === 0) throw new Error("Send at least one message.");
  const messages = input.slice(-MAX_MESSAGES).map((message) => {
    if (!message || !["user", "assistant"].includes(message.role) || typeof message.content !== "string") {
      throw new Error("Messages must contain only user/assistant text entries.");
    }
    const content = message.content.trim();
    if (!content || content.length > MAX_MESSAGE_CHARS) throw new Error("A message is empty or exceeds the allowed length.");
    return { role: message.role, content };
  });
  if (messages[messages.length - 1].role !== "user") throw new Error("The last message must be from the user.");
  return messages;
}

function safeNumber(value, fallback, min, max) {
  const n = Number(value);
  return Number.isFinite(n) ? Math.min(max, Math.max(min, n)) : fallback;
}

function checkLoginLimit(ip) {
  const now = Date.now();
  const entry = loginAttempts.get(ip);
  if (!entry || now - entry.start > 10 * 60 * 1000) {
    loginAttempts.set(ip, { start: now, count: 1 });
    return true;
  }
  entry.count += 1;
  return entry.count <= 10;
}

async function handleLogin(request, env) {
  if (!sameOrigin(request)) return json({ error: "Origin not allowed." }, 403);
  if (!env.APP_PASSWORD || !env.AUTH_SECRET || env.AUTH_SECRET.length < 32) {
    return json({ error: "App is not configured. Set APP_PASSWORD and AUTH_SECRET secrets." }, 503);
  }
  const ip = request.headers.get("CF-Connecting-IP") || "unknown";
  if (!checkLoginLimit(ip)) return json({ error: "Too many login attempts. Try again later." }, 429);
  let body;
  try { body = await readJson(request, 4096); } catch (error) { return json({ error: error.message }, 400); }
  if (typeof body.password !== "string" || body.password.length > 256) return json({ error: "Invalid password." }, 400);
  const expected = encoder.encode(env.APP_PASSWORD);
  const supplied = encoder.encode(body.password);
  // Compare over the longer length to avoid a simple early-exit string comparison.
  let diff = expected.length ^ supplied.length;
  const length = Math.max(expected.length, supplied.length);
  for (let i = 0; i < length; i++) diff |= (expected[i] || 0) ^ (supplied[i] || 0);
  if (diff !== 0) return json({ error: "Incorrect password." }, 401);
  const token = await createSession(env.AUTH_SECRET);
  return json({ ok: true }, 200, { "set-cookie": cookieHeader(request, token, SESSION_SECONDS) });
}

async function handleChat(request, env) {
  if (!sameOrigin(request)) return json({ error: "Origin not allowed." }, 403);
  if (!(await isAuthenticated(request, env))) return json({ error: "Session expired. Sign in again." }, 401);
  if (!env.MODEL_BASE_URL) return json({ error: "Set MODEL_BASE_URL to your self-hosted model server's HTTPS /v1 endpoint." }, 503);

  let body;
  try { body = await readJson(request); } catch (error) { return json({ error: error.message }, 400); }
  let messages;
  try { messages = cleanMessages(body.messages); } catch (error) { return json({ error: error.message }, 400); }

  const systemPrompt = typeof env.SYSTEM_PROMPT === "string" && env.SYSTEM_PROMPT.trim()
    ? env.SYSTEM_PROMPT.trim().slice(0, 12000)
    : "You are a helpful, clear, and accurate AI assistant. Reply in the language used by the user. Do not claim to have used tools or accessed information unless you actually did.";
  const upstreamMessages = [{ role: "system", content: systemPrompt }, ...messages];
  const payload = {
    model: env.MODEL_NAME || "moonshotai/Kimi-K3.1-Pro",
    messages: upstreamMessages,
    stream: true,
    temperature: safeNumber(body.temperature, 0.7, 0, 1.5),
    max_tokens: safeNumber(body.max_tokens, 4096, 128, 16384),
  };

  let endpoint;
  try { endpoint = getChatEndpoint(env.MODEL_BASE_URL); } catch (error) { return json({ error: error.message }, 500); }
  const headers = { "content-type": "application/json", "accept": "text/event-stream" };
  if (env.MODEL_API_KEY) headers.authorization = "Bearer " + env.MODEL_API_KEY;

  let upstream;
  try {
    upstream = await fetch(endpoint, {
      method: "POST",
      headers,
      body: JSON.stringify(payload),
      signal: request.signal,
    });
  } catch (error) {
    return json({ error: "Could not reach your model server. Check MODEL_BASE_URL, TLS, firewall, and server availability.", detail: String(error.message || error).slice(0, 400) }, 502);
  }

  if (!upstream.ok) {
    let detail = "";
    try { detail = (await upstream.text()).slice(0, 1800); } catch {}
    return json({ error: "Your model server returned HTTP " + upstream.status + ".", detail }, 502);
  }
  if (!upstream.body) return json({ error: "The model server returned no response stream." }, 502);
  return new Response(upstream.body, {
    status: 200,
    headers: securityHeaders({
      "content-type": "text/event-stream; charset=utf-8",
      "cache-control": "no-cache, no-transform",
      "x-accel-buffering": "no",
    }),
  });
}

export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    const path = url.pathname;

    if (request.method === "OPTIONS") {
      return new Response(null, { status: 204, headers: securityHeaders({ "allow": "GET, POST, OPTIONS" }) });
    }

    if (path === "/" && request.method === "GET") {
      return new Response(HTML, { headers: securityHeaders({ "content-type": "text/html; charset=utf-8" }) });
    }

    if (path === "/favicon.ico") return new Response(null, { status: 204 });

    if (path === "/api/health" && request.method === "GET") {
      return json({ ok: true, app: "Private AI Workspace", version: APP_VERSION });
    }

    if (path === "/api/me" && request.method === "GET") {
      return json({ authenticated: await isAuthenticated(request, env) });
    }

    if (path === "/api/login" && request.method === "POST") return handleLogin(request, env);

    if (path === "/api/logout" && request.method === "POST") {
      if (!sameOrigin(request)) return json({ error: "Origin not allowed." }, 403);
      return json({ ok: true }, 200, { "set-cookie": cookieHeader(request, "", 0) });
    }

    if (path === "/api/chat" && request.method === "POST") return handleChat(request, env);

    return json({ error: "Not found." }, 404);
  },
};
