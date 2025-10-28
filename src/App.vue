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
