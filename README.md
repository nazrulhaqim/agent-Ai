# Agent AI Office

Virtual office di mana setiap AI agent ada avatar, identiti dan task sendiri, dan kita boleh tengok mereka bekerja.

Buka `index.html` dalam browser. Tak perlu build.

Sekarang ia guna **simulasi**. Untuk sambung ke agent sebenar (contoh Hermes), ganti `startSimulation` dalam `index.html` dengan adapter yang panggil:

```js
onEvent({agent: 0, status: 'working', task: 'Tulis API', progress: 40})
```
