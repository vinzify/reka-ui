<script setup lang="ts">
import { PinInputInput, PinInputRoot } from 'reka-ui'
</script>

<template>
  <form>
    <p>Copy <code>4567</code> and paste it into the first field.</p>
    <PinInputRoot name="pin" type="number" :default-value="[1, 9]">
      <PinInputInput v-for="i in 4" :key="i" :index="i - 1" :readonly="i === 2" />
    </PinInputRoot>
    <p>The second digit should stay 9.</p>
  </form>
</template>

<style>
input[data-reka-pin-input] { width: 2em; text-align: center; }
input[readonly] { background: #eee; }
</style>
