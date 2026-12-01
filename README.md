# Yuza Group Services — Pejabat Maya

Virtual office di mana setiap AI agent ada avatar, identiti dan task sendiri, dan kita boleh tengok mereka bekerja.

Buka `index.html` dalam browser. Tak perlu build. Secara lalai ia jalan dalam mod **simulasi**.

## Sambung ke Hermes Agent

1. Dalam `~/.hermes/.env`:
   ```
   API_SERVER_ENABLED=true
   API_SERVER_KEY=kunci-rahsia-awak
   API_SERVER_CORS_ORIGINS=http://localhost:8000
   ```
2. Jalankan `hermes gateway` (API server dengar di `http://127.0.0.1:8642`).
3. Hidangkan halaman ni, contoh `python3 -m http.server 8000`, dan buka `http://localhost:8000`.
4. Buka **Sambungan Hermes**, isi URL dan kunci, tekan **Sambung**.
5. Pilih agent, taip task, tekan **Hantar**. Agent berjalan ke meja dan jawapan distrim masuk.

Setiap agent pejabat ialah persona (system prompt) di atas satu Hermes yang sama, dipanggil melalui `/v1/chat/completions` dengan `stream: true`. Kunci disimpan dalam `sessionStorage` sahaja.
