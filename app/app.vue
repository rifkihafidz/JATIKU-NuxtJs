<template>
  <v-app>
    {{ store.variable }}

    <v-btn
      class="bg-primary"
      @click="store.variable = 'Clicked'"
    >
      AOKWAOK
    </v-btn>
  </v-app>
</template>

<script setup lang="ts">
const store = useStore();
</script>
