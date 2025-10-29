<template>
  <div>
    <h2>Lesson List</h2>
    <ul>
      <li v-for="lesson in lessons" :key="lesson._id">
        <strong>{{ lesson.subject }}</strong> –
        {{ lesson.location }} –
        £{{ lesson.price }} –
        Spaces: {{ lesson.space }}
        <button :disabled="lesson.space === 0">Add to Cart</button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      lessons: [
        { _id: 1, subject: "Math", location: "Hendon", price: 100, space: 5 },
        { _id: 2, subject: "Science", location: "Colindale", price: 80, space: 2 },
        { _id: 3, subject: "English", location: "Brent Cross", price: 90, space: 6 }
      ]
    }
  }
}
</script>
