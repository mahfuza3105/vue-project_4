<script setup>
import Navbar from './components/Header/Navbar.vue'
import MainContent from './components/Main/MainContent.vue'
import AppFooter from './components/Footer/AppFooter.vue'
import CardList from './components/card-list/Card-list.vue'
import AnotherpopularNews from './components/Another-popularNews/PopularNews.vue'
</script>

<template>
  <Navbar />

  <main class="page-wrapper">
    <section class="content-wrapper">
      <div class="left-content">
        <MainContent />
        <CardList />
      </div>
      <div class="right-content">
        <AnotherpopularNews />
      </div>
    </section>
  </main>

  <AppFooter />
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

a {
  text-decoration: none;
  color: inherit;
}

ul {
  list-style-type: none;
}

#app {
  font-family: "Montserrat", sans-serif;
  background-color: #fff;
  color: #222;
}


.page-wrapper {
  width: 100%;
  display: flex;
  justify-content: center;
}


.content-wrapper {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 30px;
  width: 100%;
  max-width: 1200px;
  padding: 0 20px;
  margin: 30px auto;
}


.left-content {
  flex: 3;
  display: flex;
  flex-direction: column;
  gap: 20px;
}


.right-content {
  flex: 1.2;
}


@media screen and (max-width: 900px) {
  .content-wrapper {
    flex-direction: column;
    align-items: center;
  }

  .right-content {
    width: 100%;
    max-width: 500px;
  }
}
</style>
