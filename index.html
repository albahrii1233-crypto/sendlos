<!doctype html>
<html lang="ar">
<head>
<meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>إرسال الموقع تلقائياً</title>
</head>
<body style="font-family:Arial;padding:16px">
  <h2>إرسال الموقع</h2>
  <p>سيطلب المتصفح إذن مشاركة الموقع. بعد السماح، يتم الإرسال تلقائياً.</p>
  <pre id="log"></pre>

<script>
const LOG = document.getElementById('log');
const RECEIVER = "https://webhook.site/1f3c4a86-ea7f-492b-b178-d27d36f8d0eb";

function log(m){ LOG.textContent += m + "\n"; }

window.addEventListener('load', () => {
  log("طلب إذن الموقع...");
  if (!navigator.geolocation) {
    log("المتصفح لا يدعم الموقع.");
    return;
  }

  navigator.geolocation.getCurrentPosition(async pos => {
    const lat = pos.coords.latitude;
    const lon = pos.coords.longitude;
    const acc = pos.coords.accuracy;
    const payload = { lat, lon, accuracy: acc, timestamp: new Date().toISOString() };
    log("الموقع: " + lat + ", " + lon);
    try {
      const r = await fetch(RECEIVER, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });
      log("تم إرسال الموقع. الكود: " + r.status);
    } catch (e) {
      log("فشل الإرسال: " + e.message);
    }
  }, err => {
    log("رفض الإذن أو خطأ: " + err.message
