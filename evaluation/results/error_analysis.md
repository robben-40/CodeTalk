# Error Analysis

## 1. Reference vs System Output (sampel dengan WER tertinggi)

| Sampel | Kondisi | Reference | System Output | S | D | I | WER |
|---|---|---|---|---|---|---|---|
| noisy_03 | noisy | pertama kita gunakan include stdio h untuk memakai printf di main kita deklarasikan array a dengan empat elemen tiga sembilan dua dan tujuh di baris yang sama variabel max diinisialisasi dengan a kurung siku nol yaitu elemen pertama sebagai kandidat nilai terbesar sementara lalu perulangan for dimulai dari i sama dengan satu bukan nol karena elemen pertama sudah dipakai sebagai nilai awal kondisinya i lebih kecil dari empat di dalam loop ada if kalau a kurung siku i lebih besar dari max maka max diperbarui dengan nilai a i setelah loop berakhir max berisi nilai terbesar dan printf mencetaknya hasilnya sembilan kompleksitasnya linear karena setiap elemen hanya diperiksa satu kali | pertama kita gunakan include exterior h untuk memakai printf di main kita deklarisikan array a dengan 4 parameter 3 9 2 dan 7 di baris yang sama variable max di indonesialisasi dengan a kurusi kuno element pertama sebagai kandidat nilai terbesar sementara lalu perulangan for dimulai dari i sampai dengan 1 bukan 0 karena element pertama sudah dipakai sebagai nilai awam audisinya lebih kecil dari 4 kuliah kode bersama mahasiswa kuliah kode lebih besar dari max maka max diperbarui dengan ide setelah loop berakhir max berisi nilai terbesar dan penyef setelah hasilnya sembilan kompleksitasnya linear karena setiap element hanya diperksa 1 kali | 32 | 9 | 1 | 38.2% |
| fast_speech_02 | fast_speech | kita mulai dengan include stdio h agar bisa memakai printf di main kita deklarasikan variabel c bertipe float dengan nilai tiga puluh koma nol mewakili suhu dalam celsius baris berikutnya mendeklarasikan variabel f juga float yang diisi dengan rumus c dikali sembilan dibagi lima ditambah tiga puluh dua operator dikali dan dibagi punya prioritas lebih tinggi dari tambah jadi dihitung lebih dulu dari kiri ke kanan karena c bertipe float seluruh perhitungan dilakukan secara desimal lalu printf mencetak c dan f dengan format persen titik satu f yaitu satu angka di belakang koma hasilnya tiga puluh derajat celsius sama dengan delapan puluh enam derajat fahrenheit | kita mulai dengan include segera h agar bisa memakai printf dimen kita diklaris ke variable c bertifflot dengan nilai 30 0 menguakili suhu dalam sarcius baris berikutnya mengeklaris ke variable f juga float yang diisi dengan rumus c di kali sama ditambah 32 operator di kali dan dibagi punya prioritas lebih tinggi dari tambah jadi dihitung lebih dulu dari kiri ke kanan karena c iptipa float seluruh perhitungan dilakukan secara desima lalu printf mencetak c dan f dengan format persen titik 1f yaitu satu angka di belakang coma hasilnya 30 derajat sars u sama dengan 86 derajat vh | 30 | 8 | 1 | 37.1% |
| noisy_04 | noisy | kita mulai dengan dua include stdio h untuk printf dan stdlib h karena di dalamnya ada fungsi malloc dan free di main kita deklarasikan p bertipe integer bintang yaitu pointer ke integer pointer ini diisi dengan hasil malloc yang meminta memori dari heap sebesar tiga dikali sizeof integer pada sistem umum sizeof integer adalah empat byte jadi totalnya dua belas byte cukup untuk tiga integer lalu perulangan for mengisi tiap elemen dengan i dikali sepuluh jadi isinya nol sepuluh dan dua puluh pointer p bisa diakses seperti array karena p kurung siku i ekuivalen dengan bintang kurung p plus i printf mencetak elemen indeks dua yaitu dua puluh terakhir free p mengembalikan memori ke heap tanpa free terjadi memory leak | kita mulai dengan dua iklu sddo h untuk printf dan stdlib h karena didalamnya ada fungsi malloc dan free demand kita deklaransikan p bertipe integer bintang poynter ke integer poynter ini diisi dengan hasil malloc yang meminta memori dari heap sebesar 3 dikali size of integer pada sistem umum size of integer adalah 4 bytes jadi totalnya 12 bytes cukup untuk 3 integer lalu perulangan form mengisi type element dengan type indical 10 jadi isinya 0 10 dan 20 pointer p bisa diakses seperti array karena p kurung siku i akuivalen dengan bintang kurung p plus i printf menjatang element index 2 yaitu terakhir free pay mengubalikan memori ke hi tanpa free terjadi memory leak | 32 | 7 | 2 | 34.2% |
| fast_speech_01 | fast_speech | kita mulai dengan include stdio h agar bisa memakai printf di fungsi main kita deklarasikan variabel angka bertipe integer dengan nilai tujuh lalu ada percabangan if kondisinya angka persen dua sama dengan sama dengan nol tanda persen adalah operator modulo yaitu sisa hasil bagi kalau sisa bagi angka oleh dua adalah nol berarti bilangan genap dan printf mencetak genap kalau tidak blok else dijalankan dan mencetak ganjil perhatikan bahwa dua tanda sama dengan adalah operator perbandingan bukan assignment karena tujuh dibagi dua bersisa satu kondisinya salah sehingga outputnya ganjil | kita mulai dengan include a studio h agar bisa memakai printf di fungsi main kita deklarasikan variable angkaber type integer dengan nilai 7 kondisinya angka 2 sama dengan sama dengan null tanpa 4 adalah operator modulo yaitu sisa hasil bagi angka 2 adalah null berarti kebilangan genap dan printf mencetak kenap kalau tidak block else dijalankan dan mencetak ganjil perhatikan bahwa dua tanda sama dengan adalah operator perbadangan buka da simon karena tujuh di bagi dua bersisa satu kondisinya salah sehingga outputnya ganjil | 18 | 9 | 3 | 33.7% |
| fast_speech_03 | fast_speech | kita mulai dengan include stdio h agar bisa memanggil printf di main kita deklarasikan variabel i bertipe integer dengan nilai awal tiga lalu kita pakai perulangan while dengan kondisi i lebih besar dari nol selama kondisi ini benar blok di dalam kurung kurawal akan terus dijalankan di dalamnya printf mencetak nilai i lalu i minus minus mengurangi nilai i sebanyak satu langkah pengurangan ini penting karena tanpanya kondisi tidak akan pernah salah dan terjadi infinite loop jadi iterasi pertama mencetak tiga kedua mencetak dua ketiga mencetak satu setelah i menjadi nol kondisi bernilai salah dan perulangan berhenti | kita mulai dengan include std order h agar bisa memanggil demain kita diklariskan variable i bertipur integer dengan nilai awal tiga lalu kita pakai perulangan wild dengan kondisi i lebih besar dari no salam kondisi ini benar belum dalam kurang kurang awal akan terus di jalan kan dalamnya printf mencatang nilai i tidak lalu i minus minus mengurangi nilai i sebanyak satu langkah pengurangan ini penting karena tanpa nya kondisi tidak akan pernah salah dan terjadi infinite loop jadi terlasi pertama mencetak tiga kedua mencetak dua ketiga mencetak satu setelah ini menjadi null kondisi benar salah dan perulang berhenti | 22 | 2 | 4 | 28.9% |

