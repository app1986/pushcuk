<template>
  <div class="p-4">
    <h1>Push Bildirim Testi 🚀</h1>
    <button @click="subscribe">🔔 Push’a Abone Ol</button>
    <button @click="sendTestNotification">📨 Test Bildirim Gönder</button>
  </div>
</template>

<script setup>
async function subscribe() {
  if (!('serviceWorker' in navigator) || !('PushManager' in window)) {
    alert('Tarayıcınız push bildirimleri desteklemiyor.');
    return;
  }

  const registration = await navigator.serviceWorker.register('/service-worker.js');
  const permission = await Notification.requestPermission();
  if (permission !== 'granted') {
    alert('Bildirim izni reddedildi.');
    return;
  }

  const subscription = await registration.pushManager.subscribe({
    userVisibleOnly: true,
    applicationServerKey: urlBase64ToUint8Array(
      'BURAYA_SENİN_VAPID_PUBLIC_KEY_GELECEK'
    ),
  });

  console.log('Abonelik bilgisi:', JSON.stringify(subscription));
  alert('Abone oldun! (console’a bak)');
}

function urlBase64ToUint8Array(base64String) {
  const padding = '='.repeat((4 - base64String.length % 4) % 4);
  const base64 = (base64String + padding).replace(/\-/g, '+').replace(/_/g, '/');
  const rawData = atob(base64);
  const outputArray = new Uint8Array(rawData.length);
  for (let i = 0; i < rawData.length; ++i) {
    outputArray[i] = rawData.charCodeAt(i);
  }
  return outputArray;
}

async function sendTestNotification() {
  const registration = await navigator.serviceWorker.getRegistration();
  if (registration) {
    registration.showNotification('Test Bildirim', {
      body: 'Bu bir testtir 🚀',
      icon: '/icons/icon-192.png',
    });
  }
}
</script>

<style>
body {
  font-family: sans-serif;
  text-align: center;
  margin-top: 40px;
}
button {
  margin: 10px;
  padding: 10px 20px;
  border-radius: 8px;
  background-color: #4f46e5;
  color: white;
  border: none;
  cursor: pointer;
  font-size: 16px;
}
button:hover {
  background-color: #4338ca;
}
</style>