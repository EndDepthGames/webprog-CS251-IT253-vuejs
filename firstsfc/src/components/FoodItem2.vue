<template>
  <div class="Nuts">
    <h2>{{ name }}</h2>
    <p>{{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: 'Nuts',
      message: 'I like peanut'
    }
  }
}
</script>

<style scoped>
.Nuts {
  display: inline-block;
  vertical-align: top;
  min-width: 180px;
  min-height: 140px;
  margin: 10px;
  padding: 14px;
  border: dashed black 1px;
  border-radius: 12px;
  background-color: #954800;
  box-sizing: border-box;
}
</style>