const CACHE_NAME = "pak-mood-v1";
const ASSETS = [
  "./",
  "./index.html",
  "./map.png",
  "./manifest.webmanifest",
  "./icons/icon-192.png",
  "./icons/icon-512.png"
];

// ติดตั้ง: เก็บไฟล์หลักไว้ใน cache
self.addEventListener("install", (event) => {
  event.waitUntil(caches.open(CACHE_NAME).then((cache) => cache.addAll(ASSETS)));
  self.skipWaiting();
});

// เปิดใช้งาน
self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches.keys().then(keys =>
      Promise.all(keys.filter(k => k !== CACHE_NAME).map(k => caches.delete(k)))
    )
  );
  self.clients.claim();
});

// ดึงข้อมูล: ไฟล์ static ใช้ cache-first, ส่วน opensheet ใช้ network-first
self.addEventListener("fetch", (event) => {
  const url = new URL(event.request.url);

  // ข้อมูลจาก Google Sheet (opensheet) ให้เอาใหม่ก่อนเสมอ
  if (url.hostname.includes("opensheet.elk.sh")) {
    event.respondWith(
      fetch(event.request).catch(() => caches.match(event.request))
    );
    return;
  }

  // ไฟล์เว็บทั่วไป
  event.respondWith(
    caches.match(event.request).then((cached) => cached || fetch(event.request))
  );
});
