## Save & Load Player Progression Data
Sebagaimananya incremental game, player mendapatkan progression berupa menambahnya jummlah gold, tebukanya resource baru sebagai sumber pendapatan pasif, dan/atau upgrade suatu resource. Progression tersebut perlu disimpan, sehingga saat player membuka kembali game tersebut, player dapat melanjutkan dengan apa yang player sudah miliki  sebelumnya.
### Implementation 1 - Firebase Storage dengan tambahan local save data
Game akan diintegerasikan dengan Firebase. Setiap data progression penting akan di simpan ke dalam firebase secara cloud, sehingga nanti dapat di load kembali secara cloud. Disediakan juga penyimpanan secara local menggunakan PlayerPref jika penyimpanan cloud lewat firebase tidak bekrja dan untuk mengupdate data yang sering terganti seperti jumlah gold player.
### Implementation 2 - Save local as .txt
Data progression player disimpan sebagai file .txt yang di simpan dalam storage device. 
### Selected Implementation
Firebase akan digunakan sebagai database untuk penyimpanan progression player dalam game ini. Dengan disimpannya player progression dalam cloud, daata tersebut akan selalu aman tersimpan. Firebase juga merupakan database realtime yang mudah dan umum untuk diimplementasikan dalam aplikasi / game untuk mobile device