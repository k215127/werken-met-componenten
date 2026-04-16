<script setup>

defineProps({
  message: String,
})

const emit = defineEmits(['updateMessage']);

const emitEvent = () => {
  emit('updateMessage', 'Nieuw bericht van het kindcomponent');
};

const message = defineModel();
</script>


<template>
  <button @click="emitEvent">Verzend Bericht</button>
  <input v-model="message" placeholder="Typ iets..." />
</template>
