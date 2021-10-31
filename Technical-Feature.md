**3.1. Touch**

Pada game ini, coin dapat di collect dengan melakukan tap/touch pada layar

**3.1.1 Solution 1**

Karena game ini akan dimainkan di platform mobile, maka tampilan game akan dibuat
landscape agar memudahkan pemain melakukan tapping

**3.1.2 Solution 2**

Tambahkan collider pada object coin yang akan di tap oleh pemain

**3.1.3 Selected Implementation**

Implementasi yang dipilih adalah UI dengan posisi landscape serta penambahan
collider pada objek coin

***


**3.2. Collect Gold**

Gold akan didapatkan setiap kali pemain melakukan tap

**3.2.1. Solution 1**

Memberikan pemain berupa gold pasif yang sebagian kecil daripada gold aktif

**3.2.2. Solution 2**

Memberikan pemain gold berdasarkan waktu (timer) dimana kita dapat memanfaatkan library yang ada di unity.

**3.2.3 Selected Implementation**

Memanfaatkan timer untuk menghitung pendapatan gold dengan library bawaan.

***


**3.3. Resource Level Up (Upgrade)**

Pada ingame, akan ada resource untuk upgrade

**3.3.1. Selected Implementation**

Membuat UI Prefabs resource untuk melakukan upgrade dan unlock level

***


**3.4. Load & Save Local**

Pada game ini, progress player akan disimpan secara local

**3.4.1. Selected Implementation**

Progress player bisa di konversi menjadi json dan disimpan pada player pref yang dipilih.

***


**3.5. Load & Save Cloud**

pada game ini, progress player akan disimpan dengan memanfaatkan cloud.

**3.5.1. Selected Implementation**

Penyimpanan secara cloud dapat memanfaatkan firebase
