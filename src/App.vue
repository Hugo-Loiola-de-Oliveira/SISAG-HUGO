<template>
  <div class="app" id="app">

    <div class="conteudo">
      <CabeMenu />

      <router-view />
    </div>
  </div>
</template>

<script>
import Cabecalho from './components/Cabecalho.vue';
import CabeMenu from './components/CabeMenu.vue';

export default {
  name: 'App',
  components: {
    CabeMenu
  }
};
</script>
