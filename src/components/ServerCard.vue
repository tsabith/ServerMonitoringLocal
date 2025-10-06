<template>
  <div class="server-card">
    <h3>{{ server.name }}</h3>
    <p>{{ server.status }}</p>
    <p><strong>IP:</strong> {{ server.ip }}</p>
  </div>
</template>

<script>
export default {
  name: 'ServerCard',
  props: {
    server: {
      type: Object,
      required: true
    }
  }
}
</script>

<style scoped>
.server-card {
  background: #f1f1f1;
  padding: 20px;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
  margin-bottom: 16px;
}
h3 {
  margin: 0 0 8px 0;
}
p {
  margin: 0 0 8px 0;
}
</style>
