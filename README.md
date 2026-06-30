# State and Props Lab

## Deskripsi

Project ini merupakan hasil praktikum React mengenai **State** dan **Props**. Tujuan praktikum adalah memahami cara mengelola state menggunakan hook `useState`, mengirim data menggunakan props, serta menerapkan konsep **Lifting State Up**.

---

## Tujuan Praktikum

* Memahami perbedaan State dan Props.
* Menggunakan `useState` untuk mengelola data.
* Mengirim data dari Parent Component ke Child Component menggunakan Props.
* Membuat komponen React yang reusable.
* Menerapkan konsep Lifting State Up.

---

## Teknologi yang Digunakan

* React.js
* JavaScript (ES6)
* Node.js
* npm
* Visual Studio Code

---

## Struktur Project

```
state-props-lab
│
├── public
├── src
│   ├── App.js
│   ├── Counter.js
│   ├── Greeting.js
│   ├── Display.js
│   ├── index.js
│   └── index.css
│
├── package.json
├── package-lock.json
└── README.md
```

---

## Cara Menjalankan Project

### 1. Clone Repository

```bash
git clone https://github.com/username/state-props-lab.git
```

### 2. Masuk ke Folder Project

```bash
cd state-props-lab
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Jalankan Project

```bash
npm start
```

Project akan berjalan pada:

```
http://localhost:3000
```

---

## Fitur

### Counter Component

* Menambah nilai counter.
* Mengurangi nilai counter.
* Menggunakan React `useState`.

### Greeting Component

Menampilkan salam berdasarkan props yang dikirimkan.

Contoh:

```
Hello, Alice!
Hello, Bob!
```

### Display Component

Menampilkan nilai counter yang dikirim dari Parent Component menggunakan props.

---

## Konsep yang Dipelajari

### State

State digunakan untuk menyimpan data yang dapat berubah selama aplikasi berjalan.

Contoh:

```javascript
const [count, setCount] = useState(0);
```

### Props

Props digunakan untuk mengirim data dari Parent Component ke Child Component.

Contoh:

```jsx
<Greeting name="Alice" />
```

### Lifting State Up

State dipindahkan ke Parent Component agar dapat digunakan oleh beberapa Child Component secara bersamaan.

---

## Hasil Tampilan

```
State and Props Lab

Hello, Alice!

Hello, Bob!

My Counter

Increment
Decrement

Counter Value : 0
```

---

## Hasil Praktikum

Semua fitur berhasil dijalankan dengan baik, antara lain:

* Counter bertambah saat tombol Increment ditekan.
* Counter berkurang saat tombol Decrement ditekan.
* Greeting menerima data menggunakan props.
* Display menampilkan nilai counter yang sama dengan Counter.
* Konsep Lifting State Up berhasil diterapkan.

---

## Author

Nama : Hafizatun Hasanah