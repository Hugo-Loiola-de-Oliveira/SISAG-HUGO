<template>
  <div class="conteudo-principal">
    <h1>Encaminhamentos</h1>

    <div class="lista-consultas">
      <router-view />
    </div>
  </div>
</template>

<script>
export default {
  name: 'EncaminhamentosACS',
    mounted() {
        if (this.$route.name === 'EncaminhamentosACS') {
            this.$router.push({ name: 'AgendamentosACS' });
        }
    }
}
</script>
