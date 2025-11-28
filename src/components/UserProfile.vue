<script setup>


const data= await fetch('https://jsonplaceholder.typicode.com/todos/1')
      .then(response => response.json())
     

</script>

<template>

   <div>
    <h1>{{data.id}}</h1>
   </div>
</template>