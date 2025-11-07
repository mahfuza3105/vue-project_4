<template>
  <div class="container">
    <div class="hero-section">
      <img :src="bannerImage" alt="Banner image" class="hero-image" />
      <div class="hero-text">
        <p class="label">In Label</p>
        <h2 class="title">Ini Adalah Judul Artikel</h2>
        <p class="author">By Ridho Satriawan</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import bannerImage from '@/assets/banner-image.png'
</script>

<style scoped>
.container {
  display: flex;
  justify-content: center;
  margin-top: 40px;
  padding: 0 16px;
}

.hero-section {
  position: relative;
  width: 100%;
  max-width: 1200px;
  border-radius: 20px;
  overflow: hidden;
}

.hero-image {
  width: 100%;
  height: auto;
  border-radius: 20px;
  object-fit: cover;
}

.hero-text {
  position: absolute;
  bottom: 40px;
  left: 50px;
  color: black; 
  text-shadow: none; 
  padding-bottom: 50px;
}

.label {
  font-size: 16px;
}

.title {
  font-size: 28px;
  font-weight: bold;
  margin: 4px 0;
}

.author {
  font-size: 14px;
}


@media (max-width: 768px) {
  .container {
    margin-top: 30px;
  }

  .hero-section {
    width: 100%;
    height: auto;
  }

  .hero-image {
    width: 100%;
    height: auto;
    border-radius: 10px;
  }

  .hero-text {
    bottom: 10px;
    left: 20px;
    width: calc(100% - 40px);
  }

  .title {
    font-size: 20px;
  }

  .label {
    font-size: 13px;
  }

  .author {
    font-size: 12px;
  }
}
</style>
