<script setup>
defineProps(["imagem"]);
</script>

<template>
  <div class="card">
    <button><img src="../assets/favoritos.png" alt="IconeCurtir"></button>
    <img :src="imagem" alt="" />
  </div>
</template>

<style scoped lang="scss">
.card {
  width: 20vw;
  height: 40vh;
  position: relative;
  width: 100%;

  img {
    border-radius: 10px;
    width: 100%;
    height: 100%;
  
  }

  button {
    position: absolute;
    top: 1rem;
    right: 10px;
    background-color: transparent;
    border: none;
  }
  
  @media (max-width: 768px) {
  .card {
    aspect-ratio: 9/16;
  }
}
}
</style>