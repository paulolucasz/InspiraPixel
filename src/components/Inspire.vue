<script setup>
import { ref } from "vue";
import Card from "./Card.vue";
// Axios permite fazer requisições HTTP
import axios from "axios";

const imagens = ref([]);

async function carregarImagens() {

    const response = await axios.get(
        "https://picsum.photos/v2/list?page=2&limit=50"
    );

    imagens.value = response.data;

    console.log(response.data)

}

carregarImagens();

</script>

<template>
    <div class="fundo">
        <section class="template">
            <h2>Inspire-se</h2>
            <section class="cards">
                <Card v-for="img in imagens" :key="img.id" :imagem="img.download_url" />
            </section>

        </section>
    </div>
</template>

<style scoped lang="scss">
.fundo {
    background-color: #f9f9f9;
    width: 100%;
    padding: 4rem;
}

.template {
    // max-width: 1200px;
    margin: 0 auto;
}

.cards {
    display: grid;
    grid-template-columns: repeat(4, 1fr); 
    gap: 1.5rem; 
}

h2 {
    font-size: 2rem;
    margin-bottom: 1rem;
    font-weight: 300;
    margin-bottom: 0.5rem;
}

@media (max-width: 768px) {

    .fundo {
        padding: 2rem 1rem;
    }
    .template {
      text-align: center;
      
      h2 {
        margin-bottom: 1.5rem;
      }
    }
    
    .cards {
      grid-template-columns: repeat(2, 1fr); 
      gap: 0.5rem; 
    }

    :deep(.card){
        aspect-ratio: 9/16;

        img {
            object-fit: cover;
        }
    }
  }
</style>