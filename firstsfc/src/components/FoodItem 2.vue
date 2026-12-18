<template>
 <div class="Jack fruit">
    <h2>{{ name }}</h2>
    <p>{{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: 'Jack fruit',
      message: 'I like yellow stuff'
    }
  }
};
</script>

<style>
  .Jack fruit {
    border: dashed black 1px;
    display: inline-block;
    margin: 10px;
    padding: 10px;
    background-color: yellow;
  }
</style>