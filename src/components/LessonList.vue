<template>
  <div>
    <h2>Lesson List</h2>
    <ul>
      <li v-for="lesson in lessons" :key="lesson._id">
        {{ lesson.subject }} - {{ lesson.location }} - £{{ lesson.price }} - Spaces: {{ lesson.space }}
        <button :disabled="lesson.space === 0">Add to Cart</button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      lessons: []
    }
  },
  mounted() {
    fetch('https://your-backend-url/lessons')
      .then(res => res.json())
      .then(data => {
        this.lessons = data
      })
  }
}
</script>
