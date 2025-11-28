<script setup lang="ts">
import UserProfile from "./components/UserProfile.vue";
</script>

<template>

  <Suspense>

    <template #default>
      <UserProfile />    <!--show this when ready -->
    </template>

    <template #fallback>
      <div>Loading User Profile....</div>   <!-- Show this while waiting -->
    </template>

  </Suspense>

</template>
