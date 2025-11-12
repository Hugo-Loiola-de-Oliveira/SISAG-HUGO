<template>
  <div id="app">
    <Cabecalho />

    <div class="conteudo">
      <MenuLateralACS />
      
    </div>
  </div>
</template>

<script>
import Cabecalho from './Cabecalho.vue';
import MenuLateralACS from './MenuLateralACS.vue';

export default {
  name: 'CabeMenu',
  components: {
    Cabecalho,
    MenuLateralACS
  }
};
</script>