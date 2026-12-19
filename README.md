<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Platform Events | Live Ticket Scanner</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800;900&display=swap');
*{box-sizing:border-box}body{margin:0;padding:14px;background:radial-gradient(circle at 15% 0,#243b67,#0a1020 58%);color:#f8fafc;font-family:Vazirmatn,Tahoma,sans-serif;min-height:100vh}.app{max-width:760px;margin:auto}.head{display:flex;align-items:center;justify-content:space-between;gap:8px;margin-bottom:12px}.brand{font-weight:900;letter-spacing:.4px}.live{font-size:11px;color:#86efac;background:#14532d66;border:1px solid #22c55e66;padding:5px 10px;border-radius:99px}.card{background:linear-gradient(145deg,#1a2944,#111a2e);border:1px solid #344866;border-radius:20px;padding:14px;box-shadow:0 9px 0 #080e1b,0 18px 34px #0005;margin-bottom:14px}.viewer{min-height:245px;background:#070d18;border:1px solid #35445e;border-radius:15px;overflow:hidden;padding:8px}.viewer video{width:100%!important;border-radius:12px;object-fit:cover}button{border:0;border-radius:12px;padding:11px 15px;font:700 14px Vazirmatn;cursor:pointer;background:linear-gradient(135deg,#7c6cff,#4f46e5);color:white;box-shadow:0 4px 0 #312e81}button.secondary{background:#26364f;box-shadow:0 4px 0 #111c30}.actions{display:flex;gap:9px;flex-wrap:wrap;margin-top:12px}.status{padding:10px 12px;border-radius:12px;background:#1e293b;margin-top:12px;color:#cbd5e1;font-size:13px;line-height:1.9}.status.success{background:#14532d55;border:1px solid #22c55e;color:#bbf7d0}.status.duplicate{background:#713f1255;border:1px solid #eab308;color:#fef08a}.status.error{background:#7f1d1d55;border:1px solid #ef4444;color:#fecaca}.hint{font-size:11px;color:#94a3b8;line-height:1.8;margin:10px 2px 0}
</style>
<script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
</head>
<body><main class="app">
<div class="head"><div class="brand">PLATFORM EVENTS · LIVE SCANNER</div><span class="live">● LIVE</span></div>
<section class="card"><h3 style="margin:0 0 12px">اسکن زنده بلیت</h3><div id="reader" class="viewer"></div><div class="actions"><button id="startBtn" type="button">فعال‌سازی دوربین</button><button id="stopBtn" class="secondary" type="button">توقف دوربین</button></div><div id="status" class="status" role="status">برای شروع، دکمه فعال‌سازی دوربین را بزنید.</div><p class="hint">دوربین با اجازه شما فعال می‌شود. در صورت باز شدن این صفحه به‌صورت مستقل، دوربین همچنان اجرا می‌شود؛ برای ثبت نهایی حضور باید صفحه از پنجره/کادر سامانه باز شده باشد تا نتیجه اسکن به سامانه برگردد.</p></section>
</main>
<script>
'use strict';
let scanner=null, scanning=false, waiting=false, lastCode='', lastAt=0;
const statusEl=document.getElementById('status');
const embedded=window.parent!==window;
const openedBySystem=!!window.opener;
function status(text,state=''){statusEl.className='status '+state;statusEl.textContent=text;}
function send(type,data={}){
 const payload={type,...data};
 try{if(embedded)window.parent.postMessage(payload,'*');else if(window.opener&&!window.opener.closed)window.opener.postMessage(payload,'*');}catch(e){}
}
async function startCamera(){
 if(scanning)return;
 if(!window.isSecureContext){status('دوربین فقط روی HTTPS یا localhost قابل استفاده است.','error');return;}
 if(!window.Html5Qrcode){status('کتابخانه اسکن بارگذاری نشد؛ اتصال اینترنت را بررسی کنید.','error');return;}
 try{
  if(scanner){try{if(scanner.isScanning)await scanner.stop();await scanner.clear();}catch(e){}}
  scanner=new Html5Qrcode('reader');
  const size=Math.max(180,Math.min(270,Math.floor(Math.min(window.innerWidth,window.innerHeight)*.62)));
  await scanner.start({facingMode:'environment'},{fps:12,qrbox:{width:size,height:size},aspectRatio:1.0},async decoded=>{
   const now=Date.now();if(waiting||(decoded===lastCode&&now-lastAt<2500))return;
   waiting=true;lastCode=decoded;lastAt=now;
   if(embedded||openedBySystem){status('QR دریافت شد؛ در حال ارسال برای اعتبارسنجی سامانه...');send('event-qr-scanned',{code:decoded});}
   else {status('QR خوانده شد، اما این صفحه به نشست ورود سامانه متصل نیست؛ برای ثبت حضور، اسکنر را از داخل سامانه باز کنید.','error');waiting=false;}
  });
  scanning=true;
  status(embedded||openedBySystem?'دوربین فعال است؛ QR بلیت را مقابل دوربین بگیرید.':'دوربین فعال است؛ برای ثبت حضور نهایی باید اسکنر را از داخل سامانه باز کنید.','success');
 }catch(err){scanning=false;const msg=err?.name==='NotAllowedError'?'مجوز دوربین رد شده است؛ دسترسی Camera را در مرورگر فعال کنید.':err?.name==='NotFoundError'?'دوربین در این دستگاه پیدا نشد.':'دوربین فعال نشد؛ مجوز دوربین و تنظیمات مرورگر را بررسی کنید.';status(msg+' '+(err?.message||''),'error');}
}
async function stopCamera(){if(scanner){try{if(scanner.isScanning)await scanner.stop();await scanner.clear();}catch(e){}}scanner=null;scanning=false;waiting=false;status('دوربین متوقف شد.');}
document.getElementById('startBtn').addEventListener('click',startCamera);
document.getElementById('stopBtn').addEventListener('click',stopCamera);
window.addEventListener('message',async event=>{
 if(event.source!==window.parent && event.source!==window.opener)return;
 const msg=event.data||{};
 if(msg.type==='event-qr-parent-ready')return;
 if(msg.type==='event-qr-start'){await startCamera();return;}
 if(msg.type==='event-qr-stop'){await stopCamera();return;}
 if(msg.type==='event-qr-result'){
  waiting=false;const state=msg.state||(msg.ok?'success':'error');
  status(msg.message||'نتیجه از سامانه دریافت شد.',state);return;
 }
});
// اعلام آمادگی فقط برای حالتی که صفحه داخل سامانه یا پنجره‌ای از آن باز شده باشد.
if(embedded||openedBySystem)send('event-qr-scanner-ready');
</script></body></html>
