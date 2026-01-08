<script setup lang="ts">
import { ref } from 'vue';

const emit = defineEmits(['add']);
const name = ref('');
const price = ref(0);

const submit = () => {
  if (!name.value) return;
  emit('add', { name: name.value, price: price.value });
  name.value = ''; // 清空
  price.value = 0;
};
</script>

<template>
  <div class="add-form">
    <input v-model="name" placeholder="名稱" />
    <input v-model.number="price" type="number" />
    <button @click="submit">加入</button>
  </div>
</template>

<style scoped>
.add-form { background: #f4f4f4; padding: 15px; border-radius: 8px; margin-top: 10px; }
</style>