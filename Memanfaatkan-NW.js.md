### Menampilkan Cerita Dengan Node Webkit

NW.js yang sebelumnya dikenal sebagai **Node Webkit** memudahkan kita membuat konten yang berbasis Teknologi Web, termasuk
kalau kita memerlukan fungsi-fungsi yang berkaitan dengan sebuah _server_ HTTP. Ini umumnya terkait dengan penggunaan fungsi
JavaScript tertentu, misalnya, <code>fetch()</code>, yang tidak akan jalan kalau halaman HTML ditampilkan dengan protokol 
<code>file:</code>. Dan inilah faktor utama untuk konten dari **Memanah Burung Rajawali** ini, yang adalah sebuah novel panjang,
dan ditulis dalam format _markdown_.

Tidak masalah kalau kita membacanya secara langsung dari dalam [GitHub](https://github.com/), tetapi isi dari paket ini _memang_
dimaksudkan untuk bisa dipakai ulang dalam berbagai _platform_, dan tidak tergantung pada GitHub atau situs lain. Dan lebih jauh
lagi, barangkali Anda akan merasa jauh lebih nyaman kalau mengaksesnya langsung dari dalam sebuah komputer yang sama sekali
_offline_ — atau bahkan dari dalam ponsel Anda.

Dengan asumsi bahwa Anda sudah mengunduh [NW.js](https://nwjs.io/downloads/), mula-mula tulis sebuah JSON berikut:

```json

{
  "name": "memanah-burung-rajawali",
  "main": "index.html",
  "node-remote": "http://localhost:3000",
  "scripts": { "start": "nw ." }
}

```

Simpan file tersebut sebagai 'package.json' dalam direktori yang sama dengan isi paket aplikasi NW.js yang sudah diekstraksi sebelumnya.
Berikutnya, tulis sebuah file bernama 'index.html' yang kita cantumkan sebagai 'main' dalam package.json di atas, dengan isi sbb:

```html

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Memanah Burung Rajawali | Preview</title>
    <link rel="stylesheet" href="/styles/w3.css">
    <link rel="stylesheet" href="/styles/xcode.min.css">
  </head>
  <body>
    <main class="w3-container">
      <div class="w3-content" id="preview"></div>
    </main>
    <script src="/lib/marked_extra.js"></script>
    <script src="/modules/highlight.min.js"></script>
    <script src="/modules/all.js"></script>
  </body>
</html>

```

Perhatikan bahwa kedua file tersebut sebetulnya sudah ada dalam paket di _repository_ saya. Ditulis di sini hanya
untuk melengkapi penjelasan ini sendiri. Karena kita memakai 2 CSS dan juga 3 modul JavaScript dalam file HTML kita,
maka sebaiknya Anda unduh ketiga file tersebut. Ketiganya bisa ditempatkan dalam direktori manapun, asalkan berada di 
dalam direktori aplikasi NW.js itu sendiri, tetapi kalau Anda mengganti letaknya, maka juga harus menyesuaikan nama-nama
yang berada di dalam 'index.html' di atas. Dari ketiga JavaScript di atas, hanya 'all.js' yang akan kita bahas, karena
berisi fungsi-fungsi untuk menampilkan dokumen kita.

#### Membuat Menu

Hal paling pertama yang ada di benak kita tentulah bagaimana kita akan mengakses dokumen-dokumen berisi cerita tersebut
(atau bisa jadi dokumen lain). Ini bisa secara langsung kita lakukan dari dalam 'all.js' pada saat skrip tersebut diakses
oleh _browser_ (dalam hal ini adalah nw.exe) itu sendiri. Katakanlah, kita akan langsung menampilkan 'intro.md' yang juga 
adalah bagian dari novel kita. Saat ini anggaplah kita hanya punya sebuah 'all.js' kosong.

Tulis teks berikut (atau lakukan _copy/paste_ seperlunya).

```javascript

fetch("/book/intro.md")
.then(x => x.text())
.then((y) => {
  document.getElementById("preview").innerHTML = marked.parse(y, {
    renderer: new marked.Renderer(),
    gfm: true,
    extra: true,
    smartLists: true,
    smartypants: false,
    tables: true,
    sanitize: false,
    pedantic: false,
    breaks: false
  });
});

```

Sekarang ketika Anda menjalankan program `nw.exe` itu, yang tampil adalah Prolog dari Novel kita.

![step1](https://user-images.githubusercontent.com/107688563/218528717-b51a618a-aca5-43c5-92c3-27fafa6953e4.jpg)

Lalu bagaimana mengakses bagian novel lainnya, atau sekedar melompat ke **Bab 1**? Anda lalu berpikir untuk segera
membuat _tautan_ di dalam dokumen berisi novel tersebut, atau dari dalam `index.html` itu sendiri, yang berfungsi
sebagai *anchor*, menu, atau elemen-elemen lain yang sesuai. Tetapi `NW.js` adalah aplikasi _native_, dan bukan
halaman Web itu sendiri. Ini artinya adalah, pastilah ada sebuah mekanisme untuk membuat _menu_ yang menjadi bagian
dari **Window** aplikasi itu sendiri, dan _bukan_ bagian dari dokumen kita. Menjadikannya menu dari dokumen kita
tentu saja boleh dan tidak salah, tetapi karena ini pada dasarnya adalah sebuah _buku_, bagi saya sebisanya kita
harus menjaga _kebersihan konten_. Terlalu banyak tombol-tombol rutin semacam 'Next', 'Previous', 'Home', dsb. akan
membuat konten tersebut tidak enak dipandang.

Bagaimana kita membuat menu ini?

Perhatikan cara membuat menu dalam 2 baris awal skrip berikut, lalu pindahkan kode awal yang kita
tulis di atas, supaya menjadi seperti berikut.

```javascript

var bar = new nw.Menu({type:'menubar'});
var menu = new nw.Menu();

menu.append(new nw.MenuItem({
  label: 'Pendahuluan',
  click: function() {
    fetch("/book/intro.md")
    .then(x => x.text())
    .then((y) => {
      document.getElementById("preview").innerHTML = marked.parse(y, {
        renderer: new marked.Renderer(),
        gfm: true,
        extra: true,
        smartLists: true,
        smartypants: false,
        tables: true,
        sanitize: false,
        pedantic: false,
        breaks: false
      })
    })
  }
}));

bar.append(new nw.MenuItem({
  label: 'Chapters',
  submenu: menu
}));

nw.Window.get().menu = bar;

```

Kalau menjalankan ulang `nw.exe`, sekarang kita akan melihat sebuah menu dengan hanya 1 _item_, yaitu 'Pendahuluan'.

![step2](https://user-images.githubusercontent.com/107688563/218536831-ee3e25b3-7a0e-40f4-a8fb-0c03e47f244b.jpg)

Nah, dengan demikian kita bisa merapikan susunan skrip tersebut dengan memindahkan _lambda function_ untuk event `click()`
itu menjadi sebuah `function` di luarnya, supaya kita bisa memakainya ulang dari mana pun. Juga sebaiknya nama dokumen yang
hendak dimuat dijadikan sebagai parameter untuk `function` tersebut, dan bukan _hardcoded path_ seperti itu.

Anda sebaiknya berlatih membuat beberapa **MenuItem** lain sesuai keperluan berdasarkan pengetahuan ini.
Sebagai contoh, misalnya, untuk mebuat menu seperti gambar berikut:

![EditingMenu](https://user-images.githubusercontent.com/107688563/218995426-46dfce4c-5ccf-4a46-b8fa-63bfbd7ed9c8.jpg)

Silakan mencoba :-)
