<script setup>
import { ref } from 'vue';

const email = ref("");

const newsletter = () => {
  alert(`Assinou a newsletter com sucesso ${email.value}`);
  email.value = " ";
}
</script>

<template>
  <footer>
    <section>
      <div class="Contato">
        <h3>Contato</h3>
        <ul>
          <li>contato@inspiralens.com</li>
          <li>Central de ajuda</li>
          <li>Rio de Janeiro - Brasil</li>
        </ul>
      </div>

      <div class="Sobre">
        <h3>Sobre</h3>
        <ul>
          <li>Políticas</li>
          <li>Políticas de privacidade</li>
          <li>Blog</li>
        </ul>
      </div>
      <div class="Redes Sociais">
        <a href="#"><img src="../assets/Facebook.png" alt="Facebook"></a>
        <a href="#"><img src="../assets/Linkedin.png" alt="LinkedIn"></a>
        <a href="#"><img src="../assets/Instagram.png" alt="Instagram"></a>
        <a href="#"><img src="../assets/Twitter.png" alt="Twitter"></a>
      </div>
      <div class="newsletter">
        <h3>Assine nossa newsletter</h3>
        <form @submit.prevent="newsletter">
          <input type="email" v-model="email" placeholder="Seu email" required />
          <button type="submit">Inscrever-se</button>
        </form>
      </div>
    </section>
  </footer>
</template>

<style scoped lang="scss">
$corbotaoinscrever: #e1306c;
$cinza-input: #f8f8f8;
$texto-escuro: #333;

footer {
  background-color: #ffffff;
  padding: 4rem 2rem;

  section {
    max-width: 1200px;
    margin: 0 auto;
    display: grid;
    gap: 2rem;

    grid-template-columns: 1fr 1fr 1.5fr;
    grid-template-areas:
      "contato sobre newsletter"
      "social social social";

    @media (max-width: 768px) {
      grid-template-columns: 1fr;
      grid-template-areas:
        "contato"
        "sobre"
        "newsletter"
        "social";
      text-align: center;
    }

    h3 {
      font-size: 1.2rem;
      font-weight: bold;
      color: $texto-escuro;
      margin-bottom: 1.5rem;
    }

    ul {
      list-style: none;
      padding: 0;

      li {
        margin-bottom: 0.8rem;
        color: #555;
        font-size: 0.95rem;
        cursor: pointer;

        &:hover {
          text-decoration: underline;
          color: #e1306c;

        }
      }
    }
  }

  .Contato {
    grid-area: contato;
  }

  .Sobre {
    grid-area: sobre;
  }

  .Redes {
    grid-area: social;
    display: flex;
    justify-content: center;
    gap: 1.5rem;
    margin-top: 3rem;

    a {
      display: inline-block;
      transition: transform 0.2s;

      img {
        width: 32px;
        height: 32px;
      }

      &:hover {
        transform: scale(1.1);
      }
    }
  }

  .newsletter {
    grid-area: newsletter;

    form {
      display: flex;
      flex-direction: column;
      gap: 1rem;

      input {
        padding: 1rem;
        border: none;
        background-color: $cinza-input;
        border-radius: 4px;
        font-size: 0.9rem;
        width: 100%;
        box-sizing: border-box;

        &::placeholder {
          color: #aaa;
        }

        &:focus {
          outline: 1px solid #ccc;
        }
      }

      button {
        background-color: $corbotaoinscrever;
        color: white;
        border: none;
        padding: 0.8rem 1.5rem;
        border-radius: 4px;
        font-weight: bold;
        cursor: pointer;
        width: fit-content;
        transition: opacity 0.2s;

        &:hover {
          opacity: 0.8;
        }
      }
    }
  }
}
</style>
