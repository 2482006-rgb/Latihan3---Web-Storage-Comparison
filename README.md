*Latihan 3: Web Storage Comparison*
_Eksperimen 1: Persistence Test_
        - Cookies: [masih ada / hilang] _Masih ada_
        - LocalStorage: [masih ada / hilang] _Hilang_
        - SessionStorage: [masih ada / hilang] _Hilang_
_Eksperimen 2: Tab Isolation_
        Tab lama: 5
        Tab baru: 0
        Karena:
        SessionStorage tidak pindah ke tab lain
        Jadi jawabannya:
        SessionStorage adalah tab-isolated
_Eksperimen 3: Storage Size Comparison_
        - Cookies: _4_ KB
        - LocalStorage: _5_ MB
        - SessionStorage: _5_ MB
_Eksperimen 4: Decision Quiz_
        Skenario 1: Menyimpan session login pengguna
            Cookies (HttpOnly)
                Karena cookie bisa digunakan untuk autentikasi dan lebih aman jika menggunakan HttpOnly sehingga tidak bisa diakses oleh JavaScript.
        Skenario 2: Menyimpan data form sementara (multi-step form)
            SessionStorage
                Karena data hanya dibutuhkan sementara dan akan otomatis terhapus saat tab ditutup.
        Skenario 3: Menyimpan preferensi pengguna (tema gelap / bahasa)
            LocalStorage
                Karena data perlu disimpan dalam jangka panjang dan tetap ada walaupun browser ditutup.
        Skenario 4: Menyimpan data kecil yang perlu dikirim ke server
            Cookies
                Karena cookies otomatis dikirim ke server pada setiap request sehingga cocok untuk data kecil.
*Pertanyaan Refleksi*
*1*.Karena LocalStorage bisa dibaca oleh JavaScript.
    Kalau website kena serangan XSS, orang jahat bisa mencuri session token dari LocalStorage dan masuk ke akun kita tanpa password.     
*2*.SessionStorage cocok untuk form bertahap karena:
    Datanya hanya sementara
    Hilang sendiri kalau tab ditutup
    Tidak nyangkut lama di browser       
*3*.Aku akan pakai LocalStorage,
    karena:
       - Data todo harus tetap ada
       - Walaupun browser ditutup
       - Dan tetap bisa dibuka saat offline

___BONUS__
**Cookies** dipakai kalau website perlu ingat data kecil yang dikirim ke server, misalnya buat login atau sesi pengguna. **LocalStorage** dipakai buat nyimpan data di browser dalam waktu lama, seperti pengaturan atau data aplikasi, meskipun browser ditutup datanya tetap ada. **SessionStorage** dipakai buat data sementara yang cuma dibutuhkan selama tab masih dibuka, dan akan hilang sendiri saat tab atau browser ditutup.


















