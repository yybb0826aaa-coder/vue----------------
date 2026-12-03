<script setup lang="ts">
import post from './components/post.vue'
import {ref,onMounted} from 'vue'
const posts = ref<{id:number,title:string,url:string}[]>([])

onMounted(async()=>{
    const res = await fetch('https://jsonplaceholder.typicode.com/photos')
    const data = await res.json();
    posts.value = data;
})

</script>

<template>
    <div v-for="post in posts" :key="post.id">
      <post :title="post.title" :image="post.url"/>
  </div>
</template>
