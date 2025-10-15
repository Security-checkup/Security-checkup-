# Security-checkup-
<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Security Check Up</title>
  <style>
    :root{--bg:#0b0f14;--card:#0f1720;--muted:#9aa4ad;--accent:#3b82f6;--glass:rgba(255,255,255,0.03)}
    html,body{height:100%;margin:0;font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,'Helvetica Neue',Arial}
    body{background:linear-gradient(180deg,#06080a 0%, #081018 60%);color:#e6eef6;display:flex;align-items:center;justify-content:center;padding:32px}
    .wrap{width:100%;max-width:880px}
    header{display:flex;align-items:center;gap:16px;margin-bottom:22px}
    .logo{width:64px;height:64px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#7c3aed);display:flex;align-items:center;justify-content:center;font-weight:700;font-size:20px;box-shadow:0 6px 30px rgba(3,7,18,0.6)}
    h1{margin:0;font-size:26px}
    p.lead{margin:6px 0 0;color:var(--muted)}.card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border:1px solid rgba(255,255,255,0.03);padding:20px;border-radius:12px;box-shadow:0 8px 30px rgba(2,6,12,0.6)}
.main-grid{display:grid;grid-template-columns:1fr 340px;gap:18px;margin-top:14px}
.notice{background:var(--card);padding:16px;border-radius:10px;border:1px solid rgba(255,255,255,0.02)}
.user-text{background:linear-gradient(90deg, rgba(255,255,255,0.01), rgba(255,255,255,0.015));padding:14px;border-radius:8px;font-weight:600}
.disclaimer{margin-top:10px;font-size:13px;color:#ffb4b4;background:rgba(255,60,60,0.06);padding:10px;border-radius:8px}

ul.steps{list-style:none;padding:0;margin:12px 0 0}
ul.steps li{padding:12px;border-radius:8px;background:var(--glass);margin-bottom:10px;border:1px solid rgba(255,255,255,0.02)}
.step-title{font-weight:700}
.step-desc{color:var(--muted);font-size:13px;margin-top:6px}

.actions{display:flex;gap:8px;margin-top:10px}
button{background:var(--accent);border:0;padding:10px 12px;border-radius:8px;color:#051428;font-weight:700;cursor:pointer}
button.secondary{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted);font-weight:600}

aside .card{position:sticky;top:28px}
footer{margin-top:18px;color:var(--muted);font-size:13px}

@media(max-width:880px){.main-grid{grid-template-columns:1fr;}.logo{width:56px;height:56px}}

  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo">SC</div>
      <div>
        <h1>Security Check Up</h1>
        <p class="lead">Quick, safe tips to secure your social accounts (demo site).</p>
      </div>
    </header><div class="main-grid">
  <div>
    <div class="card">
      <h2 style="margin-top:0">Sample message</h2>
      <div class="user-text" id="userText">
        this is a web site that send you information about Facebook ok there is something wrong with your Facebook ok do the following steps
      </div>
      <div class="disclaimer">
        <strong>Demo / Educational:</strong> This page is a mock example and <u>does not</u> connect to Facebook, collect passwords, or attempt account access. It only provides general security guidance.
      </div>

      <h3 style="margin-top:16px">Recommended steps</h3>
      <ul class="steps">
        <li>
          <div class="step-title">1. Change your password</div>
          <div class="step-desc">Use a strong, unique password you don’t use anywhere else.</div>
        </li>
        <li>
          <div class="step-title">2. Enable two-factor authentication (2FA)</div>
          <div class="step-desc">Turn on 2FA in your account settings (use an authenticator app where possible).</div>
        </li>
        <li>
          <div class="step-title">3. Review active sessions</div>
          <div class="step-desc">Log out of devices you don’t recognize from the Facebook settings &gt; Security &amp; Login.</div>
        </li>
        <li>
          <div class="step-title">4. Check authorized apps</div>
          <div class="step-desc">Remove apps or services that you no longer use or trust.</div>
        </li>
        <li>
          <div class="step-title">5. Update recovery info</div>
          <div class="step-desc">Make sure your email and phone number are up to date so you can recover the account.</div>
        </li>
      </ul>

      <div class="actions">
        <button id="copyBtn">Copy steps</button>
        <button class="secondary" id="downloadBtn">Download HTML</button>
      </div>
    </div>

    <footer>
      Tip: Never share your password or 6-digit codes with anyone. Official platforms will never message asking for your password.
    </footer>
  </div>

  <aside>
    <div class="card">
      <h3 style="margin-top:0">About this page</h3>
      <p class="lead">A one-page, dark-themed demo that shows a sample message and safe, concrete steps people can take if they suspect an issue with their social account.</p>

      <h4 style="margin-top:12px">Publish</h4>
      <ol style="color:var(--muted);font-size:13px;padding-left:18px">
        <li>Create a GitHub repo and upload this file as <code>index.html</code>.</li>
        <li>Enable GitHub Pages in repository Settings → Pages → Deploy from branch.</li>
        <li>Your site will be available at <code>https://your-username.github.io/your-repo/</code>.</li>
      </ol>
    </div>
  </aside>
</div>

  </div>  <script>
    // Copy steps to clipboard
    document.getElementById('copyBtn').addEventListener('click', async function(){
      const steps = Array.from(document.querySelectorAll('.steps li')).map(li=>li.innerText.trim()).join('\n\n');
      try{
        await navigator.clipboard.writeText(steps);
        alert('Steps copied to clipboard');
      }catch(e){
        alert('Could not copy. You can select the steps and copy manually.');
      }
    });

    // Offer download of the current HTML
    document.getElementById('downloadBtn').addEventListener('click', function(){
      const html = '<!doctype html>\n' + document.documentElement.outerHTML;
      const blob = new Blob([html],{type:'text/html'});
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = 'security-checkup-demo.html';
      document.body.appendChild(a); a.click(); a.remove(); URL.revokeObjectURL(url);
    });
  </script></body>
</html>