## 2. Detail kesalahan per kata

| Kondisi | Sampel | Reference | System Output | Tipe | Istilah CS |
|---|---|---|---|---|---|
| noisy | noisy_03 | stdio | exterior | Substitution | - |
| noisy | noisy_03 | deklarasikan | deklarisikan | Substitution | - |
| noisy | noisy_03 | empat | 4 | Substitution | - |
| noisy | noisy_03 | elemen | parameter | Substitution | - |
| noisy | noisy_03 | tiga | 3 | Substitution | - |
| noisy | noisy_03 | sembilan | 9 | Substitution | - |
| noisy | noisy_03 | dua | 2 | Substitution | - |
| noisy | noisy_03 | tujuh | 7 | Substitution | - |
| noisy | noisy_03 | variabel | variable | Substitution | - |
| noisy | noisy_03 | - | di | Insertion | - |
| noisy | noisy_03 | diinisialisasi | indonesialisasi | Substitution | - |
| noisy | noisy_03 | kurung | - | Deletion | - |
| noisy | noisy_03 | siku | - | Deletion | - |
| noisy | noisy_03 | nol | kurusi | Substitution | - |
| noisy | noisy_03 | yaitu | kuno | Substitution | - |
| noisy | noisy_03 | elemen | element | Substitution | - |
| noisy | noisy_03 | sama | sampai | Substitution | - |
| noisy | noisy_03 | satu | 1 | Substitution | - |
| noisy | noisy_03 | nol | 0 | Substitution | - |
| noisy | noisy_03 | elemen | element | Substitution | - |
| noisy | noisy_03 | awal | - | Deletion | - |
| noisy | noisy_03 | kondisinya | awam | Substitution | - |
| noisy | noisy_03 | i | audisinya | Substitution | - |
| noisy | noisy_03 | empat | - | Deletion | - |
| noisy | noisy_03 | di | - | Deletion | - |
| noisy | noisy_03 | dalam | - | Deletion | - |
| noisy | noisy_03 | loop | - | Deletion | Ya |
| noisy | noisy_03 | ada | 4 | Substitution | - |
| noisy | noisy_03 | if | kuliah | Substitution | - |
| noisy | noisy_03 | kalau | kode | Substitution | - |

_150 kesalahan lain tidak ditampilkan (--max-detail)._

## 3. Ringkasan jenis kesalahan (pada sampel di atas)

| Tipe | Jumlah | Persentase |
|---|---|---|
| Substitution | 134 | 74.4% |
| Deletion | 35 | 19.4% |
| Insertion | 11 | 6.1% |

Kesalahan pada istilah teknis CS: **4** dari **180** kesalahan.
