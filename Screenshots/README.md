Experimen 1 : Persitence Test
Cookies: masih ada
LocalStorage: masih ada
SessionStorage: hilang
Experimen 2 : Tab Isolation
Berapa nilai counter di tab baru? 0
Berapa nilai counter di tab lama? 5
sessionStorage tidak dibagi antar tab.
Setiap tab punya sessionStorage sendiri, walaupun URL-nya sama.
Experimen 3 : Storage Size Comparison
0 B used out of 152,738 MB storage quota
Pertanyaan Refleksi
1. Mengapa session token TIDAK boleh disimpan di LocalStorage?
Karena LocalStorage bisa diakses oleh JavaScript.
Jika terjadi serangan XSS, attacker bisa mencuri session token dan mengambil alih akun user.
________________________________________
2. Apa keuntungan SessionStorage untuk multi-step form dibanding LocalStorage?
Karena SessionStorage otomatis terhapus saat tab ditutup.
Ini cocok untuk data sementara seperti multi-step form, sehingga data tidak tersimpan permanen dan lebih aman.
________________________________________
3. Jika kamu membuat aplikasi todo list offline-first, storage mana yang akan kamu gunakan dan mengapa?
LocalStorage (atau IndexedDB untuk data besar), karena:
•	Data harus tetap ada walaupun browser ditutup
•	Bisa digunakan tanpa koneksi internet
•	Tidak perlu dikirim ke server

Summary
Gunakan Cookies untuk data kecil yang perlu dikirim ke server, terutama untuk autentikasi (lebih aman dengan HttpOnly); gunakan SessionStorage untuk data sementara per tab seperti multi-step form yang otomatis hilang saat tab ditutup; dan gunakan LocalStorage untuk data client-side yang persisten seperti preferensi tema atau shopping cart tanpa login yang tetap ada meski browser ditutup.
