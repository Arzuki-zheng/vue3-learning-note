<script setup lang="ts">
// 接收父組件傳下來的 item 物件
// 提到的 Composition API 特性
defineProps<{
  item: { id: number, name: string, price: number }
}>();

// 定義要傳回給父組件的事件
const emit = defineEmits(['delete']);

const handleDelete = (id: number) => {
  emit('delete', id); // 向上傳遞刪除訊號
};
</script>

<template>
  <div class="item">
    <span>{{ item.name }} - ${{ item.price }}</span>
    <button @click="handleDelete(item.id)">刪除</button>
  </div>
</template>

<style scoped>
.item { 
  display: flex; 
  justify-content: space-between; 
  padding: 10px; 
  border-bottom: 1px solid #eee; 
}
button { 
  background: #ff4d4d; 
  color: white; 
  border: none; 
  padding: 4px 8px; 
  border-radius: 4px; 
  cursor: pointer;
}
</style>