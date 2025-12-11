<script setup>
import { Icon } from "@iconify/vue";
</script>

<template>
  <header>
    <img src="../assets/logo.png" alt="Logo" />

    <nav>
      <ul>
        <li>
          <a class="Lupa" href="">
            <Icon icon="material-symbols:search" width="24" height="24" />
          </a>
        </li>
        <li class="pc"><a href="">Inicio</a></li>
        <li class="pc"><a href="">Galeria</a></li>
        <li class="pc"><a href="">Favoritos</a></li>
        <li class="pc">
          <a class="perfilPc" href="">
            <Icon icon="material-symbols:person-outline" width="24" height="24" />
          </a>
        </li>
        <li class="celular">
          <a class="perfilCelular" href="">
            <Icon icon="material-symbols:menu" width="24" height="24" />
          </a>
        </li>
      </ul>
    </nav>
  </header>
</template>

<style scoped lang="scss">
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.5rem;
  margin: 1rem;
  font-weight: 300;

  ul {
    display: flex;
    align-items: center;
    list-style: none;
    gap: 1.5rem;
    font-size: 1.2rem;

  }

  a {
    text-decoration: none;
    color: black;

    &:hover {
      color: #e1306c;
    }
  }

  :deep(svg) {
    vertical-align: middle;
  }


  .celular {
    display: none;
  }

  @media (max-width: 768px) {
    padding: 1rem 1.5rem;

    .pc {
      display: none;
    }

    .celular {
      display: list-item;
    }

    ul {
      gap: 0;
    }

    nav {
      ul li:first-child {
        margin-right: 1rem;
      }
    }


  }
}
</style>