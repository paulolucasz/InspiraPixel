<script setup></script>

<template>
  <section class="hero">
    <div>
      <h2>Onde a paisagem vira <span>inspiração</span>.</h2>
      <p>
        Explore paisagens, cores e luzes que inspiram novas histórias através da
        fotografia.
      </p>
    </div>

    <img src="../assets/fotografo.png" alt="Imagem ilustrativa" />
  </section>
</template>

<style scoped lang="scss">
.hero {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin: 4rem;
  padding: 4rem, 5rem;
  
  div {
    max-width: 45%;
  }

  h2 {
    font-size: 3rem;
    font-weight: 300;
    line-height: 1.2;
  }

  p{
    font-weight: 300;
  }

  span {
    font-size: 3rem;
    color: #e1306c;
    font-weight: 600;
  }

  img {
    width: 40vw;
  }

  @media (max-width: 768px) {
    flex-direction: column; 
    text-align: center;
    margin: auto;
    padding: 2rem 1.5rem; 

    div {
        max-width: 100%; 
        order: 3; 
    }
    
    img {
        width: 80%; 
        max-width: 350px;
        margin-bottom: 2rem;
    }

    h2 {
        font-size: 2rem;
    }

    span {
        font-size: 2.5rem;
    }
}
}
</style>