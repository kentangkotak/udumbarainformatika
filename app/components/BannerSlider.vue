<template>
  <swiper
    :modules="modules"
    :slides-per-view="1"
    :loop="true"
    :autoplay="{ delay: 4000 }"
    :pagination="{ clickable: true }"
    class="banner"
  >

    <swiper-slide v-for="(slide,i) in slides" :key="i">

      <div class="slide" :style="{ backgroundImage:`url(${slide.image})` }">

        <div class="overlay">
          <h1>{{ slide.title }}</h1>
          <p>{{ slide.text }}</p>
        </div>

      </div>

    </swiper-slide>

  </swiper>
</template>

<script setup>
import { Swiper, SwiperSlide } from 'swiper/vue'
import { Autoplay, Pagination } from 'swiper/modules'

import 'swiper/css'
import 'swiper/css/pagination'

const modules = [Autoplay, Pagination]

const slides = [
  {
    image: '/banner1.jpg',
    title: 'Udumbara Informatika',
    text: 'Solusi Software dan Infrastruktur Digital'
  },
  {
    image: '/banner2.jpg',
    title: 'Web & Mobile Development',
    text: 'Membangun aplikasi modern untuk bisnis'
  },
  {
    image: '/banner3.jpg',
    title: 'Cloud & Server Infrastructure',
    text: 'Server, DevOps, dan sistem cloud modern'
  }
]
</script>

<style scoped>

.banner{
height:500px;
}

.slide{
height:500px;
background-size:cover;
background-position:center;

display:flex;
align-items:center;
justify-content:center;
}

.overlay{
background:rgba(0,0,0,0.45);
padding:40px 60px;
border-radius:10px;
text-align:center;
color:white;
}

.overlay h1{
font-size:42px;
margin-bottom:10px;
}

.overlay p{
font-size:18px;
opacity:0.9;
}

</style>