<template>
  <div class="page">
   
    <!-- NAVBAR -->
    <nav class="navbar">
      <div class="logo">Udumbara</div>

      <ul class="menu">
        <li>Home</li>
        <li>Layanan</li>
        <li>Tentang</li>
        <li>Kontak</li>
      </ul>
    </nav>


    <!-- HERO -->
    <section class="hero"  :style="{ backgroundImage: `url(${images[current]})` }">

      <div class="hero-text">
        
        <h1 class="title">
          Udumbara Informatika
        </h1>

        <p class="subtitle">
          Solusi Software, Infrastruktur Server,
          dan Teknologi Digital untuk masa depan bisnis.
        </p>

        <div class="buttons">
          <button class="btn-primary">Mulai Konsultasi</button>
          <button class="btn-outline">Lihat Layanan</button>
        </div>
      </div>

    </section>


    <!-- SERVICES -->
    <section class="services">

      <h2>Layanan Kami</h2>

      <div class="cards">

        <div class="card">
          <div class="icon">🖥️</div>
          <h3>Software Development</h3>
          <p>Membangun aplikasi web modern dan scalable.</p>
        </div>

        <div class="card">
          <div class="icon">🌐</div>
          <h3>Network Infrastructure</h3>
          <p>Instalasi server, jaringan, dan monitoring.</p>
        </div>

        <div class="card">
          <div class="icon">☁️</div>
          <h3>Cloud & DevOps</h3>
          <p>Deployment server modern dan cloud system.</p>
        </div>

      </div>

    </section>


    <!-- FOOTER -->
    <footer class="footer">
      © 2026 Udumbara Informatika
    </footer>

  </div>
</template>
<script setup>
import { ref, onMounted } from 'vue'

const images = [
  '/images/banner1.jpg',
  '/images/banner2.jpg',
  '/images/banner3.jpg'
]

const current = ref(0)

onMounted(() => {
  setInterval(() => {
    current.value = (current.value + 1) % images.length
  }, 4000)
})
</script>


<style>

/* BACKGROUND */

.page{
min-height:100vh;
background: linear-gradient(-45deg,#0f172a,#1e293b,#0f172a,#020617);
background-size:400% 400%;
animation:bgmove 12s ease infinite;
color:white;
font-family:Arial;
}

@keyframes bgmove{
0%{background-position:0% 50%}
50%{background-position:100% 50%}
100%{background-position:0% 50%}
}


/* NAVBAR */

.navbar{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 60px;

backdrop-filter: blur(10px);
background: rgba(255,255,255,0.05);
border-bottom:1px solid rgba(255,255,255,0.1);
}

.logo{
font-size:22px;
font-weight:bold;
color:#38bdf8;
}

.menu{
display:flex;
gap:30px;
list-style:none;
opacity:0.9;
}

.menu li{
cursor:pointer;
transition:0.3s;
}

.menu li:hover{
color:#38bdf8;
}


/* HERO */

.hero{
display:flex;
justify-content:space-between;
align-items:center;

padding:120px 60px;

min-height:600px;

background-size:cover;
background-position:center;

transition:background-image 1s ease-in-out;

position:relative;
}

.title{
font-size:52px;
font-weight:bold;
margin-bottom:20px;
}

.subtitle{
max-width:500px;
opacity:0.8;
margin-bottom:30px;
}

.hero-icon{
font-size:140px;
animation:float 4s ease-in-out infinite;
}

@keyframes float{
0%{transform:translateY(0)}
50%{transform:translateY(-20px)}
100%{transform:translateY(0)}
}


/* BUTTON */

.buttons{
display:flex;
gap:20px;
}

.btn-primary{
padding:14px 28px;
border:none;
border-radius:8px;

background: linear-gradient(45deg,#38bdf8,#6366f1);
color:white;
cursor:pointer;

transition:0.3s;
}

.btn-primary:hover{
transform:scale(1.05);
}

.btn-outline{
padding:14px 28px;
border-radius:8px;
border:1px solid #38bdf8;
background:transparent;
color:#38bdf8;
cursor:pointer;
}


/* SERVICES */

.services{
padding:80px 60px;
text-align:center;
}

.services h2{
font-size:36px;
margin-bottom:50px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:30px;
}

.card{
padding:30px;
border-radius:14px;

background: rgba(255,255,255,0.05);
backdrop-filter: blur(10px);

border:1px solid rgba(255,255,255,0.1);

transition:0.4s;
}

.card:hover{
transform:translateY(-10px);
border-color:#38bdf8;
}

.icon{
font-size:40px;
margin-bottom:15px;
}


/* FOOTER */

.footer{
text-align:center;
padding:40px;
opacity:0.6;
}

.hero::before{
content:"";
position:absolute;
inset:0;
background:rgba(0,0,0,0.45);
}

.hero-text{
position:relative;
z-index:1;
}

</style>