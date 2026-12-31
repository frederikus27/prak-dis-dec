1. Instalasi
Untuk instalasi, ekstraksi hasil unduhan tersebut kemudian letakkan pada
subdirektori tertentu, buat symlink (jika diperlukan), buat file untuk env variables. Setelah itu,
setiap akan mengaktifkan YugabyteDB pada setiap shell, source file env variables tersebut.
Ekstraksi
<img width="955" height="407" alt="image" src="https://github.com/user-attachments/assets/c85ebc30-f497-48f4-b15a-f7bee598bb26" />
<img width="956" height="842" alt="image" src="https://github.com/user-attachments/assets/f8257156-2e53-4c8f-b904-4df6ec0bf4be" />

Ubah ulimit
Periksa file /etc/security/limits.conf. Pastikan isinya sebagai berikut:
<img width="953" height="1018" alt="image" src="https://github.com/user-attachments/assets/076c1b08-2adc-46a9-b879-b4652cc8302e" />

Buat file untuk env variables
<img width="956" height="131" alt="image" src="https://github.com/user-attachments/assets/35c0aa95-e62a-4971-9ed0-e15a64bf4cdf" />

Source saat akan menggunakan pada shell tersebut
<img width="960" height="841" alt="image" src="https://github.com/user-attachments/assets/d1338361-469b-4f55-b736-11ab804b98c9" />

2. Buat Kluster
Klaster yang dibuat terdiri atas 3 nodes. Masing-masing akan menyimpan data di
$HOME/var/ dengan direktori di: node1, node2, dan node3.
Node 1
<img width="1902" height="857" alt="image" src="https://github.com/user-attachments/assets/0af7f876-4648-4498-86bd-c683ea271121" />
Status
<img width="1236" height="382" alt="image" src="https://github.com/user-attachments/assets/25052652-50da-4e5b-b4aa-ba1595bc31a3" />

Node 2

Atur data_placement dengan penempatan utama di node 1:
<img width="1396" height="235" alt="image" src="https://github.com/user-attachments/assets/81cf2e35-6c56-4808-90e8-58bfa49581eb" />

Setelah mengaktifkan 3 nodes tersebut, UI berupa web tersedia di http://localhost:15433
sebagai berikut
<img width="1916" height="980" alt="image" src="https://github.com/user-attachments/assets/21a4de98-b8b0-4232-97b6-d2d0351c0171" />

Range Sharding
<img width="1171" height="675" alt="image" src="https://github.com/user-attachments/assets/0f707bb2-a602-4891-ab77-8af6b7d753c1" />
<img width="1292" height="746" alt="image" src="https://github.com/user-attachments/assets/c35604ae-f136-4b34-a4d2-733540fe1594" />
<img width="915" height="881" alt="image" src="https://github.com/user-attachments/assets/06ebc2c5-9458-4bd2-baa0-a66c648278f8" />






