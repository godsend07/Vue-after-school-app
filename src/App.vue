<style>
#app {
  font-family: 'Segoe UI', Arial, sans-serif;
  max-width: 800px;
  margin: 40px auto;
  padding: 20px;
  background: #f8fafc;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.06);
}
h1 {
  text-align: center;
  margin-bottom: 24px;
  color: #34495e;
}

ul {
  padding: 0;
  list-style: none;
}
li {
  background: #ffffff;
  margin-bottom: 12px;
  border-radius: 5px;
  box-shadow: 0 1px 3px rgba(0,0,0,0.08);
  padding: 15px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

button {
  padding: 8px 14px;
  font-size: 16px;
  border: none;
  background-color: #3498db;
  color: white;
  border-radius: 5px;
  cursor: pointer;
  transition: background 0.2s;
}

button:disabled {
  background-color: #ccc;
  color: #888;
  cursor: not-allowed;
}
</style>


<template>
  <div id="app">
    <h1>After School Classes</h1>
    <LessonList />
    <ShoppingCart />
  </div>
</template>

<script>
import LessonList from './components/LessonList.vue'
import ShoppingCart from './components/ShoppingCart.vue'

export default {
  name: 'App',
  components: {
    LessonList,
    ShoppingCart
  }
}
</script>
