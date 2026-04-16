<script setup>
import { ref } from 'vue';
import ChildComponent from "./childcomponent.vue"
const message = ref("Hello")

const handleMessage = (newMessage) => {
  message.value = newMessage;
};

const sharedMessage = ref('');
</script>


<template>
  <ChildComponent @updateMessage="handleMessage" />
  <p>Bericht van kindcomponent: {{ message }}</p>

  <ChildComponent v-model="sharedMessage" />
  <p>Huidig bericht: {{ sharedMessage }}</p>
</template>

<style scoped></style>
