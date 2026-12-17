<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#17152d"><title>اسکنر QR رویداد</title>
<style>
:root{color-scheme:dark;--bg:#111025;--panel:#211d3e;--line:#7567c7;--text:#f8f7ff;--muted:#c4bfdc;--accent:#9b83ff;--blue:#55a8ff;--good:#39b7d7;--bad:#ff7896}
*{box-sizing:border-box}body{margin:0;min-height:100vh;background:radial-gradient(circle at 15% 0,#393064 0,transparent 38%),linear-gradient(145deg,#111025,#191631 60%,#10233c);font-family:Tahoma,Arial,sans-serif;color:var(--text);padding:18px}
main{width:min(100%,620px);margin:0 auto}.card{background:linear-gradient(145deg,#28234a,#19182f);border:1px solid #8f80ef66;border-radius:24px;padding:20px;box-shadow:14px 16px 35px #0007,inset 1px 1px 0 #ffffff18;margin:14px 0}
h1{font-size:clamp(21px,5vw,29px);margin:0 0 8px}.muted{color:var(--muted);line-height:1.9;font-size:14px}.mark{display:inline-flex;padding:7px 12px;border-radius:99px;background:#8d79ff25;color:#c9bdff;border:1px solid #9d8cff66;font-size:12px;margin-bottom:12px}
button{width:100%;border:0;border-radius:15px;padding:15px 18px;font-size:16px;font-weight:800;color:white;background:linear-gradient(120deg,#7657ed,#347fda);box-shadow:0 8px 20px #4b45bd55;cursor:pointer;margin-top:10px}button.secondary{background:#ffffff12;border:1px solid #ffffff30;box-shadow:none}button:disabled{opacity:.5;cursor:not-allowed}
#reader{width:100%;overflow:hidden;border-radius:17px;background:#080812;margin-top:14px;min-height:30px}#reader video{object-fit:cover;border-radius:14px}.status{padding:12px;border-radius:13px;background:#ffffff0d;border:1px solid #ffffff20;margin-top:12px;line-height:1.8;overflow-wrap:anywhere}.status.good{border-color:#39b7d788;background:#39b7d71c}.status.bad{border-color:#ff789688;background:#ff78961c}
footer{text-align:center;color:#a9a3c8;font-size:11px;padding:12px}
@media(max-width:420px){body{padding:10px}.card{padding:15px;border-radius:19px}button{padding:14px}}
</style>
<script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>
</head><body><main>
<section class="card"><span class="mark">EVENT CHECK-IN · SECURE CAMERA</span><h1>اسکنر QR بلیط</h1><p class="muted">این صفحه مستقل از سامانه اصلی باز شده است. برای شروع، دکمه زیر را لمس کنید و اجازه استفاده از دوربین را بدهید. دوربین پشت گوشی در اولویت است.</p>
<button id="startBtn" onclick="startScanner()">📷 شروع دوربین</button><button id="stopBtn" class="secondary" onclick="stopScanner()" disabled>توقف دوربین</button>
<div id="reader"></div><div id="status" class="status" role="status" aria-live="polite">در انتظار اتصال به سامانه اصلی…</div>
</section><footer>اتصال امن اسکنر · نتیجه اسکن فقط به زبانه سامانه‌ای که این صفحه را باز کرده ارسال می‌شود.</footer>
</main>
<script>
'use strict';
let scanner=null,locked=false,parentConnected=false,parentOrigin='';
const statusEl=document.getElementById('status');
function status(message,type=''){statusEl.className='status '+type;statusEl.textContent=message;}
function getHost(){if(window.parent&&window.parent!==window)return window.parent;if(window.opener&&!window.opener.closed)return window.opener;return null;}
function sendReady(){const host=getHost();if(host){host.postMessage({type:'event-qr-scanner-ready'},'*');}}
window.addEventListener('load',()=>{sendReady();setInterval(sendReady,1200);});
window.addEventListener('message',e=>{if(e.source!==getHost())return;if(e.data?.type==='event-qr-parent-ready'){parentConnected=true;parentOrigin=e.origin;status('به سامانه اصلی متصل شدی. دوربین را فعال کن.','good');}if(e.data?.type==='event-qr-result'){locked=false;status(e.data.message||'نتیجه در سامانه بررسی شد.',e.data.ok?'good':'bad');}});
async function startScanner(){
 if(!window.isSecureContext){status('این صفحه در بستر امن HTTPS اجرا نشده است. آدرس GitHub Pages را با https باز کن.','bad');return;}
 if(!navigator.mediaDevices?.getUserMedia){status('مرورگر دسترسی دوربین را پشتیبانی نمی‌کند؛ صفحه را در Chrome یا Safari اصلی باز کن.','bad');return;}
 if(!getHost()){status('این صفحه از داخل سامانه باز نشده است. آن را از بخش کنترل بلیط باز کن.','bad');return;}
 try{
  await stopScanner();locked=false;scanner=new Html5Qrcode('reader');
  await scanner.start({facingMode:'environment'},{fps:12,qrbox:(w,h)=>{const size=Math.floor(Math.min(w,h)*.72);return {width:size,height:size};},aspectRatio:1.0},async decoded=>{
   if(locked)return;locked=true;status('کد دریافت شد؛ در حال بررسی و ثبت ورود…');
   try{await scanner.pause(true);}catch(e){}
   getHost().postMessage({type:'event-qr-scanned',code:String(decoded).trim()},parentOrigin||'*');
  },()=>{});
  document.getElementById('startBtn').disabled=true;document.getElementById('stopBtn').disabled=false;
  status('دوربین فعال است؛ QR بلیط را مقابل دوربین بگیر.','good');
 }catch(e){let msg='فعال‌سازی دوربین ناموفق بود.';if(e?.name==='NotAllowedError'||e?.name==='PermissionDeniedError')msg='مجوز دوربین رد شده است. مجوز Camera را برای GitHub Pages در تنظیمات مرورگر فعال کن.';else if(e?.name==='NotFoundError')msg='دوربینی روی این دستگاه پیدا نشد.';else if(e?.name==='NotReadableError')msg='دوربین در برنامه دیگری مشغول است؛ برنامه‌های دوربین را ببند و دوباره تلاش کن.';else if(e?.name==='OverconstrainedError')msg='دوربین پشت در دسترس نیست؛ گوشی را دوباره امتحان کن.';status(msg+' ('+(e?.message||e?.name||'unknown')+')','bad');await stopScanner();}
}
async function stopScanner(){if(scanner){try{if(scanner.isScanning)await scanner.stop();}catch(e){}try{await scanner.clear();}catch(e){}scanner=null;}document.getElementById('startBtn').disabled=false;document.getElementById('stopBtn').disabled=true;}
window.addEventListener('beforeunload',()=>{try{scanner?.stop();}catch(e){}});
</script></body></html>
